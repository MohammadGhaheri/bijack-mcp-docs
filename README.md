# Bijack Loadboard MCP | مستندات MCP بیجک

این مخزن فقط راهنمای اتصال، مشخصات عمومی و تاریخچهٔ تغییرات را منتشر می‌کند. کد سرور در این مخزن نیست و چیزی برای نصب از این مخزن وجود ندارد.

## اتصال

در دستیاری که **Remote MCP با Streamable HTTP** را پشتیبانی می‌کند، یک سرور با نام `Bijack Loadboard` و نشانی زیر اضافه کنید:

```text
https://mcp.bijack.ir/mcp
```

حساب بیجک یا کلید API برای اتصال لازم نیست. اگر دستیار گزینهٔ احراز هویت دارد، برای این سرور `None` را انتخاب کنید. نحوهٔ افزودن سرور به امکانات و تنظیمات همان دستیار بستگی دارد.

## چه کاری می‌کند؟

- `search_cargos`: جست‌وجوی بارهای فعال و عمومی با فیلتر مبدأ، مقصد، نوع بارگیر، کالا یا زمان اعلام.
- `search_loadboard_halls`: پیدا کردن سالن‌های عمومی اعلام بار بر اساس شهر، استان یا بارگیر.

نمونه: «بارهای وانت از تهران به قزوین را پیدا کن» یا «سالن‌های اعلام بار کفی در خوزستان را نشان بده».

سرویس فقط‌خواندنی است. شماره تماس و اطلاعات خصوصی در پاسخ MCP نیست. نمی‌توان از این اتصال بار ثبت، ویرایش یا رزرو کرد. برای جزئیات، لینک نتیجه را در بیجک باز کنید و تازگی آگهی را بررسی کنید.

## نسخه‌ها و پشتیبانی

- [تاریخچهٔ تغییرات](CHANGELOG.md)
- [مشخصات ثبت عمومی](server.json) و [ورودی رجیستری رسمی](https://registry.modelcontextprotocol.io/v0.1/servers/ir.bijack%2Floadboard/versions/latest)
- [راهنمای رسمی بیجک](https://bijack.ir/mcp/) و [پشتیبانی بیجک](https://bijack.ir/contact-us/)

## English

This is the documentation and changelog for the hosted, read-only Bijack Loadboard MCP. No server source code or installation package is published here. Connect a compatible Streamable HTTP MCP client to the endpoint above; no account or API key is required. Search active public freight listings and loadboard halls in Iran. The server does not expose phone numbers or private data, and cannot post or book loads.
