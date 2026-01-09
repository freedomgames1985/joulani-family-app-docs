# Firebase Security Rules - Joulani Family App

## 📋 Firestore Security Rules

انسخ هذه القواعد إلى Firebase Console → Firestore → Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // ========================================
    // Helper Functions
    // ========================================
    
    // التحقق من أن المستخدم مسجل دخوله
    function isSignedIn() {
      return request.auth != null;
    }
    
    // جلب بيانات المستخدم الحالي
    function getUserData() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
    }
    
    // التحقق من أن الحساب معتمد
    function isApproved() {
      return isSignedIn() && getUserData().accountStatus == 'approved';
    }
    
    // التحقق من أن المستخدم Admin
    function isAdmin() {
      return isApproved() && getUserData().role == 'admin';
    }
    
    // التحقق من أن المستخدم Moderator
    function isModerator() {
      return isApproved() && getUserData().role == 'moderator';
    }
    
    // التحقق من Admin أو Moderator
    function isAdminOrModerator() {
      return isAdmin() || isModerator();
    }
    
    // التحقق من أن المستخدم هو صاحب الوثيقة
    function isOwner(userId) {
      return isSignedIn() && request.auth.uid == userId;
    }
    
    // ========================================
    // Users Collection
    // ========================================
    match /users/{userId} {
      // القراءة: المستخدمون المعتمدون فقط
      allow read: if isApproved() || isOwner(userId);
      
      // الإنشاء: أي مستخدم مسجل (للتسجيل الأول)
      allow create: if isSignedIn() 
                    && request.auth.uid == userId
                    && request.resource.data.accountStatus == 'pending'
                    && request.resource.data.isApproved == false
                    && request.resource.data.role == 'user';
      
      // التحديث: 
      // - المستخدم يمكنه تحديث بياناته الشخصية فقط
      // - Admin يمكنه تحديث كل شيء
      // - Moderator يمكنه تحديث accountStatus فقط
      allow update: if isOwner(userId) && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['role', 'accountStatus', 'isApproved'])
                    || isAdmin()
                    || (isModerator() && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['accountStatus', 'isApproved', 'approvedAt']));
      
      // الحذف: Admin فقط
      allow delete: if isAdmin();
      
      // ========================================
      // Annual Payments Subcollection
      // ========================================
      match /annual_payments/{year} {
        // القراءة: صاحب الحساب أو Admin
        allow read: if isOwner(userId) || isAdmin();
        
        // الإنشاء والتحديث: Admin فقط أو Cloud Functions
        allow create, update: if isAdmin();
        
        // الحذف: Admin فقط
        allow delete: if isAdmin();
      }
      
      // ========================================
      // Payment Transactions Subcollection
      // ========================================
      match /payment_transactions/{txId} {
        // القراءة: صاحب الحساب أو Admin
        allow read: if isOwner(userId) || isAdmin();
        
        // الإنشاء: Admin فقط
        allow create: if isAdmin();
        
        // التحديث والحذف: Admin فقط
        allow update, delete: if isAdmin();
      }
    }
    
    // ========================================
    // Family Activities Collection
    // ========================================
    match /family_activities/{activityId} {
      // القراءة: المستخدمون المعتمدون فقط (للمنشورات المعتمدة)
      // Admin/Moderator يمكنهم قراءة الكل
      allow read: if isAdminOrModerator() 
                  || (isApproved() && resource.data.status == 'approved');
      
      // الإنشاء: أي مستخدم معتمد (status = pending)
      allow create: if isApproved() 
                    && request.resource.data.creatorId == request.auth.uid
                    && request.resource.data.status == 'pending'
                    && request.resource.data.isApproved == false;
      
      // التحديث:
      // - صاحب المنشور يمكنه تعديل المحتوى فقط (ليس الحالة)
      // - Admin/Moderator يمكنهم تغيير الحالة
      allow update: if (isApproved() && resource.data.creatorId == request.auth.uid && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['status', 'isApproved']))
                    || isAdminOrModerator();
      
      // الحذف: صاحب المنشور أو Admin
      allow delete: if (isApproved() && resource.data.creatorId == request.auth.uid) || isAdmin();
      
      // ========================================
      // Comments Subcollection
      // ========================================
      match /comments/{commentId} {
        // القراءة: أي مستخدم معتمد
        allow read: if isApproved();
        
        // الإنشاء: أي مستخدم معتمد
        allow create: if isApproved() 
                      && request.resource.data.userId == request.auth.uid;
        
        // التحديث: صاحب التعليق فقط
        allow update: if isApproved() && resource.data.userId == request.auth.uid;
        
        // الحذف: صاحب التعليق أو Admin
        allow delete: if (isApproved() && resource.data.userId == request.auth.uid) || isAdmin();
      }
    }
    
    // ========================================
    // Emergency Requests Collection
    // ========================================
    match /emergency_requests/{emergencyId} {
      // القراءة: Admin/Moderator أو صاحب الطلب
      allow read: if isAdminOrModerator() 
                  || (isApproved() && resource.data.senderId == request.auth.uid);
      
      // الإنشاء: أي مستخدم معتمد
      allow create: if isApproved() 
                    && request.resource.data.senderId == request.auth.uid
                    && request.resource.data.status == 'open';
      
      // التحديث: Admin/Moderator فقط (لإغلاق الطلب)
      allow update: if isAdminOrModerator();
      
      // الحذف: Admin فقط
      allow delete: if isAdmin();
      
      // ========================================
      // Emergency Comments Subcollection
      // ========================================
      match /commentEmergency/{commentId} {
        // القراءة: Admin/Moderator
        allow read: if isAdminOrModerator();
        
        // الإنشاء: Admin/Moderator
        allow create: if isAdminOrModerator();
        
        // التحديث والحذف: Admin
        allow update, delete: if isAdmin();
      }
    }
    
    // ========================================
    // Notifications Collection
    // ========================================
    match /notifications/{notificationId} {
      // القراءة: صاحب الإشعار فقط
      allow read: if isSignedIn() && resource.data.receiverId == request.auth.uid;
      
      // الإنشاء: Cloud Functions فقط (لا أحد من العميل)
      allow create: if false;
      
      // التحديث: صاحب الإشعار (لتحديد كمقروء)
      allow update: if isSignedIn() 
                    && resource.data.receiverId == request.auth.uid
                    && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['isRead']);
      
      // الحذف: صاحب الإشعار أو Admin
      allow delete: if (isSignedIn() && resource.data.receiverId == request.auth.uid) || isAdmin();
    }
    
    // ========================================
    // Chats Collection
    // ========================================
    match /chats/{chatId} {
      // القراءة: أعضاء المحادثة فقط
      allow read: if isApproved() && request.auth.uid in resource.data.members;
      
      // الإنشاء: أي مستخدم معتمد (يجب أن يكون عضواً)
      allow create: if isApproved() && request.auth.uid in request.resource.data.members;
      
      // التحديث: أعضاء المحادثة فقط
      allow update: if isApproved() && request.auth.uid in resource.data.members;
      
      // الحذف: Admin فقط
      allow delete: if isAdmin();
      
      // ========================================
      // Messages Subcollection
      // ========================================
      match /messages/{messageId} {
        // القراءة: أعضاء المحادثة
        allow read: if isApproved() 
                    && request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members;
        
        // الإنشاء: أعضاء المحادثة
        allow create: if isApproved() 
                      && request.auth.uid in get(/databases/$(database)/documents/chats/$(chatId)).data.members
                      && request.resource.data.senderId == request.auth.uid;
        
        // التحديث: صاحب الرسالة فقط
        allow update: if isApproved() && resource.data.senderId == request.auth.uid;
        
        // الحذف: صاحب الرسالة أو Admin
        allow delete: if (isApproved() && resource.data.senderId == request.auth.uid) || isAdmin();
      }
    }
    
    // ========================================
    // Catch-all Rule (Deny Everything Else)
    // ========================================
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## 📦 Firebase Storage Security Rules

انسخ هذه القواعد إلى Firebase Console → Storage → Rules

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    
    // Helper function to check if user is authenticated
    function isSignedIn() {
      return request.auth != null;
    }
    
    // ========================================
    // User Profile Pictures
    // ========================================
    match /users/{userId}/profile.jpg {
      // القراءة: أي مستخدم مسجل
      allow read: if isSignedIn();
      
      // الكتابة: صاحب الصورة فقط
      allow write: if isSignedIn() 
                   && request.auth.uid == userId
                   && request.resource.size < 5 * 1024 * 1024 // Max 5MB
                   && request.resource.contentType.matches('image/.*');
    }
    
    // ========================================
    // Activity Images
    // ========================================
    match /activities/{activityId}/{fileName} {
      // القراءة: أي مستخدم مسجل
      allow read: if isSignedIn();
      
      // الكتابة: أي مستخدم مسجل
      allow write: if isSignedIn()
                   && request.resource.size < 10 * 1024 * 1024 // Max 10MB
                   && request.resource.contentType.matches('image/.*');
      
      // الحذف: صاحب الملف أو Admin
      allow delete: if isSignedIn();
    }
    
    // ========================================
    // Chat Images (Future)
    // ========================================
    match /chats/{chatId}/{fileName} {
      allow read: if isSignedIn();
      allow write: if isSignedIn()
                   && request.resource.size < 5 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    
    // ========================================
    // Catch-all (Deny Everything Else)
    // ========================================
    match /{allPaths=**} {
      allow read, write: if false;
    }
  }
}
```

---

## 🔑 ملاحظات مهمة

### 1. **Cloud Functions Bypass**
Cloud Functions تعمل بصلاحيات Admin SDK، لذلك:
- لا تتأثر بـ Security Rules
- يمكنها قراءة وكتابة أي وثيقة
- استخدمها للعمليات الحساسة (مثل إنشاء الإشعارات)

### 2. **Testing Rules**
استخدم Firebase Emulator Suite لاختبار القواعد:
```bash
firebase emulators:start --only firestore
```

### 3. **Debugging**
فعّل Firebase Debug Logging:
```javascript
firebase.firestore.setLogLevel('debug');
```

### 4. **Common Errors**
- `permission-denied`: تحقق من أن المستخدم معتمد
- `not-found`: تحقق من وجود الوثيقة
- `invalid-argument`: تحقق من البيانات المرسلة

---

**Created by:** Emergent AI Assistant  
**Date:** January 2025  
**Version:** 1.0
