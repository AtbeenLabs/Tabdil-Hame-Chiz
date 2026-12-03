# تبدیل همه چیز به همه چیز — Public Download Page

**Copyright © 2026 Atbeen Omidi / AtbeenLabs. All rights reserved.**

این مخزن فقط صفحهٔ دانلود عمومی و گردش‌کار انتشار را نگه می‌دارد. سورس اصلی در مخزن خصوصی زیر قرار دارد:

- `AtbeenLabs/Tabdil-Hame-Chiz-Source` (Private)

## انتشار GitHub Pages

Workflow زیر فایل‌های برنامه را از مخزن خصوصی دریافت می‌کند و سایت را در GitHub Pages منتشر می‌کند:
`.github/workflows/pages.yml`

برای checkout مخزن خصوصی، در این مخزن یک Actions secret با نام `PRIVATE_SOURCE_TOKEN` بساز:
- نوع توکن: Fine-grained Personal Access Token
- Repository access: فقط `AtbeenLabs/Tabdil-Hame-Chiz-Source`
- Permission: Contents = Read-only

پس از افزودن secret، از Actions → Deploy download site and private app → Run workflow را اجرا کن. همچنین هر push به شاخهٔ `main` به‌صورت خودکار انتشار را اجرا می‌کند.

صفحهٔ عمومی پس از فعال‌شدن Pages:
`https://atbeenlabs.github.io/Tabdil-Hame-Chiz/`

## حقوق و محدودیت فنی

سورس و تاریخچهٔ Git در مخزن خصوصی نگهداری می‌شوند و هیچ مجوز عمومی برای کپی یا بازنشر داده نشده است. با این حال، نسخهٔ وب هنگام اجرا به مرورگر ارسال می‌شود و کد سمت کاربر برای بازدیدکنندگان فنی قابل بررسی است. خصوصی‌بودن مخزن به‌تنهایی کد اجرایی مرورگر را مخفی نمی‌کند.

به‌روزرسانی‌های برنامه از مخزن خصوصی دریافت و با GitHub Pages منتشر می‌شوند.

نسخهٔ فعلی برای Windows، Linux، Android و iOS به‌صورت PWA ارائه می‌شود؛ خروجی بومی EXE/DEB/AppImage/APK/IPA در این مخزن ادعا یا ارائه نشده است.


آخرین به‌روزرسانی رابط کاربری: فونت خواناتر و رفع اسکرول افقی ناخواسته در موبایل.

آخرین به‌روزرسانی رابط کاربری: نمایش واضح مبدأ و مقصد تبدیل و راهنمای کارتونی متحرک با توضیح صوتی.

راهنمای برنامه به کادر کوچک همراه با تیره‌شدن اطراف بخش موردنظر و بسته‌شدن خودکار پس از حدود ۵٫۶ ثانیه تغییر کرد.
