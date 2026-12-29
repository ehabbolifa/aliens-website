# Aliens Entertainment: aliens.ly

صفحة هبوط (Landing Page) ثابتة، عربية RTL، متجاوبة مع الموبايل.

## التقنيات

| التقنية | الاستعمال |
|---|---|
| HTML5 | محتوى الصفحة |
| CSS3 | التصميم كله داخل `<style>` في `index.html` (متغيرات CSS، Grid، Flexbox) |
| JavaScript (Vanilla) | سكربت صغير آخر الملف: سنة الفوتر وحركة ظهور الأقسام |
| Google Fonts | Cairo للعربي، Anton للإنجليزي (تتحمّل من الإنترنت) |

لا يوجد framework ولا build ولا npm ولا قاعدة بيانات ولا backend.

## الملفات

```
index.html            الصفحة كاملة (HTML + CSS + JS)
assets/logo.png       اللوقو الكامل، خلفية شفافة (498x738)
assets/mark.png       الصحن الطائر، مستعمل في الهيدر
assets/favicon.png    أيقونة التاب (64x64)
CNAME                 الدومين، خاص بـ GitHub Pages فقط
.gitignore
```

## التشغيل محلياً

افتح `index.html` في المتصفح مباشرة، أو:

```bash
python3 -m http.server 8000
```

ثم افتح http://localhost:8000

## النشر

**الوضع الحالي:** GitHub Pages من الريبو `monther2014/aliens-entertainment`، فرع `main`، المجلد `/`.
أي push على `main` ينشر الموقع تلقائياً. لا تحذف ملف `CNAME`، وإلا ينفصل الدومين.

**DNS (Libyan Spider):**

| Name | Type | Value |
|---|---|---|
| aliens.ly | A | 185.199.108.153 |
| aliens.ly | A | 185.199.109.153 |
| aliens.ly | A | 185.199.110.153 |
| aliens.ly | A | 185.199.111.153 |
| www | CNAME | monther2014.github.io |

**النقل لاستضافة أخرى (cPanel أو غيره):** ارفع `index.html` ومجلد `assets` إلى `public_html`، غيّر سجلات DNS للاستضافة الجديدة، وفعّل SSL عليها. ملف `CNAME` غير مطلوب هناك.

## الألوان

معرّفة كمتغيرات في `:root` أول الـ CSS:

| المتغير | القيمة |
|---|---|
| `--purple` | `#5A0E92` |
| `--purple-deep` | `#2A0748` |
| `--purple-ink` | `#16052A` |
| `--green` | `#4BA37E` |
| `--yellow` | `#F6EC3F` |
| `--paper` | `#F4F3F6` |

## أجزاء مخفية تنتظر محتوى

- **قسم الأعمال** `<section id="work" hidden>`: بدّل المربعات بصور حقيقية، احذف `hidden`، وفك التعليق عن رابط "أعمالنا" في القائمة.
- **السوشال ميديا** `<div class="socials" hidden>`: ضع الروابط بدل `#` ثم احذف `hidden`.

## معلومات تحتاج تأكيد من صاحب الشركة

- الواتساب `218913763488` (موجود في مكانين) مختلف عن رقم الهاتف `218931069090`.
- الإيميل `alienaproductionmedia@gmail.com`: هل هو `aliena` أم `aliens`؟
- نصوص الخدمات مسودة ولم تُراجع بعد.
