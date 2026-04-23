# 📋 دليل التخصيص والتطوير

## 🎯 كيفية تخصيص البروتفوليو ببيانات حقيقية

### 1️⃣ تعديل المعلومات الأساسية

#### في ملف `index.html`

**البريد الإلكتروني:**
```html
<!-- ابحث عن هذا السطر -->
<a href="mailto:email@example.com">email@example.com</a>

<!-- غيّره إلى -->
<a href="mailto:your.email@gmail.com">your.email@gmail.com</a>
```

**الهاتف:**
```html
<!-- ابحث عن -->
<p><a href="tel:+201000000000">+20 100 0000 000</a></p>

<!-- غيّره إلى -->
<p><a href="tel:+20XXXXXXXXX">+20 XXX XXX XXXX</a></p>
```

**الحساب الشخصي:**
```html
<!-- تحديث الصفحة في قسم التواصل -->
<h1>Your Name Here</h1>
```

---

### 2️⃣ تحديث الشهادات

في قسم **Certificates Section**:

```html
<!-- هناك 6 شهادات محددة مسبقاً، قم بتحديثها: -->

<div class="certificate-card">
    <div class="cert-header">
        <i class="fas fa-award"></i>
        <span class="cert-badge">PFA</span>
    </div>
    <h3>شهادة مستشار مالي محترف</h3>
    <p class="cert-issuer">Professional Financial Advisor</p>
    <p class="cert-description">شهادة احترافية في المشاورة المالية والتخطيط المالي</p>
    <p class="cert-year">2024</p>
</div>
```

**المعايير أو الشهادات المتوقعة:**
- شهادة البكالوريوس من كلية التجارة
- شهادة Excel المتقدم
- شهادة Microsoft Office
- شهادة PFA أو شهادة مالية
- شهادات إضافية حسب الحاجة

---

### 3️⃣ إضافة والمشاريع

في قسم **Projects Section**:

```html
<div class="project-card">
    <div class="project-image">
        <i class="fas fa-chart-bar"></i>
    </div>
    <div class="project-content">
        <h3>اسم المشروع</h3>
        <p>وصف المشروع بتفاصيل قصيرة</p>
        <div class="project-tags">
            <span class="tag">Tag1</span>
            <span class="tag">Tag2</span>
            <span class="tag">Tag3</span>
        </div>
    </div>
</div>
```

**أمثلة على المشاريع المتعلقة بكلية التجارة:**

1. **تحليل البيانات المالية**
   - تحليل النسب المالية
   - توقع الاتجاهات
   - تقييم الأداء

2. **إدارة المشاريع**
   - جدولة زمنية
   - تتبع الميزانية
   - إدارة الموارد

3. **التقارير المالية**
   - الميزانية الختامية
   - قائمة الدخل
   - قائمة التدفقات النقدية

4. **إدارة قواعد البيانات**
   - إدارة العملاء (CRM)
   - إدارة المخزون
   - نظام الفواتير

---

### 4️⃣ تعديل المهارات

في قسم **Skills Section**:

```html
<div class="skill-item">
    <div class="skill-header">
        <span>اسم المهارة</span>
        <span class="level">متقدم</span>
    </div>
    <div class="skill-bar">
        <div class="progress" style="width: 90%"></div>
    </div>
</div>
```

**مستويات المهارات:**
- `متقدم` (85-100%)
- `متوسط` (65-84%)
- `أساسي` (40-64%)

**المهارات المتعلقة بكلية التجارة:**
- تحليل البيانات
- إدارة الحسابات
- التقارير المالية
- التخطيط الاستراتيجي
- إدارة المشاريع
- التسويق الرقمي
- الإحصاء والاقتصاد

---

### 5️⃣ تخصيص الألوان

في ملف `styles.css`، عدّل متغيرات الألوان:

```css
:root {
    /* اللون الأساسي - استخدم لون يناسبك */
    --primary-color: #2563eb;      /* أزرق حالياً */
    
    /* اللون الثانوي - للتأثيرات وHover */
    --secondary-color: #1e40af;    /* أزرق داكن */
    
    /* ألوان إضافية */
    --success-color: #10b981;      /* أخضر */
    --danger-color: #ef4444;       /* أحمر */
    --warning-color: #f59e0b;      /* برتقالي */
    --light-bg: #f3f4f6;           /* خلفية فاتحة */
}
```

**اقتراحات لألوان احترافية:**
- 🔵 أزرق: #2563eb (تجاري، احترافي)
- 🟣 بنفسجي: #7c3aed (عصري، مميز)
- 🟢 أخضر: #059669 (الثقة، الاستقرار)
- 🟠 برتقالي: #d97706 (الطاقة، الابتكار)

---

### 6️⃣ إضافة صورة شخصية

1. **حضّر صورة:**
   - حجم: 400x400 بكسل على الأقل
   - الصيغة: JPG أو PNG
   - الحجم: أقل من 500KB

2. **ضع الصورة:**
   - ضعها في نفس مجلد المشروع
   - اسمها: `profile.jpg`

3. **عدّل CSS:**
   ```css
   .profile-placeholder {
       background-image: url('profile.jpg');
       background-size: cover;
       background-position: center;
       color: transparent;  /* إخفاء الأيقونة */
   }
   ```

---

### 7️⃣ تحديث روابط التواصل الاجتماعي

في قسم Contact:

```html
<div class="social-links">
    <a href="https://linkedin.com/in/yourprofile" class="social-icon" title="LinkedIn">
        <i class="fab fa-linkedin"></i>
    </a>
    <a href="https://facebook.com/yourprofile" class="social-icon" title="Facebook">
        <i class="fab fa-facebook"></i>
    </a>
    <a href="https://twitter.com/yourprofile" class="social-icon" title="Twitter">
        <i class="fab fa-twitter"></i>
    </a>
    <a href="mailto:your.email@gmail.com" class="social-icon" title="Email">
        <i class="fas fa-envelope"></i>
    </a>
</div>
```

---

## 🔗 روابط مفيدة

### أيقونات إضافية
- [Font Awesome Icons](https://fontawesome.com/icons)
- ابحث عن أيقونات ذات صلة بمجالك

**أيقونات موصى بها:**
- `fas fa-chart-line` - الرسوم البيانية
- `fas fa-file-excel` - Excel
- `fas fa-database` - قاعدة بيانات
- `fas fa-calculator` - حسابات
- `fas fa-users` - فريق/عملاء
- `fas fa-briefcase` - عمل

### أدوات مفيدة
- **Figma**: لتصميم وتعديل الأيقونات
- **TinyPNG**: لضغط الصور
- **Coolors**: لاختيار الألوان المتناسقة
- **Google Fonts**: للخطوط العربية والإنجليزية

---

## 🚀 نشر الموقع

### خيارات النشر المجانية:

#### 1. **GitHub Pages** (موصى به)
```bash
1. أنشئ حساب GitHub
2. أنشئ repository باسم "portfolio"
3. ارفع الملفات
4. في Settings → Pages، اختر main branch
5. الموقع سيكون: https://yourusername.github.io/portfolio
```

#### 2. **Netlify** (سهل وسريع)
```bash
1. اذهب إلى netlify.com
2. اختر "Drop files here"
3. ارفع مجلد المشروع
4. احصل على رابط مباشر
```

#### 3. **Vercel**
```bash
1. اذهب إلى vercel.com
2. اربط GitHub أو ارفع الملفات
3. انشر تلقائياً
```

#### 4. **000webhost** (استضافة مجانية)
```bash
1. سجل حساب مجاني
2. ارفع الملفات عبر FTP
3. احصل على نطاق مجاني
```

---

## 📱 اختبار الموقع

### على جهاز الحاسوب:
```bash
# استخدم Live Server في VS Code
1. ثبت اضافة Live Server
2. انقر بزر اليمين على index.html
3. اختر "Open with Live Server"
```

### على الهاتف الذكي:
```bash
1. استخدم نفس شبكة WiFi
2. اطلب IP العنوان (IPv4)
3. اكتبها في المتصفح مع الرقم 8000
4. مثال: 192.168.1.100:8000
```

### اختبار الاستجابة:
```bash
1. افتح أدوات المطور (F12)
2. اضغط Ctrl + Shift + M
3. اختبر على أحجام مختلفة
```

---

## ⚠️ تصحيح الأخطاء الشائعة

| المشكلة | الحل |
|--------|------|
| الموقع لا يظهر صحيح | امسح الكاش (Ctrl+Shift+Delete) |
| الأيقونات لا تظهر | تحقق من الانترنت، أو ثبت Font Awesome |
| النص عربي مقلوب | تأكد من `dir="rtl"` في HTML |
| الرسوم حركية بطيئة | قلل عدد العناصر أو استخدم GPU |
| الروابط لا تعمل | تحقق من hash (#) في href |

---

## 💡 نصائح احترافية

1. **استخدم كلمات قوية:**
   - بدلاً من "عملت على": "قدت وطورت"
   - بدلاً من "ساعدت": "أنقذت وحسنت"

2. **اجعل الأرقام واضحة:**
   - بدلاً من "تحسين الأداء": "تحسين الأداء بنسبة 45%"

3. **اركز على النتائج:**
   - ما الذي أنجزته؟
   - كم قيمة أضفت؟
   - من استفاد من عملك؟

4. **حدّث بانتظام:**
   - أضف مشاريعك الجديدة
   - حدّث مهاراتك
   - أضف شهادات جديدة

---

## 📚 موارد تعليمية

- **Learn Excel**: Microsoft Excel Academy
- **Finance**: Coursera Finance Courses
- **Data Analysis**: Google Analytics Academy
- **Web Design**: Udemy/Coursera

---

## ✅ قائمة التحقق النهائية

- [ ] تحديث البريد الإلكتروني والهاتف
- [ ] إضافة صورة شخصية احترافية
- [ ] تحديث البيانات الشخصية
- [ ] إضافة شهادات حقيقية
- [ ] إضافة مشاريع فعلية
- [ ] تحديث وسائل التواصل الاجتماعي
- [ ] اختبار على المتصفحات المختلفة
- [ ] اختبار على الهاتف الذكي
- [ ] اختبار القوائم والتنقل
- [ ] النشر على الإنترنت

---

**استمتع في بناء بروتفوليوك! 🎉**

للمساعدة أو الأسئلة، راجع `README.md`