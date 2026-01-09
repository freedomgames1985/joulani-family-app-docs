# Firestore Database Schema - Joulani Family App

## 📊 Collections Structure

### 1️⃣ **users** (Root Collection)
```
Collection: users
Document ID: {uid} (from Firebase Auth)

Fields:
├─ uid: string (same as document ID)
├─ phoneNumber: string (from Firebase Auth)
├─ firstName: string
├─ fatherName: string
├─ grandfatherName: string
├─ nationalId: string
├─ maritalStatus: string ("متزوج" | "غير متزوج")
├─ gender: string ("ذكر" | "أنثى")
├─ isFatherFromJoulani: boolean
├─ isMotherFromJoulani: boolean
├─ role: string ("admin" | "moderator" | "user")
├─ accountStatus: string ("pending" | "approved" | "rejected")
├─ isApproved: boolean
├─ photoUrl: string (optional)
├─ createdAt: timestamp
├─ approvedAt: timestamp (optional)
├─ marriedAt: timestamp (optional, when changed to married)
├─ maritalStatusUpdatedAt: timestamp (optional)
└─ paymentPlan: map (optional, only for married males)
    ├─ requiredAmount: number (250)
    ├─ startYear: number (year married + 1)
    └─ payerRef: reference (usually self)

Subcollections:
├─ annual_payments/{year}
└─ payment_transactions/{txId}
```

**Indexes Needed:**
```javascript
// Composite Index 1
Collection: users
Fields: accountStatus (Ascending), createdAt (Descending)

// Composite Index 2
Collection: users
Fields: gender (Ascending), maritalStatus (Ascending), accountStatus (Ascending)

// Composite Index 3
Collection: users
Fields: role (Ascending), accountStatus (Ascending)
```

---

### 2️⃣ **users/{uid}/annual_payments** (Subcollection)
```
Collection: users/{uid}/annual_payments
Document ID: {year} (e.g., "2027", "2026")

Fields:
├─ year: number
├─ requiredAmount: number (250)
├─ paidAmount: number (default: 0)
├─ remainingAmount: number (requiredAmount - paidAmount)
├─ status: string ("unpaid" | "partial" | "paid")
├─ createdAt: timestamp
└─ updatedAt: timestamp
```

**No Indexes Needed** (subcollection is small)

---

### 3️⃣ **users/{uid}/payment_transactions** (Subcollection)
```
Collection: users/{uid}/payment_transactions
Document ID: auto-generated

Fields:
├─ year: number
├─ amount: number
├─ note: string (optional)
├─ recordedBy: reference (to users/{adminUid})
└─ createdAt: timestamp
```

**Indexes Needed:**
```javascript
// Composite Index
Collection: users/{uid}/payment_transactions
Fields: year (Descending), createdAt (Descending)
```

---

### 4️⃣ **family_activities** (Root Collection)
```
Collection: family_activities
Document ID: auto-generated

Fields:
├─ category: string ("الأعراس" | "الخطوبة" | "الواليد" | "الوفيات" | "الاجتماعات" | "التهنئة" | "نشاط شبابي")
├─ title: string
├─ description: string (optional)
├─ createdBy: string (user display name)
├─ creatorId: string (uid)
├─ createdAt: timestamp
├─ isApproved: boolean (default: false)
├─ status: string ("pending" | "approved" | "rejected")
├─ eventDate: timestamp (optional, for events with dates)
├─ time: string (optional, e.g., "7:00 مساءً")
├─ locationName: string (optional)
├─ imageUrl: string (optional, Firebase Storage path)
├─ viewsCount: number (default: 0)
├─ likesCount: number (default: 0)
├─ commentsCount: number (default: 0)
├─ groomName: string (optional, for weddings/engagements)
├─ brideName: string (optional, for weddings/engagements)
├─ babyName: string (optional, for births)
└─ deceasedName: string (optional, for deaths)

Subcollection:
└─ comments/{commentId}
```

**Indexes Needed:**
```javascript
// Composite Index 1
Collection: family_activities
Fields: status (Ascending), createdAt (Descending)

// Composite Index 2
Collection: family_activities
Fields: category (Ascending), status (Ascending), createdAt (Descending)

// Composite Index 3
Collection: family_activities
Fields: isApproved (Ascending), createdAt (Descending)

// Composite Index 4
Collection: family_activities
Fields: status (Ascending), eventDate (Ascending)
```

---

### 5️⃣ **family_activities/{activityId}/comments** (Subcollection)
```
Collection: family_activities/{activityId}/comments
Document ID: auto-generated

Fields:
├─ userId: string
├─ userName: string
├─ userPhotoUrl: string (optional)
├─ text: string
└─ createdAt: timestamp
```

**Indexes Needed:**
```javascript
// Single Field Index
Collection: family_activities/{activityId}/comments
Fields: createdAt (Descending)
```

---

### 6️⃣ **emergency_requests** (Root Collection)
```
Collection: emergency_requests
Document ID: auto-generated

Fields:
├─ senderId: string (uid)
├─ senderName: string
├─ message: string (optional)
├─ locationName: string (optional, e.g., "رام الله - شارع الإرسال")
├─ lat: number (latitude)
├─ lng: number (longitude)
├─ status: string ("open" | "closed")
└─ createdAt: timestamp

Subcollection:
└─ commentEmergency/{commentId}
```

**Indexes Needed:**
```javascript
// Composite Index
Collection: emergency_requests
Fields: status (Ascending), createdAt (Descending)
```

---

### 7️⃣ **emergency_requests/{emergencyId}/commentEmergency** (Subcollection)
```
Collection: emergency_requests/{emergencyId}/commentEmergency
Document ID: auto-generated

Fields:
├─ userId: string
├─ userName: string
├─ text: string
└─ createdAt: timestamp
```

---

### 8️⃣ **notifications** (Root Collection)
```
Collection: notifications
Document ID: auto-generated

Fields:
├─ receiverId: string (uid)
├─ title: string
├─ body: string
├─ type: string ("wedding" | "comment" | "emergency" | "approval" | "payment" | "reminder")
├─ deepLink: string (optional, e.g., "/activities/abc123")
├─ isRead: boolean (default: false)
├─ eventDate: timestamp (optional, for event reminders)
└─ createdAt: timestamp
```

**Indexes Needed:**
```javascript
// Composite Index 1
Collection: notifications
Fields: receiverId (Ascending), createdAt (Descending)

// Composite Index 2
Collection: notifications
Fields: receiverId (Ascending), isRead (Ascending), createdAt (Descending)
```

---

### 9️⃣ **chats** (Root Collection)
```
Collection: chats
Document ID: auto-generated

Fields:
├─ members: array<string> (list of uids, e.g., ["uid1", "uid2"])
├─ memberNames: map (e.g., {"uid1": "أحمد", "uid2": "محمد"})
├─ lastMessage: string (optional)
├─ lastMessageTime: timestamp (optional)
├─ unreadCount: map (e.g., {"uid1": 2, "uid2": 0})
└─ createdAt: timestamp

Subcollection:
└─ messages/{messageId}
```

**Indexes Needed:**
```javascript
// Array Contains Index
Collection: chats
Fields: members (Array Contains), lastMessageTime (Descending)
```

---

### 🔟 **chats/{chatId}/messages** (Subcollection)
```
Collection: chats/{chatId}/messages
Document ID: auto-generated

Fields:
├─ senderId: string
├─ senderName: string
├─ message: string
└─ createdAt: timestamp
```

**Indexes Needed:**
```javascript
// Single Field Index
Collection: chats/{chatId}/messages
Fields: createdAt (Ascending)
```

---

## 🔐 Important Notes

### **Data Relationships:**
1. **Users → Annual Payments**: 1-to-Many (Subcollection)
2. **Users → Payment Transactions**: 1-to-Many (Subcollection)
3. **Activities → Comments**: 1-to-Many (Subcollection)
4. **Emergency → Comments**: 1-to-Many (Subcollection)
5. **Chats → Messages**: 1-to-Many (Subcollection)
6. **Users ← Notifications**: 1-to-Many (Query by receiverId)

### **Storage Paths:**
```
Firebase Storage:
├─ users/{uid}/profile.jpg
├─ activities/{activityId}/image.jpg
└─ activities/{activityId}/image_{index}.jpg
```

### **Firestore Limits:**
- Max document size: 1 MB
- Max subcollection depth: 100
- Max array elements: 20,000
- Max writes per transaction: 500

### **Best Practices:**
1. ✅ Use subcollections for 1-to-Many relationships
2. ✅ Store references instead of duplicating data
3. ✅ Create composite indexes for complex queries
4. ✅ Use server timestamps (`FieldValue.serverTimestamp()`)
5. ✅ Batch writes when updating multiple documents
6. ✅ Denormalize data for read-heavy operations

---

## 📝 Example Documents

### Example User Document:
```json
{
  "uid": "user_abc123",
  "phoneNumber": "+970599123456",
  "firstName": "أحمد",
  "fatherName": "محمد",
  "grandfatherName": "علي",
  "nationalId": "123456789",
  "maritalStatus": "متزوج",
  "gender": "ذكر",
  "isFatherFromJoulani": true,
  "isMotherFromJoulani": false,
  "role": "user",
  "accountStatus": "approved",
  "isApproved": true,
  "photoUrl": "users/user_abc123/profile.jpg",
  "createdAt": "2026-01-01T10:00:00Z",
  "approvedAt": "2026-01-02T14:30:00Z",
  "marriedAt": "2026-06-15T16:00:00Z",
  "paymentPlan": {
    "requiredAmount": 250,
    "startYear": 2027,
    "payerRef": "/users/user_abc123"
  }
}
```

### Example Activity Document:
```json
{
  "category": "الأعراس",
  "title": "عرس محمد وسارة",
  "description": "يسعدنا دعوتكم لحضور زفاف...",
  "createdBy": "محمد جولاني",
  "creatorId": "user_xyz789",
  "createdAt": "2026-01-09T12:00:00Z",
  "isApproved": true,
  "status": "approved",
  "eventDate": "2026-02-15T19:00:00Z",
  "time": "7:00 مساءً",
  "locationName": "رام الله - قاعة النور",
  "imageUrl": "activities/act_123/image.jpg",
  "viewsCount": 234,
  "likesCount": 56,
  "commentsCount": 12,
  "groomName": "محمد",
  "brideName": "سارة"
}
```

### Example Payment Document:
```json
{
  "year": 2027,
  "requiredAmount": 250,
  "paidAmount": 150,
  "remainingAmount": 100,
  "status": "partial",
  "createdAt": "2027-01-01T00:00:00Z",
  "updatedAt": "2027-03-15T10:30:00Z"
}
```

### Example Notification Document:
```json
{
  "receiverId": "user_abc123",
  "title": "💍 عرس جديد",
  "body": "عرس محمد & سارة بتاريخ 15/2/2026",
  "type": "wedding",
  "deepLink": "/activities/act_123",
  "isRead": false,
  "eventDate": "2026-02-15T19:00:00Z",
  "createdAt": "2026-01-09T12:05:00Z"
}
```

---

**Created by:** Emergent AI Assistant  
**Date:** January 9, 2025  
**Version:** 1.0
