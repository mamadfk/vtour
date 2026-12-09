<div align="center">

# 🌐 ابزار ساخت و نمایش تور مجازی ۳۶۰ درجه (Pannellum Virtual Tour)

**ساخت بصری تور مجازی با تصاویر پانوراما (`Equirectangular`)، افزودن نقاط اتصال تعاملی (Hotspot) و خروجی گرفتن به‌صورت فایل `HTML` مستقل**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Pannellum](https://img.shields.io/badge/Pannellum-2.5.6-4A90E2?style=for-the-badge)

[✨ ویژگی‌ها](#-ویژگیهای-پروژه) · [📂 ساختار فایل‌ها](#-ساختار-پروژه) · [🧭 راهنمای استفاده](#-راهنمای-استفاده-از-تورساز-builderhtml) · [⚙️ نحوه اجرا](#️-نحوه-اجرای-محلی)

</div>

---

## 📌 درباره پروژه

این پروژه یک راهکار سریع و بدون نیاز به بک‌اند برای ساخت **تورهای مجازی ۳۶۰ درجه** (مناسب برای املاک، فضاهای معماری، گالری‌ها و مکان‌های گردشگری) با استفاده از **HTML / JavaScript** و کتابخانه **[Pannellum](https://pannellum.org/)** است.

نسخه سازنده (`builder.html`) به‌جای تبدیل تصاویر حجیم به Base64، از **مسیر نسبی پوشه `assets/`** استفاده می‌کند تا خروجی نهایی سبک، سریع و بهینه باشد.

---

## ✨ ویژگی‌های پروژه

### 🛠️ بخش سازنده بصری (`builder.html`)
- 🖼️ **افزودن صحنه‌های ۳۶۰ درجه:** تعریف نام صحنه و اتصال به تصویر پانوراما (`JPG` / `PNG` با فرمت `equirectangular`)
- 📋 **مدیریت لیست صحنه‌ها:** جابه‌جایی سریع بین صحنه‌ها در پیش‌نمایش زنده
- 📍 **ثبت آسان نقاط اتصال (Hotspot):** با کلیک چپ روی هر نقطه از تصویر ۳۶۰ درجه، مختصات دقیق (`pitch` و `yaw`) به‌صورت خودکار محاسبه شده و پنجره انتخاب صحنه مقصد و متن راهنما باز می‌شود
- 📤 **خروجی یک‌کلیکی HTML:** تولید و دانلود خودکار فایل `tour.html` حاوی تمام تنظیمات و اتصالات تور

### 🗺️ بخش نمایشگر دستی و خروجی (`index.html` و `tour.html`)
- **`index.html`:** یک نمونه کامل و مستندسازی‌شده از پیکربندی چندصحنه‌ای Pannellum شامل ۴ فضا (*حیاط، ورودی ساختمان، اتاق نگهبانی، پذیرایی*) به همراه امکاناتی مثل **قطب‌نما (`compass`)**، **محو شدن نرم بین صحنه‌ها (`sceneFadeDuration`)** و **حالت دیباگ مختصات (`hotSpotDebug`)**
- **`tour.html`:** نمونه‌ای از فایل خروجی تولیدشده توسط `builder.html`

---

## 📂 ساختار پروژه

```text
.
├── builder.html    # ابزار بصری ساخت تور مجازی و خروجی گرفتن HTML
├── index.html      # نمونه کد کامل پیاده‌سازی دستی تور چندصحنه‌ای (با تصاویر 1.jpg، 2.jpg، 3.jpg)
├── tour.html       # نمونه فایل خروجی تولیدشده از builder.html (متصل به assets/3.jpg)
└── assets/         # (ایجاد کنید) پوشه نگهداری تصاویر پانورامای ۳۶۰ درجه برای builder.html و tour.html