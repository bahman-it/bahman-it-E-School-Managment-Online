<div align="center">
  <img src="logo.webp" alt="City International School (CIS) Logo" width="120" />
  <h1>City International School (CIS) — E-School Management System</h1>
  <h3>قوتابخانه‌ی نێوده‌وڵه‌تی شار • مدرسة المدينة الدولية</h3>
  <p>
    <a href="#english"><strong>English</strong></a> •
    <a href="#kurdish"><strong>کوردی (Sorani)</strong></a> •
    <a href="#arabic"><strong>العربية</strong></a>
  </p>
</div>
---

<a id="english"></a>

## 🇬🇧 English

A complete, trilingual (**Kurdish, English, Arabic**) School Website & Role-Based E-School Management Portal built with **PHP (PDO)**, **MySQL**, and **Bootstrap 5** (100% local offline assets, zero external CDNs).

### ✨ Key Features

#### 🌐 Public Website
- **Trilingual (KU / EN / AR) with RTL/LTR:** Seamless language switching with local **NRT** fonts (`NRT-Reg.ttf`, `NRT-Bd.ttf`).
- **Dynamic Theme Colors:** Primary (`#0B4EA2`) and secondary (`#F5AF19`) colors derived from the CIS logo, customizable live from the Admin Dashboard.
- **Dark & Light Mode:** Persistent theme switching across both the public site and all dashboards.
- **Modern UI & Motion Design:** Gradient-blended hero & card banners, scroll-reveal animations, and full mobile responsiveness.
- **Public Pages:** Home (`index.php`), About (`about.php`), Academic Programs (`programs.php`, `program-detail.php`), News & Blog (`blog.php`, `blog-detail.php`), and Contact (`contact.php`).

#### 🔐 Role-Based Portals (`admin/login.php`)
1. **Admin & Assistant Principal (`admin/`):**
   - Full Website CMS (`settings.php`), Programs & Blogs CRUD with image upload/URL (`programs.php`, `blogs.php`), Contact Messages (`messages.php`).
   - Full Teacher & Student registration forms (`teachers.php`, `students.php`) + one-click **Archive & Promote to Next Academic Year**.
   - **Printable Full Profiles (`profile.php`)** for teachers and students.
   - **Tuition Installments (`tuition.php`)** & **Teacher Salaries (`salaries.php`)**.
   - **Filterable & Printable Financial Reports (`reports.php`):** Overdue/unpaid student tuition and unpaid teacher salaries by month.
   - **Strict Role Security (`staff.php`):** Assistant Principal has full management access **except** creating or deleting Admin accounts.
2. **Teacher Dashboard (`teacher/`):**
   - Add/edit student exam grades (`grades.php`), review & respond to student grade appeals with inline score editing (`appeals.php`), record absences by days/lessons/hours with automatic student alerts (`absences.php`), update academic & conduct evaluations (`evaluations.php`), send targeted announcements (`announcements.php`), publish blogs (`blogs.php`), and view salary records.
3. **Student Dashboard (`student/`):**
   - View announcements & automatic absence alerts, academic standing & conduct evaluation, current exam results + submit grade appeals (`grades.php`), detailed absence log (`absences.php`), tuition installments & remaining balance (`tuition.php`), **Previous Years Archive (`archive.php`)**, and a **Printable Digital Student ID Card (`id_card.php`)**.

### 🚀 Quick Setup
```bash
git clone https://github.com/bahman-it/E-School-Managment.git
cd E-School-Managment
php database/setup.php
php database/migrate_portal.php
php -S localhost:8000
```
- **Website:** `http://localhost:8000`
- **Portal Login:** `http://localhost:8000/admin/login.php`

### 🔑 Default Demo Accounts

| Role                    | Username    | Password  | Dashboard            |
| :---------------------- | :---------- | :-------- | :------------------- |
| **Super Admin**         | `admin`     | `cis2026` | `/admin/index.php`   |
| **Assistant Principal** | `assistant` | `cis2026` | `/admin/index.php`   |
| **Teacher**             | `karwan`    | `123123`  | `/teacher/index.php` |
| **Student**             | `bahman`    | `123123`  | `/student/index.php` |

---

<a id="kurdish"></a>
<div dir="rtl">

## ☀️ کوردی (سۆرانی)

سیسته‌مێكی ته‌واوی وێبسایت و به‌ڕێوه‌بردنی قوتابخانه‌ی ئه‌لیكترۆنی بۆ **قوتابخانه‌ی نێوده‌وڵه‌تی شار (CIS)** به‌ سێ زمان (**کوردی، ئینگلیزی، عه‌ره‌بی**)، دروستكراوه‌ به‌ **PHP (PDO)**، **MySQL** و **Bootstrap 5** (ته‌واوی فایله‌كان ناوخۆیین و بێ لینكی ده‌ره‌كی CDN).

### ✨ تایبه‌تمه‌ندییه‌ سه‌ره‌كییه‌كان

#### 🌐 وێبسایتی گشتی
- **سێ زمان و پشتگیری RTL/LTR:** گۆڕینی خێرای زمان (کوردی، ئینگلیزی، عه‌ره‌بی) له‌گه‌ڵ فۆنتی كوردی **NRT**.
- **گۆڕینی ڕه‌نگی ڕووكار (Custom Theme):** ڕه‌نگه‌ سه‌ره‌كییه‌كان له‌ لۆگۆكه‌ وه‌رگیراون و له‌ داشبۆردی ئه‌دمینه‌وه‌ به‌ ئاره‌زووی خۆت ده‌گۆڕدرێن.
- **مۆدی شه‌و و ڕۆژ (Dark / Light Mode):** پشتگیری ته‌واو له‌ هه‌موو په‌ڕه‌كانی وێبسایت و داشبۆرده‌كاندا.
- **دیزاینی مۆدێرن و مۆبایل ڤیو:** تێكه‌ڵبوونی گرادێنتی وێنه‌كان له‌گه‌ڵ باكگراوند، ئه‌نیمه‌یشنی سكرۆڵ و گونجاو بۆ هه‌موو قه‌باره‌كانی شاشه‌.
- **په‌ڕه‌كان:** سه‌ره‌تا، ده‌رباره‌، پرۆگرامه‌ ئه‌كادیمییه‌كان، هه‌واڵ و بلۆگ، په‌ڕه‌ی په‌یوه‌ندی (خه‌زنكردن له‌ MySQL).

#### 🔐 پۆرتاڵه‌كان به‌پێی پله‌ی به‌كارهێنه‌ر (`admin/login.php`)
1. **داشبۆردی ئه‌دمین و یاریده‌ده‌ری به‌ڕێوه‌به‌ر (`admin/`):**
   - كۆنترۆڵی ته‌واوی وێبسایت و ڕووكار (`settings.php`)، به‌ڕێوه‌بردن و ده‌ستكاری بلۆگ و پرۆگرامه‌كان به‌ وێنه‌وه‌ (`blogs.php`، `programs.php`) و نامه‌كانی په‌یوه‌ندی (`messages.php`).
   - فۆڕمی ته‌واو بۆ تۆماركردنی **مامۆستایان** و **قوتابیان** (`teachers.php`، `students.php`) + ئه‌رشیفكردنی ساڵی خوێندن و گواستنه‌وه‌ بۆ ساڵی نوێ.
   - **په‌ڕه‌ی پڕۆفایلی چاپكراو (`profile.php`)** بۆ هه‌ر مامۆستا و قوتابییه‌ك.
   - به‌ڕێوه‌بردنی **كرێی خوێندن و قیسته‌كان (`tuition.php`)** و **موچه‌ی مامۆستایان (`salaries.php`)**.
   - **ڕاپۆرتی دارایی فلته‌ركراو و چاپكراو (`reports.php`):** نیشاندانی قوتابیانی كاتی قیستیان تێپه‌ڕیوه‌/نه‌دراوه‌ و مامۆستایانی موچه‌یان وه‌رنه‌گرتووه‌.
   - **ده‌سه‌ڵاتی یاریده‌ده‌ری به‌ڕێوه‌به‌ر:** هه‌موو ده‌سه‌ڵاتێكی هه‌یه‌ ته‌نها ناتوانێت هه‌ژماری ئه‌دمین دروست بكات یان بسڕێته‌وه‌ (`staff.php`).
2. **داشبۆردی مامۆستا (`teacher/`):**
   - دانان و ده‌ستكاری نمره‌ی تاقیكردنه‌وه‌كان، پێداچوونه‌وه‌ و وه‌ڵامدانه‌وه‌ی **تانه‌ و ناڕه‌زایی قوتابیان**، تۆماركردنی **غیابات** (به‌ ڕۆژ، وانه‌ و كاتژمێر له‌گه‌ڵ ئاگاداركردنه‌وه‌ی ئۆتۆماتیكی)، هه‌ڵسه‌نگاندنی ئاست و خۆڕه‌وشت، ناردنی ئاگاداركردنه‌وه‌، بڵاوكردنه‌وه‌ی بلۆگ و بینینی موچه‌كانی خۆی.
3. **داشبۆردی قوتابی (`student/`):**
   - بینینی ئاگاداركردنه‌وه‌ی مامۆستا و غیابات، ئاستی خوێندن و خۆڕه‌وشت، بینینی نمره‌كان و **ناردنی تانه‌ له‌ ئه‌نجامی تاقیكردنه‌وه‌**، تۆماری غیابات (ڕۆژ/وانه‌/كاتژمێر)، **قیسته‌كانی كرێی خوێندن و بڕی ماوه‌**، **ئه‌رشیفی ساڵانی پێشووتر** و **كارتی ئایدی دیجیتاڵی چاپكراو**.

### 🚀 شێوازی ڕه‌نكردن له‌سه‌ر كۆمپیوته‌ر
```bash
git clone https://github.com/bahman-it/E-School-Managment.git
cd E-School-Managment
php database/setup.php
php database/migrate_portal.php
php -S localhost:8000
```

</div>

---

<a id="arabic"></a>
<div dir="rtl">

## 🌙 العربية

نظام متكامل لموقع وبوابة إدارة مدرسية إلكترونية لـ **مدرسة المدينة الدولية (CIS)** بثلاث لغات (**الكردية، الإنجليزية، العربية**)، مبني باستخدام **PHP (PDO)** و **MySQL** و **Bootstrap 5** (جميع الملفات محلية بالكامل دون روابط CDN خارجية).

### ✨ المميزات الرئيسية

#### 🌐 الموقع العام
- **ثلاث لغات مع دعم كامل لـ RTL/LTR:** تبديل سلس بين الكردية، الإنجليزية، والعربية مع خطوط **NRT** المحلية.
- **تخصيص الألوان والمظهر:** الألوان الأساسية مستوحاة من الشعار وقابلة للتعديل مباشرة من لوحة التحكم.
- **الوضع الليلي والنهاري (Dark / Light Mode):** مدعوم بالكامل في الموقع وجميع لوحات التحكم.
- **تصميم عصري ومتجاوب للموبايل:** صور مدمجة بتدرج لوني ناعم مع الخلفية، حركات تفاعلية عند التمرير، وتجربة سلسة على جميع الشاشات.
- **الصفحات العامة:** الرئيسية، من نحن، البرامج الأكاديمية، الأخبار والمدونة، وصفحة التواصل المرتبطة بقاعدة البيانات.

#### 🔐 بوابات المستخدمين حسب الصلاحية (`admin/login.php`)
1. **لوحة تحكم المدير ومساعد المدير (`admin/`):**
   - تحكم كامل في إعدادات الموقع والمظهر، إدارة وتعديل البرامج والمقالات مع رفع الصور أو إضافة رابط، وإدارة رسائل الزوار.
   - نماذج تسجيل كاملة للمعلمين والطلاب مع خاصية **أرشفة العام الدراسي والترقية للعام الجديد**.
   - **صفحة ملف شخصي قابل للطباعة (`profile.php`)** لكل معلم وطالب.
   - إدارة **الأقساط الدراسية (`tuition.php`)** و **رواتب المعلمين (`salaries.php`)**.
   - **تقارير مالية قابلة للتصفية والطباعة (`reports.php`):** الطلاب المتأخرون عن دفع الأقساط والمعلمون الذين لم يستلموا رواتبهم حسب الشهر.
   - **صلاحيات مساعد المدير:** يمتلك كافة صلاحيات الإدارة باستثناء إنشاء أو حذف حسابات المدراء (`staff.php`).
2. **لوحة تحكم المعلم (`teacher/`):**
   - إضافة وتعديل الدرجات، مراجعة والرد على **اعتراضات الطلاب** مع إمكانية تعديل الدرجة مباشرة، تسجيل **الغيابات** (بالأيام، الحصص، والساعات مع إشعار تلقائي للطالب)، تقييم المستوى والسلوك، إرسال الإعلانات، نشر المقالات، والاطلاع على سجل الرواتب.
3. **لوحة تحكم الطالب (`student/`):**
   - استلام إعلانات المعلمين وتنبيهات الغياب، متابعة المستوى الدراسي والسلوك، عرض الدرجات و**تقديم اعتراض على نتائج الامتحانات**، سجل الغيابات التفصيلي، متابعة الأقساط المدفوعة والمتبقية، **أرشيف السنوات الدراسية السابقة**، و**بطاقة هوية طالب رقمية قابلة للطباعة**.

### 🚀 التشغيل المحلي
```bash
git clone https://github.com/bahman-it/E-School-Managment.git
cd E-School-Managment
php database/setup.php
php database/migrate_portal.php
php -S localhost:8000
```

</div>

---

<div align="center">
  <p>
    Developed by <strong><a href="https://github.com/bahman-it">Bahman IT</a></strong><br/>
    ده‌توانن لێره‌ بیبینن <strong><a href="http://cis.is-best.net/">cis.com</a></strong><br/>
    © 2026 City International School (CIS). All rights reserved.
  </p>
</div>
