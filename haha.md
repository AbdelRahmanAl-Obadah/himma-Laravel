# Himma - Community Initiatives Platform

## 🎯 الفكرة الأساسية للموقع | Website Concept

**Himma** (الهمة) هو منصة تجمع المجتمع حول فكرة بسيطة لكن قوية: **تحويل الرغبة إلى عمل ملموس**.

### الرؤية Vision
إنشاء نظام بيئي ديجيتالي يشجع المواطنين على المشاركة الفعالة في مشاريع تنموية وتطوعية، سواء كانت اجتماعية أو بيئية أو ثقافية، من خلال نظام تحفيزي يكافئ الالتزام والمشاركة.

### الهدف الرئيسي Main Objective
- **تعبئة المجتمع**: تجميع الأفراد ذوي الاهتمامات المشتركة
- **تسهيل التنظيم**: منصة سهلة الاستخدام لإنشاء وإدارة المشاريع
- **التحفيز والمكافآت**: نظام نقاط شامل يكافئ المشاركين والمُنظمين
- **الشفافية والتتبع**: متابعة تقدم المشاريع والمشاركين

### المميزات الأساسية Key Features
1. **إنشاء مبادرات سهل** - أي شخص يمكنه تنظيم مشروع
2. **نظام نقاط متقدم** - كسب نقاط من الإنشاء والمشاركة والحضور
3. **المكافآت والجوائز** - استبدال النقاط برسائل شكر أو جوائز فعلية
4. **الشراكات** - تعاون مع جهات حكومية وخاصة
5. **دعم اللغات** - دعم كامل للعربية والإنجليزية
6. **التتبع الجغرافي** - معرفة المشاريع بالقرب منك

---

## Overview

**Himma** is a comprehensive community-driven platform built with modern web technologies that connects users, facilitates collaborative initiatives, and rewards active participation. The platform encourages community members to create and join various social and environmental initiatives while earning points and unlocking exclusive rewards.

---

## 📄 الصفحات الرئيسية | Main Pages

### 1. 🏠 صفحة الرئيسية | Home Page
**URL**: `/`
- **الوصف**: نقطة الدخول الأولى للموقع
- **المحتوى**:
  - شعار الموقع والترحيب
  - توضيح الهدف من المنصة
  - أرقام إحصائية (عدد المشاريع، المشاركين، النقاط الموزعة)
  - أمثلة على مشاريع ناجحة
  - دعوة للمشاركة والتسجيل
  - روابط سريعة للشراكات والتطبيق الموبايل

**Users**: الجميع (بدون تسجيل)

---

### 2. 🔐 صفحة تسجيل الدخول والتسجيل | Auth Pages
**URLs**: `/login`, `/register`
- **الوصف**: نقاط الدخول للحسابات
- **المحتوى**:
  - نموذج تسجيل الدخول (البريد الإلكتروني / كلمة المرور)
  - نموذج التسجيل الجديد (الاسم، البريد، كلمة المرور)
  - خيار استرجاع كلمة المرور
  - روابط التنقل بين الصفحات
  - خيارات التسجيل الاجتماعي (إن وجدت)

**Users**: الزوار غير المسجلين

---

### 3. 👤 صفحة الملف الشخصي | User Profile Page
**URL**: `/profile`
- **الوصف**: إدارة بيانات المستخدم الشخصية
- **الأقسام**:

#### أ. معلومات أساسية | Basic Information
  - صورة الملف الشخصي (Avatar) - قابل للتحديث
  - صورة الغلاف (Cover Image) - قابل للتحديث
  - اسم المستخدم والبريد الإلكتروني
  - تاريخ الميلاد والجنس والمدينة
  - رقم الهاتف والسيرة الذاتية
  - شبكات التواصل الاجتماعي (روابط خارجية)

#### ب. إحصائيات | Statistics
  - عدد المشاريع المنشأة
  - عدد المشاريع المشارك فيها
  - إجمالي النقاط المكتسبة
  - عدد الجوائز المستبدلة

#### ج. إعدادات الأمان | Security Settings
  - تغيير كلمة المرور
  - إدارة جلسات الدخول
  - المصادقة الثنائية (إن وجدت)

**Users**: المستخدمون المسجلون (يرون ملفهم الخاص فقط)

---

### 4. 📊 لوحة التحكم | Dashboard Page
**URL**: `/dashboard`
- **الوصف**: المركز الرئيسي للمستخدم
- **المحتوى**:

#### أ. ملخص النشاط | Activity Summary
  - رصيد النقاط الحالي
  - عدد المشاريع المشارك فيها (الجارية)
  - عدد المشاريع المنشأة (الجارية)
  - آخر النشاطات

#### ب. المشاريع الموصى بها | Recommended Initiatives
  - مشاريع قريبة من موقعك (بناءً على الموقع الجغرافي)
  - مشاريع تتناسب مع اهتماماتك
  - مشاريع بحاجة لمشاركين

#### ج. الإشعارات | Notifications
  - تحديثات المشاريع التي تشارك فيها
  - دعوات للانضمام لمشاريع جديدة
  - تنبيهات حول المكافآت والنقاط

#### د. الشراكات | Featured Collaborations
  - روابط سريعة للشركاء

**Users**: المستخدمون المسجلون

---

### 5. 🎯 صفحة المشاريع | Initiatives Pages

#### 5.1 قائمة المشاريع | Initiatives List
**URL**: `/initiatives`
- **الوصف**: عرض جميع المشاريع المتاحة
- **المحتوى**:
  - قائمة بطاقات المشاريع
  - معلومات كل مشروع:
    - الاسم والوصف المختصر
    - الموقع والتاريخ
    - عدد المشاركين الحاليين والحد الأقصى
    - صورة المشروع
    - عدد النقاط المكتسبة من المشاركة
    - حالة المشروع (قادم، جاري، منتهي)

- **الفرز والتصفية**:
  - البحث بالاسم أو الوصف
  - التصفية حسب المدينة/الموقع
  - التصفية حسب نوع المشروع (اجتماعي، بيئي، ثقافي)
  - التصفية حسب حالة المشروع
  - الترتيب حسب الأحدث أو الأقرب أو الأكثر مشاركة

**Users**: الجميع (المسجلون يرون زر الانضمام)

---

#### 5.2 تفاصيل المشروع | Initiative Details
**URL**: `/initiatives/{id}`
- **الوصف**: عرض كامل تفاصيل المشروع
- **المحتوى**:

#### أ. معلومات المشروع | Project Information
  - اسم المشروع والوصف التفصيلي
  - صورة المشروع (غلاف كبير)
  - التاريخ والوقت والموقع
  - الموقع على الخريطة (Google Maps)
  - عدد المشاركين الحالي والحد الأدنى والأقصى
  - النقاط المكتسبة من الانضمام
  - حالة المشروع

#### ب. معلومات المُنظِّم | Organizer Info
  - صورة وبيانات المستخدم المُنشئ
  - عدد المشاريع التي نظمها
  - تقييم المُنظِّم
  - رابط الملف الشخصي

#### ج. المشاركون | Participants
  - قائمة المشاركين بالمشروع
  - صور وأسماء المشاركين
  - حالة كل مشارك (مسجل/حاضر)

#### د. التعليقات والأسئلة | Comments & Q&A (إن وجدت)
  - أسئلة وإجابات الزوار
  - تعليقات المشاركين

#### هـ. أزرار الإجراء | Action Buttons
  - زر "الانضمام" (للمستخدمين المسجلين)
  - زر "مشاركة" (مشاركة المشروع على وسائل التواصل)
  - زر "تعديل" (فقط لمنشئ المشروع)
  - زر "حذف" (فقط لمنشئ المشروع)

**Users**: الجميع (المسجلون فقط يمكنهم الانضمام)

---

#### 5.3 إنشاء مشروع جديد | Create New Initiative
**URL**: `/initiatives/create` أو نموذج في الصفحة الرئيسية
- **الوصف**: نموذج إنشاء مشروع جديد
- **الحقول المطلوبة**:
  - اسم المشروع*
  - الوصف التفصيلي*
  - نوع المشروع (اجتماعي، بيئي، ثقافي، صحي)*
  - المدينة/الموقع*
  - الموقع الجغرافي (خريطة تفاعلية)*
  - التاريخ والوقت*
  - الحد الأدنى للمشاركين*
  - الحد الأقصى للمشاركين*
  - صورة المشروع (اختياري)
  - النقاط المعطاة للمُنشئ (اختياري - قد تكون افتراضية)

- **التحقق**:
  - التحقق من صحة البيانات
  - تحذيرات للتاريخ أو الموقع المريب
  - معاينة المشروع قبل النشر

**Users**: المستخدمون المسجلون

---

### 6. 🏆 صفحة الجوائز والمكافآت | Rewards Page
**URL**: `/rewards` (قد تكون جزء من Dashboard)
- **الوصف**: عرض الجوائز المتاحة للاستبدال
- **المحتوى**:

#### أ. معلومات الحساب | Account Info
  - رصيد النقاط الحالي
  - تاريخ كسب النقاط
  - الجوائز المستبدلة سابقاً

#### ب. الجوائز المتاحة | Available Rewards
  - بطاقات الجوائز بصور وأوصاف
  - عدد النقاط المطلوبة لكل جائزة
  - توفر الجائزة (متاحة/نفدت المخزون)
  - وصف تفصيلي للجائزة
  - طريقة الاستبدال أو الاستلام

#### ج. مرشح الجوائز | Rewards Filter
  - التصفية حسب نوع الجائزة
  - الترتيب حسب عدد النقاط المطلوبة
  - البحث بالاسم

#### د. سجل الاستبدال | Redemption History
  - جدول الجوائز المستبدلة سابقاً
  - تاريخ الاستبدال
  - حالة الاستبدال (معلق/مكتمل/ملغى)

**Users**: المستخدمون المسجلون

---

### 7. 🤝 صفحة الشراكات | Collaborations Page
**URLs**: `/collaborations`, `/collaborators`
- **الوصف**: عرض المنظمات والجهات الشريكة
- **المحتوى**:

#### أ. قائمة الشركاء | Partners List
  - بطاقات المنظمات
  - شعار المنظمة
  - اسم المنظمة ووصفها
  - المجال/القطاع (تكنولوجيا، بيئة، صحة، إلخ)
  - رابط الموقع الرسمي
  - وسائل التواصل

#### ب. تصفية الشركاء | Filter Partners
  - التصفية حسب القطاع/المجال
  - البحث بالاسم
  - ترتيب حسب الأهمية

#### ج. دعوة للشراكة | Partnership Invitation
  - نموذج للتقدم بطلب شراكة جديدة
  - معلومات المنظمة والتفاصيل

**Users**: الجميع

---

### 8. 📱 صفحة التطبيق الموبايل | Mobile App Page
**URL**: `/mobile-app`
- **الوصف**: معلومات عن تطبيق الهاتف المحمول
- **المحتوى**:
  - صور توضيحية للتطبيق
  - وصف المميزات على الموبايل
  - روابط التحميل:
    - App Store (iOS)
    - Google Play (Android)
  - المراجعات والتقييمات
  - الفيديوهات التوضيحية (إن وجدت)

**Users**: الجميع

---

### 9. ⚙️ لوحة التحكم الإدارية | Admin Dashboard
**URL**: `/admin/dashboard`
- **الوصف**: مركز التحكم الإداري
- **المحتوى**:
  - إحصائيات عامة (مستخدمين، مشاريع، جوائز موزعة)
  - الرسوم البيانية والنماذج
  - التنبيهات والأخطاء
  - روابط سريعة للإدارة

**Users**: المسؤولون فقط

---

#### 9.1 إدارة المستخدمين | Admin Users Management
**URL**: `/admin/users`
- جدول المستخدمين
- البحث والتصفية
- تعديل بيانات المستخدم
- تفعيل/تعطيل الحسابات
- إعادة تعيين كلمات المرور
- حذف المستخدمين

---

#### 9.2 إدارة المشاريع | Admin Initiatives Management
**URL**: `/admin/initiatives`
- جدول المشاريع
- مراجعة المشاريع الجديدة
- الموافقة/الرفض
- حذف المشاريع المخالفة
- عرض المشاركين والإحصائيات

---

#### 9.3 إدارة الجوائز | Admin Rewards Management
**URL**: `/admin/rewards`
- إنشاء جوائز جديدة
- تعديل الجوائز الموجودة
- حذف الجوائز
- إدارة المخزون والتوفر
- تاريخ الاستبدالات

---

#### 9.4 إدارة الشراكات | Admin Collaborations Management
**URL**: `/admin/collaborations`
- إضافة شركاء جدد
- تعديل بيانات الشركاء
- حذف الشركاء
- ترتيب العرض

---

### 10. 📄 صفحات أخرى | Other Pages

#### 10.1 صفحة الأخطاء | Error Pages
- 404 Not Found
- 403 Forbidden
- 500 Server Error

#### 10.2 صفحات السياسات | Policy Pages
- شروط الخدمة (Terms of Service)
- سياسة الخصوصية (Privacy Policy)
- اتفاقية الاستخدام

---

## ملخص تدفق المستخدم | User Flow Summary

```
الزائر (Visitor)
    ↓
الرئيسية (Home)
    ├→ تسجيل دخول (Login)
    ├→ تسجيل جديد (Register)
    ├→ عرض الشراكات (Collaborations)
    └→ التطبيق الموبايل (Mobile App)
    
المستخدم المسجل (Logged-in User)
    ↓
لوحة التحكم (Dashboard)
    ├→ الملف الشخصي (Profile)
    ├→ إنشاء مشروع (Create Initiative)
    ├→ عرض المشاريع (Browse Initiatives)
    │   ├→ تفاصيل المشروع (View Details)
    │   └→ الانضمام للمشروع (Join)
    ├→ الجوائز والاستبدال (Rewards)
    └→ الشراكات (Collaborations)

المسؤول (Admin)
    ↓
لوحة التحكم الإدارية (Admin Dashboard)
    ├→ إدارة المستخدمين (Users)
    ├→ إدارة المشاريع (Initiatives)
    ├→ إدارة الجوائز (Rewards)
    └→ إدارة الشراكات (Collaborations)
```

---

## 🏗️ Technical Stack

### Backend
- **Framework**: Laravel v13
- **PHP Version**: 8.4
- **Database**: SQLite/MySQL (configurable)
- **Testing**: Pest v4 & PHPUnit v12
- **Code Quality**: Laravel Pint

### Frontend
- **Framework**: React v19
- **UI Layer**: Inertia.js v3
- **Styling**: Tailwind CSS v4
- **Language Support**: TypeScript with ESLint v9
- **Formatting**: Prettier v3
- **Bundler**: Vite

### DevOps & Tools
- **Server**: Laravel Herd / Laravel Sail
- **Package Manager**: pnpm
- **Authentication**: Laravel Fortify v1
- **Routing**: Laravel Wayfinder v0
- **CLI Tools**: Laravel Pail v1, Laravel Prompts v0

---

## 📂 Project Structure

```
himma-laravel/
├── app/                          # Application core
│   ├── Actions/                 # Business logic actions
│   ├── Concerns/                # Shared functionality traits
│   ├── Enums/                   # Application enums
│   ├── Http/
│   │   ├── Controllers/         # Route handlers
│   │   ├── Middleware/          # HTTP middleware
│   │   └── Requests/            # Form request validation
│   ├── Models/                  # Database models
│   └── Providers/               # Service providers
├── config/                      # Configuration files
├── database/
│   ├── factories/               # Model factories for testing
│   ├── migrations/              # Database schema
│   └── seeders/                 # Database seeders
├── resources/
│   ├── css/                     # Global styles
│   ├── js/
│   │   ├── pages/               # Inertia page components (React)
│   │   └── routes/              # TypeScript route helpers
│   └── lang/
│       ├── ar/                  # Arabic translations
│       └── en/                  # English translations
├── routes/
│   ├── web.php                  # Web routes
│   └── console.php              # Artisan commands
├── storage/                     # Uploaded files, logs
├── tests/                       # Test suites
└── vendor/                      # Composer dependencies
```

---

## 👥 Core Data Models

### User
The central model representing platform members.

**Key Attributes:**
- `username` - Unique user identifier
- `points` - Accumulated reward points
- `role` - User role (admin, user)
- `status` - Account status (active, inactive)
- `birthdate`, `gender` - Demographic info
- `city` - Location information
- `bio` - User biography
- `image` - Profile avatar
- `cover_image` - Profile header
- `phone` - Contact information

**Relationships:**
- Has many Initiatives (created_by)
- Has many Participations
- Has many Rewards (through RewardRedemption)

---

### Initiative
Community projects or events that users can create and participate in.

**Key Attributes:**
- `name` - Initiative title
- `description` - Detailed description
- `city` - Location
- `latitude`, `longitude` - Geographic coordinates
- `starts_at` - Event start datetime
- `min_participants`, `max_participants` - Participation limits
- `creation_points` - Points awarded for creating
- `status` - Initiative status (pending, active, completed, cancelled)
- `created_by` - Creator user ID

**Types:**
- Social initiatives (community service)
- Environmental initiatives (sustainability)
- Cultural initiatives (arts, heritage)
- Health & wellness initiatives

**Relationships:**
- Belongs to User (creator)
- Has many Participations
- Has many Rewards

---

### Participation
Records of users joining initiatives.

**Key Attributes:**
- `user_id` - Participating user
- `initiative_id` - Initiative reference
- `attended_at` - Attendance confirmation timestamp
- `status` - Participation status (registered, attended, cancelled)

**Relationships:**
- Belongs to User
- Belongs to Initiative

---

### Reward
Digital or physical rewards users can redeem with accumulated points.

**Key Attributes:**
- `title` - Reward name
- `description` - Reward details
- `image` - Reward image/icon
- `points_cost` - Points required to redeem

**Relationships:**
- Has many RewardRedemptions

---

### RewardRedemption
Transaction record when users redeem rewards.

**Key Attributes:**
- `user_id` - Redeeming user
- `reward_id` - Redeemed reward
- `status` - Redemption status (pending, completed, cancelled)

**Relationships:**
- Belongs to User
- Belongs to Reward

---

### Collaboration
Partner organizations and sponsors featured on the platform.

**Key Attributes:**
- `name` - Organization name
- `sector` - Industry/sector (Technology, Environment, Health, etc.)
- `description` - Organization description
- `website_url` - Official website
- `logo_url` - Organization logo
- `sort_order` - Display order on UI

---

## 🔑 Core Features

### 1. User Management
- **Registration & Authentication** - Fortify-powered secure authentication
- **Profile Management** - Edit profile, upload avatar/cover photos, manage social links
- **Password Management** - Secure password change functionality
- **User Points System** - Track and display user reputation/activity points

### 2. Initiative Creation & Management
- **Create Initiatives** - Users can propose new community initiatives
- **Browse & Filter** - View all initiatives, filter by location/category
- **Participate** - Join active initiatives
- **Manage** - Edit/delete own initiatives
- **Location Tracking** - GPS coordinates for geographic discovery

### 3. Participation System
- **Register for Initiatives** - Express interest and commit participation
- **Attendance Confirmation** - Confirm actual attendance for points
- **Participation History** - Track user's engagement history
- **Capacity Management** - Min/max participant limits per initiative

### 4. Rewards & Gamification
- **Points System** - Earn points for creating initiatives and participating
- **Reward Catalog** - Browse available rewards
- **Redemption** - Exchange accumulated points for rewards
- **Redemption History** - Track redeemed rewards

### 5. Collaborations & Partnerships
- **Partner Directory** - View partner organizations
- **Sector Filtering** - Browse by industry/sector
- **Featured Partners** - Highlight key collaborations

### 6. Multi-Language Support
- **Arabic (ar)** - Full RTL support
- **English (en)** - Default language
- **User Selection** - Users choose preferred language

### 7. Admin Dashboard
- **User Management** - View, manage user accounts
- **Initiative Oversight** - Moderate and manage initiatives
- **Rewards Administration** - Create and manage reward catalog
- **Statistics & Analytics** - Platform metrics and insights

### 8. Mobile Experience
- **Mobile App Info** - Dedicated landing page
- **Responsive Design** - Full mobile responsiveness with Tailwind CSS

---

## 🛣️ API Routes & Endpoints

### Public Routes
```
GET  /                          # Home page
GET  /collaborations            # Partner organizations
GET  /mobile-app                # Mobile app information
GET  /collaborators             # Collaborators page (alias)
```

### Authenticated Routes
```
GET    /dashboard               # User dashboard
GET    /profile                 # View profile
PUT    /profile                 # Update profile
PUT    /profile/password        # Change password
POST   /profile/avatar          # Upload avatar
POST   /profile/cover           # Upload cover image
PUT    /profile/links           # Update social links

GET    /initiatives             # List user's initiatives
POST   /initiatives             # Create initiative
GET    /initiatives/{id}        # View initiative details
PATCH  /initiatives/{id}        # Update initiative
DELETE /initiatives/{id}        # Delete initiative

POST   /initiatives/{id}/participations           # Join initiative
DELETE /initiatives/{id}/participations           # Leave initiative
POST   /initiatives/{id}/participations/{id}/attend  # Confirm attendance

POST   /rewards/{id}/redeem     # Redeem reward
```

### Admin Routes (`/admin` prefix)
```
GET    /admin/dashboard         # Admin dashboard
GET    /admin/users             # User management
GET    /admin/initiatives       # Initiative management
GET    /admin/rewards           # Reward management
```

---

## 🗄️ Database Schema

### Key Tables

#### users
- id, username, password, points, role, status
- birthdate, city, gender, phone
- bio, image, cover_image
- timestamps, remember_token

#### initiatives
- id, name, description, city
- latitude, longitude, starts_at
- min_participants, max_participants
- created_by (foreign key: users)
- creation_points, status
- timestamps

#### participations
- id, user_id (foreign key: users)
- initiative_id (foreign key: initiatives)
- attended_at, status
- timestamps

#### rewards
- id, title, description, image, points_cost
- timestamps

#### reward_redemptions
- id, user_id (foreign key: users)
- reward_id (foreign key: rewards)
- status, timestamps

#### collaborations
- id, name, sector, description
- website_url, logo_url, sort_order
- timestamps

---

## 👨‍💻 Development Guide

### Prerequisites
- PHP 8.4
- Node.js (with pnpm)
- MySQL/SQLite database
- Laravel Herd or Sail

### Setup & Installation

```bash
# Clone repository
cd himma-laravel

# Install PHP dependencies
composer install

# Setup environment
cp .env.example .env
php artisan key:generate

# Run migrations
php artisan migrate

# Install frontend dependencies
pnpm install

# Build frontend assets
npm run build
# OR for development with hot reload:
npm run dev
```

### Running the Application

```bash
# Using Laravel Herd (macOS)
herd sites

# Using Laravel Sail (Docker)
./vendor/bin/sail up

# Run Artisan commands
php artisan list

# Start development server
npm run dev
```

### Database Operations

```bash
# Create migration
php artisan make:migration create_table_name

# Run migrations
php artisan migrate

# Seed database
php artisan db:seed

# Specific seeder
php artisan db:seed --class=AdminUserSeeder
```

### Testing

```bash
# Run all tests
php artisan test

# Run specific test
php artisan test tests/Feature/SomeTest.php

# Run with compact output
php artisan test --compact

# Create test
php artisan make:test --pest FeatureNameTest
```

### Code Quality

```bash
# Format code with Pint
vendor/bin/pint --dirty --format agent

# Check formatting without changes
vendor/bin/pint --test

# Lint JavaScript/TypeScript
npm run lint

# Format with Prettier
npm run format
```

---

## 📱 Frontend Architecture

### Pages (React Components)
Located in `resources/js/pages/`:
- `Home.tsx` - Landing page
- `Dashboard.tsx` - User dashboard
- `Profile.tsx` - User profile
- `Initiatives/` - Initiative pages
  - `InitiativesIndex.tsx` - List all initiatives
  - `InitiativeDetail.tsx` - Initiative details
  - `CreateInitiative.tsx` - Create new initiative
- `Rewards.tsx` - Rewards catalog
- `Admin/` - Admin pages
  - `AdminDashboard.tsx`
  - `AdminUsers.tsx`
  - `AdminInitiatives.tsx`
  - `AdminRewards.tsx`

### Type-Safe Routes
Generated TypeScript helpers via Wayfinder in `resources/js/routes/`:
- Import route helpers: `import { route } from '@/routes'`
- Use with InteliaAware routing: `route('initiatives.show', {id: 123})`

### Styling
- **Tailwind CSS v4** - Utility-first CSS framework
- **Responsive Design** - Mobile-first approach
- **Dark Mode** - Built-in dark mode support (if configured)

---

## 🔒 Security & Authentication

### Authentication
- **Laravel Fortify** - Passwordless authentication, email verification
- **Session-based** - Default Laravel session management
- **Password Hashing** - bcrypt algorithm
- **CSRF Protection** - Built-in CSRF token validation

### Authorization
- **Role-based Access** - Admin vs. User roles
- **Middleware** - Auth and Admin middleware for route protection
- **Policies** - Authorization policies for model operations (if implemented)

### Best Practices
- Never commit `.env` files
- Use environment variables for sensitive data
- Validate all user input on server and client
- Use HTTPS in production
- Regular security updates to dependencies

---

## 📊 Administration

### Admin Panel Features
- **User Management** - View, edit, manage user accounts
- **Initiative Moderation** - Approve, reject, or remove initiatives
- **Reward Management** - Create, update, manage reward catalog
- **Analytics** - View platform statistics
- **Collaboration Management** - Add/edit partner organizations

### Admin Access
- Navigate to `/admin` routes (protected by admin middleware)
- Default admin user seeded via `AdminUserSeeder`
- Check `config/fortify.php` for authentication customization

---

## 📝 Localization

### Supported Languages
- **English (en)** - Default
- **Arabic (ar)** - RTL layout support

### Translation Files
Located in `resources/lang/{locale}/`:
- Navigate and switch languages in the application UI
- Add new translations by creating new language files
- Use Laravel's `__('key')` or `trans()` helpers

```php
// In PHP (Blade/Controllers)
__('auth.login')

// In React/TypeScript
import { useLang } from '@/hooks'
const t = useLang()
t('auth.login')
```

---

## 🚀 Deployment

### Deployment Platforms
- **Laravel Cloud** - Recommended (https://cloud.laravel.com/)
- **Traditional Hosting** - Any PHP 8.4+ hosting
- **Docker** - Via Laravel Sail or custom containers

### Pre-Deployment
1. Run tests: `php artisan test`
2. Format code: `vendor/bin/pint --dirty`
3. Build assets: `npm run build`
4. Update dependencies: `composer update`, `npm update`

### Production Setup
```bash
# Install with no dev dependencies
composer install --no-dev

# Build frontend
npm run build

# Set production .env
# - APP_ENV=production
# - APP_DEBUG=false
# - Database configuration

# Run migrations
php artisan migrate --force

# Cache optimization
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 🐛 Troubleshooting

### Common Issues

**"Unable to locate file in Vite manifest"**
```bash
npm run build
# OR for development
npm run dev
```

**Database connection error**
- Check `.env` database configuration
- Run `php artisan migrate`
- Verify database exists and is accessible

**Permission denied on storage**
```bash
chmod -R 775 storage bootstrap/cache
```

**Composer dependency conflicts**
```bash
composer update --no-interaction
```

**Node modules issues**
```bash
rm -rf node_modules package-lock.json
pnpm install
```

---

## 📚 Documentation References

- [Laravel Documentation](https://laravel.com/docs)
- [Inertia.js Documentation](https://inertiajs.com)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Laravel Fortify](https://laravel.com/docs/authentication#fortify)

---

## 🤝 Contributing

### Development Workflow
1. Create feature branch: `git checkout -b feature/feature-name`
2. Make changes following code conventions
3. Write/update tests
4. Format code: `vendor/bin/pint --dirty`
5. Run tests: `php artisan test --compact`
6. Create pull request

### Code Standards
- Follow PSR-12 (PHP coding standards)
- Use TypeScript for React components
- Write descriptive commit messages
- Update tests for new features
- Document complex logic with PHPDoc comments

---

## 📄 License

MIT License - See LICENSE file in project root.

---

## 📞 Support & Feedback

For issues, feature requests, or questions:
- Check documentation first
- Review existing issues/PRs
- Create new issue with detailed information
- Include error logs and reproduction steps

---

**Last Updated**: June 2026  
**Version**: 1.0.0  
**Maintainers**: Himma Development Team
