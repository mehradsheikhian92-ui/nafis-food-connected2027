نفیس فود - نسخه اصلاح‌شده

فایل‌ها: index.html, shop.html, admin.html, worker.js

آدرس API در shop.html و admin.html به Worker فعلی تغییر داده شده است:
https://purple-meadow-a35fnafisfoodworker.mehradsheikhian92.workers.dev/api

اصلاح اصلی: ستون الزامی products.price در ساخت جدول، مهاجرت، ثبت محصول، ویرایش محصول و درج محصولات اولیه هماهنگ شده است. قیمت و price_per_kg با هم ذخیره می‌شوند.

انتشار:
1) محتوای worker.js را در Worker فعلی جایگزین و Save and Deploy کنید.
2) فایل‌های index.html, shop.html و admin.html را در ریشه مخزن GitHub مربوط به Pages جایگزین کنید و Commit کنید.
3) پس از Production Deployment موفق، سایت را با Ctrl+F5 تازه‌سازی کنید.

مهم: دیتابیس D1 را حذف نکنید. Binding باید DB باشد. قبل از انتشار عمومی، رمز پیش‌فرض مدیر را تغییر دهید و SESSION_SECRET را در تنظیمات Worker به‌صورت Secret قوی تنظیم کنید.
