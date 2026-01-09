# دليل بناء التطبيق في FlutterFlow - Joulani Family App

## 📋 المحتويات
1. [إعداد المشروع](#1-إعداد-المشروع)
2. [ربط Firebase](#2-ربط-firebase)
3. [إعداد المصادقة](#3-إعداد-المصادقة)
4. [بناء الصفحات](#4-بناء-الصفحات)
5. [إعداد التنقل](#5-إعداد-التنقل)
6. [دعم RTL والعربية](#6-دعم-rtl-والعربية)
7. [ربط Firestore](#7-ربط-firestore)
8. [الإشعارات FCM](#8-الإشعارات-fcm)

---

## 1. إعداد المشروع

### الخطوة 1.1: إنشاء مشروع جديد
1. افتح [FlutterFlow](https://app.flutterflow.io)
2. اضغط **Create New** → **Blank App**
3. **App Name**: `Joulani Family App`
4. اختر **Enable Web** إذا أردت نسخة ويب

### الخطوة 1.2: إعدادات المشروع الأساسية
1. اذهب إلى **Settings** ⚙️ (أيقونة الترس)
2. في **General**:
   - **App Name**: `تطبيق عائلة الجولاني`
   - **Package Name**: `com.joulani.familyapp`
3. في **Design System**:
   - Primary Color: `#9B7EBD`
   - Secondary Color: `#E5D4F1`
   - Background: `#F5F3F8`

### الخطوة 1.3: إضافة الخطوط العربية
1. اذهب إلى **Settings** → **Design System** → **Typography**
2. اضغط **Add Custom Font**
3. أضف خط **Cairo** أو **Tajawal** من Google Fonts
4. اجعله الخط الافتراضي

---

## 2. ربط Firebase

### الخطوة 2.1: إنشاء مشروع Firebase
1. اذهب إلى [Firebase Console](https://console.firebase.google.com)
2. اضغط **Add Project** → اسم المشروع: `joulani-family-app`
3. فعّل **Google Analytics** (اختياري)
4. انتظر إنشاء المشروع

### الخطوة 2.2: ربط FlutterFlow بـ Firebase
1. في FlutterFlow، اذهب إلى **Settings** → **Firebase**
2. اضغط **Connect Firebase Project**
3. سجّل دخول بحساب Google نفسه
4. اختر مشروع `joulani-family-app`
5. انتظر الربط التلقائي

### الخطوة 2.3: تفعيل الخدمات في Firebase

#### Firestore:
1. Firebase Console → **Firestore Database**
2. **Create Database** → اختر **Production Mode**
3. اختر أقرب موقع (مثل `europe-west1`)
4. انسخ Security Rules من ملف `03_FIREBASE_SECURITY_RULES.md`

#### Authentication:
1. Firebase Console → **Authentication**
2. **Get Started**
3. **Sign-in method** → **Phone** → **Enable**
4. أضف أرقام للاختبار في **Phone numbers for testing**

#### Storage:
1. Firebase Console → **Storage**
2. **Get Started** → اختر **Production Mode**
3. انسخ Storage Rules من ملف `03_FIREBASE_SECURITY_RULES.md`

#### Cloud Functions:
1. Firebase Console → **Functions**
2. **Get Started** (يتطلب Blaze Plan)
3. ارفع الكود من ملف `04_CLOUD_FUNCTIONS.md`

---

## 3. إعداد المصادقة (Phone Auth)

### الخطوة 3.1: تفعيل Phone Auth في FlutterFlow
1. **Settings** → **Firebase** → **Authentication**
2. فعّل **Phone Sign In**

### الخطوة 3.2: إنشاء صفحة تسجيل الدخول

#### صفحة إدخال رقم الهاتف:
1. أنشئ صفحة جديدة: **PhoneLoginPage**
2. أضف العناصر:
   - **Image** (شعار العائلة)
   - **Text**: "مرحباً بك في تطبيق العائلة"
   - **TextField** للرقم (Phone Number Input)
     - Keyboard Type: Phone
     - Hint: "أدخل رقم هاتفك"
   - **Button**: "إرسال رمز التحقق"

3. **Action على الزر**:
   ```
   Action: Phone Auth - Send SMS Code
   Phone Number: [من الـ TextField]
   ```

#### صفحة إدخال OTP:
1. أنشئ صفحة: **OTPVerificationPage**
2. أضف العناصر:
   - **Text**: "أدخل رمز التحقق"
   - **PinCodeTextField** (6 خانات)
   - **Button**: "تحقق"
   - **TextButton**: "إعادة إرسال الرمز"

3. **Action على زر التحقق**:
   ```
   Action: Phone Auth - Verify SMS Code
   SMS Code: [من الـ PinCode]
   
   On Success:
   - Query Firestore: users where uid == [Auth User UID]
   - If exists → Navigate to HomePage
   - If not exists → Navigate to RegistrationPage
   ```

---

## 4. بناء الصفحات

### 4.1 صفحة التسجيل (RegistrationPage)

#### التصميم:
```
┌─────────────────────────────────┐
│       إكمال التسجيل              │
│                                 │
│ [الاسم الأول]                   │
│ [اسم الأب]                      │
│ [اسم الجد]                      │
│ [الرقم الوطني]                  │
│                                 │
│ الحالة الاجتماعية:              │
│ ○ متزوج  ○ غير متزوج           │
│                                 │
│ الجنس:                         │
│ ○ ذكر  ○ أنثى                  │
│                                 │
│ ☑️ الأب من عائلة جولاني         │
│ ☐ الأم من عائلة جولاني          │
│                                 │
│        [تسجيل]                  │
└─────────────────────────────────┘
```

#### الحقول:
1. **TextField** - الاسم الأول (firstName)
2. **TextField** - اسم الأب (fatherName)
3. **TextField** - اسم الجد (grandfatherName)
4. **TextField** - الرقم الوطني (nationalId)
5. **RadioButtonGroup** - الحالة الاجتماعية
   - Options: `متزوج`, `غير متزوج`
6. **RadioButtonGroup** - الجنس
   - Options: `ذكر`, `أنثى`
7. **Switch** - هل الأب من جولاني
8. **Switch** - هل الأم من جولاني

#### Action على زر التسجيل:
```
1. Validate Form
2. Create Firestore Document:
   Collection: users
   Document ID: [Auth User UID]
   Fields:
   - uid: [Auth User UID]
   - phoneNumber: [Auth User Phone]
   - firstName: [TextField Value]
   - fatherName: [TextField Value]
   - grandfatherName: [TextField Value]
   - nationalId: [TextField Value]
   - maritalStatus: [Radio Value]
   - gender: [Radio Value]
   - isFatherFromJoulani: [Switch Value]
   - isMotherFromJoulani: [Switch Value]
   - role: "user"
   - accountStatus: "pending"
   - isApproved: false
   - createdAt: [Server Timestamp]

3. Navigate to: PendingApprovalPage
```

---

### 4.2 صفحة انتظار الموافقة (PendingApprovalPage)

#### التصميم:
```
┌─────────────────────────────────┐
│                                 │
│           ⏳                    │
│                                 │
│    تم إرسال طلبك بنجاح!         │
│                                 │
│    بانتظار موافقة الإدارة       │
│    سيتم إشعارك فور الموافقة     │
│                                 │
│       [تسجيل الخروج]            │
└─────────────────────────────────┘
```

#### Logic:
أضف **Backend Query** يستمع لتغييرات المستخدم:
```
Stream: users/{uid}
On Change:
  If accountStatus == "approved" → Navigate to HomePage
```

---

### 4.3 الصفحة الرئيسية (HomePage)

#### التصميم:
```
┌─────────────────────────────────┐
│ مرحباً، [اسم المستخدم]! 👋      │
│ [صورة]                          │
├─────────────────────────────────┤
│ 📢 الإشعارات (5)               │
│                                 │
│ 💍 باقي على عرس محمد 3 أيام!   │
│ [عرض الكل]                      │
├─────────────────────────────────┤
│ ┌──────┐ ┌──────┐ ┌──────┐     │
│ │الأنشطة│ │الطوارئ│ │الدردشة│    │
│ │  (3) │ │  🚨  │ │ 💬   │     │
│ └──────┘ └──────┘ └──────┘     │
│ ┌──────┐ ┌──────┐ ┌──────┐     │
│ │الإشعار│ │الدفعات│ │الملف │     │
│ │  (5) │ │ 💰   │ │ 👤   │     │
│ └──────┘ └──────┘ └──────┘     │
└─────────────────────────────────┘
```

#### العناصر:
1. **Row** للترحيب:
   - Text: "مرحباً، {currentUser.firstName}!"
   - CircleImage: صورة المستخدم

2. **Container** للإشعارات:
   - Backend Query: notifications where receiverId == uid, limit 1
   - عرض أحدث إشعار

3. **GridView** (2 أعمدة، 3 صفوف) للاختصارات:
   - كل خلية: Container مع Icon و Text و Badge

#### تصميم بطاقة الاختصار:
```dart
Container(
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(16),
    boxShadow: [...]
  ),
  child: Column(
    children: [
      Icon(...),
      Text('الأنشطة'),
      Badge(count: 3) // إذا وجد
    ]
  )
)
```

---

### 4.4 صفحة الأنشطة (ActivitiesPage)

#### التصميم:
```
┌─────────────────────────────────┐
│ الأنشطة                    🔍   │
├─────────────────────────────────┤
│ [الكل][الأعراس][الخطوبة][...]  │
├─────────────────────────────────┤
│ ┌─────────────────────────────┐ │
│ │ [صورة]                      │ │
│ │ 💍 عرس محمد وسارة           │ │
│ │ منذ ساعتين | محمد جولاني    │ │
│ │ 👁️ 234 | ❤️ 56 | 💬 12     │ │
│ └─────────────────────────────┘ │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ [بطاقة أخرى...]             │ │
│ └─────────────────────────────┘ │
│                                 │
│                          [+]   │
└─────────────────────────────────┘
```

#### العناصر:
1. **AppBar** مع عنوان وأيقونة بحث
2. **ChoiceChips** للفئات:
   ```
   Categories: [الكل, الأعراس, الخطوبة, الواليد, الوفيات, الاجتماعات, التهنئة, نشاط شبابي]
   ```
3. **ListView** مع Backend Query:
   ```
   Collection: family_activities
   Filters:
   - status == "approved"
   - category == [Selected Chip] (if not "الكل")
   Order: createdAt DESC
   ```
4. **FAB** (زر عائم) للإضافة

#### تصميم بطاقة النشاط:
```
Card(
  child: Column(
    children: [
      Image (if imageUrl exists),
      ListTile(
        leading: CategoryIcon,
        title: activity.title,
        subtitle: "${activity.createdBy} • ${timeAgo(activity.createdAt)}"
      ),
      Row(
        children: [
          Icon(views) + Text(viewsCount),
          Icon(heart) + Text(likesCount),
          Icon(comment) + Text(commentsCount)
        ]
      )
    ]
  )
)
```

---

### 4.5 صفحة إضافة نشاط (AddActivityPage)

#### التصميم:
```
┌─────────────────────────────────┐
│ ← إضافة نشاط جديد               │
├─────────────────────────────────┤
│                                 │
│ اختر نوع النشاط:                │
│ ┌─────┐ ┌─────┐ ┌─────┐        │
│ │💍   │ │💐   │ │👶   │        │
│ │أعراس │ │خطوبة │ │واليد│        │
│ └─────┘ └─────┘ └─────┘        │
│ ┌─────┐ ┌─────┐ ┌─────┐        │
│ │🕊️   │ │🤝   │ │🎉   │        │
│ │وفيات │ │اجتماع│ │تهنئة│        │
│ └─────┘ └─────┘ └─────┘        │
│                                 │
│ ─────────────────────────────── │
│                                 │
│ [حقول ديناميكية حسب النوع]     │
│                                 │
│           [نشر]                 │
└─────────────────────────────────┘
```

#### Logic:
1. **State Variable**: selectedCategory (string)
2. عند اختيار نوع، أظهر الحقول المناسبة:

```
If selectedCategory == "الأعراس" || "الخطوبة":
  - اسم العريس
  - اسم العروس
  - التاريخ والوقت
  - المكان
  - صورة (اختياري)
  - تفاصيل

If selectedCategory == "الواليد":
  - اسم المولود
  - تاريخ الولادة
  - رسالة تهنئة
  - صورة (اختياري)

... وهكذا
```

#### Action على زر النشر:
```
1. Validate Form
2. Upload Image (if selected) → Get URL
3. Create Firestore Document:
   Collection: family_activities
   Document ID: Auto
   Fields:
   - category: [selectedCategory]
   - title: [dynamic based on category]
   - createdBy: [currentUser.firstName + " " + currentUser.fatherName]
   - creatorId: [currentUser.uid]
   - status: "pending"
   - isApproved: false
   - createdAt: [Server Timestamp]
   - ... (باقي الحقول)

4. Show SnackBar: "تم إرسال النشاط للمراجعة"
5. Navigate Back
```

---

### 4.6 صفحة الاستغاثة (EmergencyPage)

#### التصميم:
```
┌─────────────────────────────────┐
│                                 │
│            🚨                   │
│                                 │
│      استغاثة طارئة              │
│                                 │
│   عند الضغط على الزر، سيتم:    │
│   • إرسال موقعك الحالي          │
│   • إشعار الإدارة فوراً         │
│                                 │
│   [    إرسال استغاثة    ]      │
│                                 │
└─────────────────────────────────┘
```

#### Action على الزر:
```
1. Show Confirmation Dialog:
   "هل أنت متأكد من إرسال استغاثة طارئة؟"

2. If Confirmed:
   a. Get Current Location (requires permission)
   b. Create Firestore Document:
      Collection: emergency_requests
      Fields:
      - senderId: [currentUser.uid]
      - senderName: [currentUser fullName]
      - lat: [location.lat]
      - lng: [location.lng]
      - locationName: [Reverse Geocode result]
      - status: "open"
      - createdAt: [Server Timestamp]
   
   c. Show Success Message: "تم إرسال الاستغاثة"
```

---

### 4.7 صفحة الدردشة (ChatPage)

#### قائمة المحادثات:
```
┌─────────────────────────────────┐
│ الدردشة                    🔍   │
├─────────────────────────────────┤
│ ┌─────────────────────────────┐ │
│ │ [صورة] محمد جولاني    (2)  │ │
│ │        أهلاً كيف حالك؟     │ │
│ │        منذ 10 دقائق        │ │
│ └─────────────────────────────┘ │
│ ─────────────────────────────── │
│ ┌─────────────────────────────┐ │
│ │ [صورة] أحمد جولاني         │ │
│ │        مرحبا               │ │
│ │        منذ ساعة            │ │
│ └─────────────────────────────┘ │
│                                 │
│                          [+]   │
└─────────────────────────────────┘
```

#### Backend Query:
```
Collection: chats
Filter: members array-contains [currentUser.uid]
Order: lastMessageTime DESC
```

#### غرفة الدردشة:
```
┌─────────────────────────────────┐
│ ← محمد جولاني                   │
├─────────────────────────────────┤
│                                 │
│     ┌─────────────────┐         │
│     │ السلام عليكم    │         │
│     │           10:30 │         │
│     └─────────────────┘         │
│                                 │
│         ┌─────────────────┐     │
│         │ وعليكم السلام  │     │
│         │ 10:32      ✓✓  │     │
│         └─────────────────┘     │
│                                 │
├─────────────────────────────────┤
│ [اكتب رسالة...]       [إرسال] │
└─────────────────────────────────┘
```

#### Backend Query للرسائل:
```
Collection: chats/{chatId}/messages
Order: createdAt ASC
Stream: true (للتحديث الفوري)
```

#### Action إرسال رسالة:
```
1. Create Document:
   Collection: chats/{chatId}/messages
   Fields:
   - senderId: [currentUser.uid]
   - senderName: [currentUser.fullName]
   - message: [TextField value]
   - createdAt: [Server Timestamp]

2. Update Chat Document:
   - lastMessage: [message]
   - lastMessageTime: [Server Timestamp]

3. Clear TextField
```

---

### 4.8 صفحات الأدمن

#### صفحة موافقات المستخدمين (AdminUsersPage):
```
Backend Query:
  Collection: users
  Filter: accountStatus == "pending"
  Order: createdAt DESC

Actions:
  - Approve: Update user.accountStatus = "approved", isApproved = true
  - Reject: Update user.accountStatus = "rejected"
```

#### صفحة موافقات المنشورات (AdminPostsPage):
```
Backend Query:
  Collection: family_activities
  Filter: status == "pending"
  Order: createdAt DESC

Actions:
  - Approve: Update activity.status = "approved", isApproved = true
  - Reject: Update activity.status = "rejected"
```

#### صفحة إدارة الدفعات (AdminPaymentsPage):
```
Backend Query:
  Collection: users
  Filters:
  - accountStatus == "approved"
  - gender == "ذكر"
  - maritalStatus == "متزوج"

For each user:
  - Sub-query: users/{uid}/annual_payments/{currentYear}
  - Show: requiredAmount, paidAmount, remainingAmount, status

Actions:
  - Add Payment: Create transaction, update annual_payment
```

---

## 5. إعداد التنقل (Navigation)

### الخطوة 5.1: NavBar (شريط التنقل السفلي)
1. أنشئ **Custom NavBar Widget**
2. الأيقونات:
   - 🏠 الرئيسية → HomePage
   - 📋 الأنشطة → ActivitiesPage
   - 💬 الدردشة → ChatPage
   - 👤 الملف → ProfilePage

### الخطوة 5.2: Conditional Navigation
```
عند تشغيل التطبيق:

1. Check if user is logged in:
   - No → PhoneLoginPage
   - Yes → Continue

2. Check user document exists:
   - No → RegistrationPage
   - Yes → Continue

3. Check accountStatus:
   - "pending" → PendingApprovalPage
   - "rejected" → RejectedPage
   - "approved" → HomePage
```

### الخطوة 5.3: Role-Based Pages
```
في HomePage، أضف زر "لوحة التحكم" (مخفي افتراضياً):

Conditional Visibility:
  Show if: currentUser.role == "admin" || currentUser.role == "moderator"

On Tap → Navigate to AdminDashboardPage
```

---

## 6. دعم RTL والعربية

### الخطوة 6.1: إعداد RTL
1. **Settings** → **General** → **Localization**
2. فعّل **RTL Support**
3. اختر **Arabic** كلغة افتراضية

### الخطوة 6.2: تعديل التصميم
- جميع النصوص: Text Align = Right
- جميع الأيقونات: تأكد من انعكاسها
- ListView: تأكد من RTL
- Row: عكس ترتيب العناصر إذا لزم

### الخطوة 6.3: الخطوط
تأكد من استخدام خط عربي في:
- AppBar titles
- Body text
- Buttons
- Input fields

---

## 7. ربط Firestore

### الخطوة 7.1: إنشاء Backend Queries

لكل صفحة، أنشئ Backend Query:

```
HomePage:
  - currentUser: users/{uid}
  - recentNotifications: notifications where receiverId == uid, limit 5

ActivitiesPage:
  - activities: family_activities where status == "approved"

ChatPage:
  - chats: chats where members array-contains uid

AdminPages:
  - pendingUsers: users where accountStatus == "pending"
  - pendingActivities: family_activities where status == "pending"
```

### الخطوة 7.2: إنشاء Indexes
عند تشغيل التطبيق، إذا ظهر خطأ Index، اضغط على الرابط المرفق لإنشائه تلقائياً.

---

## 8. الإشعارات FCM

### الخطوة 8.1: تفعيل FCM
1. **Settings** → **Firebase** → **Cloud Messaging**
2. فعّل **Push Notifications**

### الخطوة 8.2: حفظ FCM Token
في **HomePage** (onPageLoad):
```
1. Get FCM Token
2. Update User Document:
   Field: fcmToken = [token]
```

### الخطوة 8.3: التعامل مع الإشعارات
```
On Notification Tap:
  - Check notification.type
  - Navigate to appropriate page based on deepLink
```

---

## 📝 قائمة المراجعة النهائية

### قبل النشر:
- [ ] اختبار Phone Auth على أجهزة حقيقية
- [ ] اختبار جميع الأدوار (Admin, Moderator, User)
- [ ] اختبار RTL على جميع الصفحات
- [ ] اختبار الإشعارات
- [ ] اختبار الدفعات السنوية
- [ ] اختبار الاستغاثة مع GPS
- [ ] مراجعة Security Rules
- [ ] نشر Cloud Functions
- [ ] إنشاء جميع Firestore Indexes

### للنشر:
1. FlutterFlow → **Deploy** → **Build APK/iOS**
2. أو **Publish to Play Store/App Store**

---

## 🔗 الملفات المرتبطة

1. [وثيقة المتطلبات](./01_PRD_ARABIC.md)
2. [مخطط قاعدة البيانات](./02_FIRESTORE_SCHEMA.md)
3. [قواعد الأمان](./03_FIREBASE_SECURITY_RULES.md)
4. [Cloud Functions](./04_CLOUD_FUNCTIONS.md)

---

**Created by:** Emergent AI Assistant  
**Date:** January 2025  
**Version:** 1.0
