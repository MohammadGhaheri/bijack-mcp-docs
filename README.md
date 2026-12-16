# Bijack Loadboard MCP | مستندات MCP بیجک

این مخزن فقط راهنمای اتصال، مشخصات عمومی و تاریخچهٔ تغییرات را منتشر می‌کند. کد سرور در این مخزن نیست و چیزی برای نصب از این مخزن وجود ندارد.

## اتصال

در دستیاری که **Remote MCP با Streamable HTTP** را پشتیبانی می‌کند، یک سرور با نام `Bijack Loadboard` و نشانی زیر اضافه کنید:

```text
https://mcp.bijack.ir/mcp
```

حساب بیجک یا کلید API برای اتصال لازم نیست. اگر دستیار گزینهٔ احراز هویت دارد، برای این سرور `None` را انتخاب کنید. نحوهٔ افزودن سرور به امکانات و تنظیمات همان دستیار بستگی دارد.

## هفت ابزار نسخهٔ زندهٔ ۰٫۵٫۰

- `search_cargos`: جست‌وجوی بارهای فعال — Search active public freight listings by route, vehicle, goods, or time.
- `search_loadboard_halls`: جست‌وجوی سالن‌های اعلام بار — Find public loadboard halls by location or vehicle.
- `get_liveboard`: تابلوی زنده بار — Browse recent public freight listings.
- `search_available_drivers`: جست‌وجوی رانندگان آمادهٔ حمل — Find public driver availability by route or vehicle; no private contact details.
- `check_blacklist`: استعلام لیست سیاه — Check a complete phone number or search a verified public business name. A no-match result is not proof of trustworthiness.
- `search_nearby_cargos`: جست‌وجوی بارهای اطراف — Search by city/province or coordinates and a radius measured in a straight line.
- `estimate_freight`: استعلام کرایهٔ هوشمند — Get one estimated base fare in toman for the origin, destination, and vehicle; no weight input. Follow the calculator link for actual tonnage and a fare range.

نمونه: «کرایهٔ پایهٔ نیسان باری از نجف‌آباد اصفهان به تهران چقدر است؟» یا «بارهای کفی را تا شعاع ۵۰ کیلومتری کرج پیدا کن».

کرایه تخمینی است، نه نرخ رسمی یا قطعی. برای تناژ واقعی، جزئیات و بازهٔ کرایه، لینک نتیجه را باز کنید. استعلام لیست سیاه تضمین اعتبار نیست و ثبت بار، رزرو یا شکایت از طریق این MCP انجام نمی‌شود.

## نسخه‌ها و پشتیبانی

- [تاریخچهٔ تغییرات](CHANGELOG.md)
- [مشخصات ثبت عمومی](server.json) و [ورودی رجیستری رسمی](https://registry.modelcontextprotocol.io/v0.1/servers/ir.bijack%2Floadboard/versions/latest)
- [راهنمای رسمی بیجک](https://bijack.ir/mcp/) و [پشتیبانی بیجک](https://bijack.ir/contact-us/)

## English

This is the documentation and changelog for the hosted, read-only Bijack Loadboard MCP. No server source code or installation package is published here. Connect a compatible Streamable HTTP MCP client to the endpoint above; no account or API key is required. The seven tools above provide public freight discovery, driver availability, blacklist checks, and base-fare estimates. The server cannot post or book loads.
