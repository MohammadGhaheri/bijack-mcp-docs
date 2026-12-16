# تاریخچه تغییرات | Changelog

## 0.5.0 · 2026-12-15

- استعلام کرایهٔ پایه با مبدأ، مقصد و نوع بارگیر؛ یک مبلغ تخمینی به تومان و لینک محاسبه با تناژ واقعی، جزئیات و بازهٔ کرایه.
- Added `estimate_freight`: one indicative base fare in toman and a calculator link. No actual-weight input. Seven public tools in total.

## 0.4.0 · 2026-12-15

- جست‌وجوی بارهای اطراف با شهر/استان یا مختصات و شعاع؛ استعلام متنی نام کسب‌وکارهای عمومیِ تأییدشده در لیست سیاه.
- Added `search_nearby_cargos` and a business-name query option to `check_blacklist`.

## 0.3.0 · 2026-12-14

- استعلام لیست سیاه با شمارهٔ کامل.
- Added `check_blacklist` for full phone-number lookups.

## 0.1.0 · 2026-07-29

- ثبت نسخهٔ سرور عمومی بیجک با شناسهٔ `ir.bijack/loadboard` در رجیستری رسمی MCP.
- اتصال میزبانی‌شده از طریق Streamable HTTP؛ دسترسی فقط‌خواندنی برای جست‌وجوی بارهای فعال عمومی و سالن‌ها.

تاریخ بالا تاریخ ثبت این نسخه در رجیستری است، نه تاریخ ایجاد این مخزن مستندات.

- Registered the hosted, read-only server for searching active public freight loads and loadboard halls in the official MCP Registry.
