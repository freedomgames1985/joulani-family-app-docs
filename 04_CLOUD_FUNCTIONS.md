# Cloud Functions - Joulani Family App

## 📋 Setup Instructions

### 1. Initialize Firebase Functions
```bash
cd your-project-folder
firebase init functions
# اختر JavaScript أو TypeScript
# اختر Yes للـ ESLint
```

### 2. Install Dependencies
```bash
cd functions
npm install firebase-admin firebase-functions
```

### 3. Deploy Functions
```bash
firebase deploy --only functions
```

---

## 🔧 Cloud Functions Code

انسخ هذا الكود إلى `functions/index.js`:

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');

admin.initializeApp();

const db = admin.firestore();
const messaging = admin.messaging();

// ========================================
// 1. عند تحديث بيانات المستخدم (للدفعات)
// ========================================
exports.onUserUpdate = functions.firestore
  .document('users/{userId}')
  .onUpdate(async (change, context) => {
    const before = change.before.data();
    const after = change.after.data();
    const userId = context.params.userId;
    
    // التحقق من تغيير الحالة الاجتماعية إلى "متزوج"
    if (
      before.maritalStatus !== 'متزوج' &&
      after.maritalStatus === 'متزوج' &&
      after.gender === 'ذكر'
    ) {
      const currentYear = new Date().getFullYear();
      const startYear = currentYear + 1;
      
      // تحديث بيانات المستخدم
      await change.after.ref.update({
        marriedAt: admin.firestore.FieldValue.serverTimestamp(),
        maritalStatusUpdatedAt: admin.firestore.FieldValue.serverTimestamp(),
        'paymentPlan.startYear': startYear,
        'paymentPlan.requiredAmount': 250,
        'paymentPlan.payerRef': change.after.ref
      });
      
      // إنشاء وثيقة الدفعة الأولى
      await change.after.ref
        .collection('annual_payments')
        .doc(startYear.toString())
        .set({
          year: startYear,
          requiredAmount: 250,
          paidAmount: 0,
          remainingAmount: 250,
          status: 'unpaid',
          createdAt: admin.firestore.FieldValue.serverTimestamp(),
          updatedAt: admin.firestore.FieldValue.serverTimestamp()
        });
      
      console.log(`Created payment record for user ${userId}, year ${startYear}`);
    }
    
    return null;
  });

// ========================================
// 2. إنشاء دفعات سنوية جديدة (يومياً)
// ========================================
exports.createAnnualPayments = functions.pubsub
  .schedule('0 0 1 1 *') // 1 يناير كل سنة
  .timeZone('Asia/Jerusalem')
  .onRun(async (context) => {
    const currentYear = new Date().getFullYear();
    
    // جلب جميع المستخدمين الذكور المتزوجين
    const usersSnapshot = await db.collection('users')
      .where('gender', '==', 'ذكر')
      .where('maritalStatus', '==', 'متزوج')
      .where('accountStatus', '==', 'approved')
      .get();
    
    const batch = db.batch();
    let count = 0;
    
    for (const userDoc of usersSnapshot.docs) {
      const userData = userDoc.data();
      const startYear = userData.paymentPlan?.startYear;
      
      // تخطي إذا لم يكن لديه خطة دفع أو السنة الحالية قبل سنة البدء
      if (!startYear || currentYear < startYear) {
        continue;
      }
      
      // التحقق من عدم وجود دفعة لهذه السنة
      const existingPayment = await userDoc.ref
        .collection('annual_payments')
        .doc(currentYear.toString())
        .get();
      
      if (!existingPayment.exists) {
        const paymentRef = userDoc.ref
          .collection('annual_payments')
          .doc(currentYear.toString());
        
        batch.set(paymentRef, {
          year: currentYear,
          requiredAmount: 250,
          paidAmount: 0,
          remainingAmount: 250,
          status: 'unpaid',
          createdAt: admin.firestore.FieldValue.serverTimestamp(),
          updatedAt: admin.firestore.FieldValue.serverTimestamp()
        });
        
        count++;
      }
    }
    
    await batch.commit();
    console.log(`Created ${count} annual payment records for year ${currentYear}`);
    
    return null;
  });

// ========================================
// 3. إشعار عند إضافة فعالية جديدة (معتمدة)
// ========================================
exports.onActivityApproved = functions.firestore
  .document('family_activities/{activityId}')
  .onUpdate(async (change, context) => {
    const before = change.before.data();
    const after = change.after.data();
    
    // التحقق من أن الفعالية تمت الموافقة عليها للتو
    if (before.status !== 'approved' && after.status === 'approved') {
      // جلب جميع المستخدمين المعتمدين
      const usersSnapshot = await db.collection('users')
        .where('accountStatus', '==', 'approved')
        .get();
      
      const notifications = [];
      const categoryEmoji = getCategoryEmoji(after.category);
      
      for (const userDoc of usersSnapshot.docs) {
        // لا ترسل إشعار لصاحب المنشور
        if (userDoc.id === after.creatorId) continue;
        
        // إنشاء إشعار في Firestore
        notifications.push(
          db.collection('notifications').add({
            receiverId: userDoc.id,
            title: `${categoryEmoji} ${after.category}`,
            body: after.title,
            type: 'activity',
            deepLink: `/activities/${context.params.activityId}`,
            isRead: false,
            eventDate: after.eventDate || null,
            createdAt: admin.firestore.FieldValue.serverTimestamp()
          })
        );
      }
      
      await Promise.all(notifications);
      
      // إرسال Push Notification (FCM)
      await sendPushToAllApproved({
        title: `${categoryEmoji} ${after.category}`,
        body: after.title,
        data: {
          type: 'activity',
          activityId: context.params.activityId
        }
      });
      
      console.log(`Sent notifications for activity ${context.params.activityId}`);
    }
    
    return null;
  });

// ========================================
// 4. إشعار عند إضافة تعليق
// ========================================
exports.onCommentCreated = functions.firestore
  .document('family_activities/{activityId}/comments/{commentId}')
  .onCreate(async (snap, context) => {
    const comment = snap.data();
    const activityId = context.params.activityId;
    
    // جلب الفعالية
    const activityDoc = await db.collection('family_activities').doc(activityId).get();
    const activity = activityDoc.data();
    
    // لا ترسل إشعار إذا كان المعلق هو صاحب المنشور
    if (comment.userId === activity.creatorId) {
      return null;
    }
    
    // إنشاء إشعار
    await db.collection('notifications').add({
      receiverId: activity.creatorId,
      title: '💬 تعليق جديد',
      body: `${comment.userName} علّق على منشورك`,
      type: 'comment',
      deepLink: `/activities/${activityId}`,
      isRead: false,
      createdAt: admin.firestore.FieldValue.serverTimestamp()
    });
    
    // تحديث عدد التعليقات
    await activityDoc.ref.update({
      commentsCount: admin.firestore.FieldValue.increment(1)
    });
    
    return null;
  });

// ========================================
// 5. إشعار استغاثة طارئة
// ========================================
exports.onEmergencyCreated = functions.firestore
  .document('emergency_requests/{emergencyId}')
  .onCreate(async (snap, context) => {
    const emergency = snap.data();
    
    // جلب Admin و Moderators
    const adminsSnapshot = await db.collection('users')
      .where('role', 'in', ['admin', 'moderator'])
      .where('accountStatus', '==', 'approved')
      .get();
    
    const notifications = [];
    
    for (const adminDoc of adminsSnapshot.docs) {
      notifications.push(
        db.collection('notifications').add({
          receiverId: adminDoc.id,
          title: '🚨 حالة طوارئ',
          body: `طلب استغاثة من ${emergency.senderName}`,
          type: 'emergency',
          deepLink: `/emergency/${context.params.emergencyId}`,
          isRead: false,
          createdAt: admin.firestore.FieldValue.serverTimestamp()
        })
      );
    }
    
    await Promise.all(notifications);
    
    // إرسال Push فوري للأدمن والمشرفين
    await sendPushToAdmins({
      title: '🚨 حالة طوارئ عاجلة',
      body: `${emergency.senderName} - ${emergency.locationName || 'موقع غير محدد'}`,
      data: {
        type: 'emergency',
        emergencyId: context.params.emergencyId,
        lat: emergency.lat?.toString() || '',
        lng: emergency.lng?.toString() || ''
      }
    }, {
      priority: 'high',
      android: {
        priority: 'high',
        notification: {
          channelId: 'emergency',
          priority: 'max',
          sound: 'emergency_sound'
        }
      },
      apns: {
        payload: {
          aps: {
            sound: 'emergency.wav',
            badge: 1
          }
        }
      }
    });
    
    console.log(`Emergency notification sent for ${context.params.emergencyId}`);
    return null;
  });

// ========================================
// 6. إشعار عند الموافقة على حساب
// ========================================
exports.onUserApproved = functions.firestore
  .document('users/{userId}')
  .onUpdate(async (change, context) => {
    const before = change.before.data();
    const after = change.after.data();
    
    // التحقق من تغيير الحالة من pending إلى approved
    if (before.accountStatus === 'pending' && after.accountStatus === 'approved') {
      // إنشاء إشعار
      await db.collection('notifications').add({
        receiverId: context.params.userId,
        title: '✅ تمت الموافقة',
        body: 'تمت الموافقة على حسابك! مرحباً بك في تطبيق العائلة',
        type: 'approval',
        deepLink: '/home',
        isRead: false,
        createdAt: admin.firestore.FieldValue.serverTimestamp()
      });
      
      console.log(`User ${context.params.userId} approved`);
    }
    
    return null;
  });

// ========================================
// 7. تذكير الأحداث القادمة (يومياً)
// ========================================
exports.sendEventReminders = functions.pubsub
  .schedule('0 9 * * *') // 9 صباحاً كل يوم
  .timeZone('Asia/Jerusalem')
  .onRun(async (context) => {
    const now = new Date();
    const threeDaysLater = new Date(now.getTime() + 3 * 24 * 60 * 60 * 1000);
    
    // جلب الأحداث خلال 3 أيام
    const activitiesSnapshot = await db.collection('family_activities')
      .where('status', '==', 'approved')
      .where('eventDate', '>=', now)
      .where('eventDate', '<=', threeDaysLater)
      .get();
    
    for (const activityDoc of activitiesSnapshot.docs) {
      const activity = activityDoc.data();
      const daysUntil = Math.ceil(
        (activity.eventDate.toDate() - now) / (24 * 60 * 60 * 1000)
      );
      
      // جلب جميع المستخدمين المعتمدين
      const usersSnapshot = await db.collection('users')
        .where('accountStatus', '==', 'approved')
        .get();
      
      for (const userDoc of usersSnapshot.docs) {
        await db.collection('notifications').add({
          receiverId: userDoc.id,
          title: '📅 تذكير',
          body: `${activity.title} خلال ${daysUntil} ${daysUntil === 1 ? 'يوم' : 'أيام'}!`,
          type: 'reminder',
          deepLink: `/activities/${activityDoc.id}`,
          isRead: false,
          eventDate: activity.eventDate,
          createdAt: admin.firestore.FieldValue.serverTimestamp()
        });
      }
    }
    
    console.log(`Sent reminders for ${activitiesSnapshot.size} activities`);
    return null;
  });

// ========================================
// 8. تذكير الدفعات المتأخرة (شهرياً)
// ========================================
exports.sendPaymentReminders = functions.pubsub
  .schedule('0 10 1 * *') // 1 من كل شهر الساعة 10 صباحاً
  .timeZone('Asia/Jerusalem')
  .onRun(async (context) => {
    const currentYear = new Date().getFullYear();
    
    // جلب المستخدمين الذين لديهم دفعات غير مكتملة
    const usersSnapshot = await db.collection('users')
      .where('gender', '==', 'ذكر')
      .where('maritalStatus', '==', 'متزوج')
      .where('accountStatus', '==', 'approved')
      .get();
    
    for (const userDoc of usersSnapshot.docs) {
      const paymentDoc = await userDoc.ref
        .collection('annual_payments')
        .doc(currentYear.toString())
        .get();
      
      if (paymentDoc.exists) {
        const payment = paymentDoc.data();
        
        if (payment.status !== 'paid' && payment.remainingAmount > 0) {
          await db.collection('notifications').add({
            receiverId: userDoc.id,
            title: '💰 تذكير دفعة',
            body: `لديك ${payment.remainingAmount} شيكل متبقية لسنة ${currentYear}`,
            type: 'payment',
            deepLink: '/payments',
            isRead: false,
            createdAt: admin.firestore.FieldValue.serverTimestamp()
          });
        }
      }
    }
    
    console.log('Sent payment reminders');
    return null;
  });

// ========================================
// Helper Functions
// ========================================

function getCategoryEmoji(category) {
  const emojis = {
    'الأعراس': '💍',
    'الخطوبة': '💐',
    'الواليد': '👶',
    'الوفيات': '🕊️',
    'الاجتماعات': '🤝',
    'التهنئة': '🎉',
    'نشاط شبابي': '⚽'
  };
  return emojis[category] || '📢';
}

async function sendPushToAllApproved(message) {
  try {
    const usersSnapshot = await db.collection('users')
      .where('accountStatus', '==', 'approved')
      .get();
    
    const tokens = [];
    usersSnapshot.forEach(doc => {
      const data = doc.data();
      if (data.fcmToken) {
        tokens.push(data.fcmToken);
      }
    });
    
    if (tokens.length === 0) return;
    
    // إرسال لجميع التوكنات
    const response = await messaging.sendEachForMulticast({
      tokens: tokens,
      notification: {
        title: message.title,
        body: message.body
      },
      data: message.data || {}
    });
    
    console.log(`Sent to ${response.successCount} devices`);
  } catch (error) {
    console.error('Error sending push:', error);
  }
}

async function sendPushToAdmins(message, options = {}) {
  try {
    const adminsSnapshot = await db.collection('users')
      .where('role', 'in', ['admin', 'moderator'])
      .where('accountStatus', '==', 'approved')
      .get();
    
    const tokens = [];
    adminsSnapshot.forEach(doc => {
      const data = doc.data();
      if (data.fcmToken) {
        tokens.push(data.fcmToken);
      }
    });
    
    if (tokens.length === 0) return;
    
    const response = await messaging.sendEachForMulticast({
      tokens: tokens,
      notification: {
        title: message.title,
        body: message.body
      },
      data: message.data || {},
      ...options
    });
    
    console.log(`Sent emergency to ${response.successCount} admins`);
  } catch (error) {
    console.error('Error sending emergency push:', error);
  }
}
```

---

## 📝 Environment Variables

إذا احتجت متغيرات بيئة، أنشئ ملف `.env` في مجلد `functions`:

```bash
# .env
# لا حاجة لمتغيرات حالياً - Firebase Admin يستخدم Service Account تلقائياً
```

---

## 🔧 Testing Locally

```bash
# تشغيل الـ Emulator
firebase emulators:start --only functions,firestore

# اختبار Function محددة
firebase functions:shell
> onUserUpdate({before: {...}, after: {...}})
```

---

## 📊 Monitoring

1. **Firebase Console** → Functions → Logs
2. **Google Cloud Console** → Cloud Functions → Logs
3. استخدم `console.log()` للـ debugging

---

## ⚠️ ملاحظات مهمة

1. **FCM Token**: يجب حفظ `fcmToken` في وثيقة المستخدم عند تسجيل الدخول
2. **Timezone**: جميع الـ Scheduled Functions تستخدم توقيت القدس
3. **Batching**: استخدم `batch.commit()` للعمليات المتعددة
4. **Error Handling**: أضف `try/catch` للعمليات الحساسة
5. **Cold Start**: أول استدعاء قد يكون بطيئاً

---

**Created by:** Emergent AI Assistant  
**Date:** January 2025  
**Version:** 1.0
