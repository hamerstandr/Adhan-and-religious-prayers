# اذان و اوقات شرعی | Adhan and Prayer Times

برنامهٔ دسکتاپ ویندوز برای نمایش اذان و اوقات شرعی بر اساس شهر. مخزن شامل نسخهٔ قدیمی و بازطراحی WPF است.

## نسخه‌ها

| نسخه | نقطهٔ شروع |
| --- | --- |
| نسخهٔ قدیمی | [راهکار Visual Studio](اذان%20و%20اوقات%20شرعی.sln) و [سورس](اذان%20و%20اوقات%20شرعی/) |
| بازطراحی WPF با ‎.NET 10 | [فایل پروژه](AdhanPrayerTimes.App/AdhanPrayerTimes.csproj) و [مستندات](AdhanPrayerTimes.App/README.md) |

## بازطراحی WPF

- انتخاب از شهرهای تعریف‌شده در [فهرست شهرها](AdhanPrayerTimes.App/Services/CityService.cs).
- محاسبه و نمایش اذان صبح، طلوع، ظهر، غروب، اذان مغرب و نیمه‌شب شرعی. برای استفادهٔ دقیق، نتیجه را با تقویم معتبر شهر مقایسه کنید.
- رابط فارسی، نمایش تاریخ‌های شمسی، میلادی و قمری و جایگاه نمایش مناسبت‌ها.
- کد اعلان اذان در پنجرهٔ اصلی وجود دارد، اما بارگذاری صدای نمونه در نسخهٔ جدید فعال نیست.

### ساخت و اجرا روی ویندوز

پیش‌نیاز نسخهٔ بازطراحی‌شده، **Windows و .NET 10 SDK** است. از ریشهٔ مخزن اجرا کنید:

```powershell
dotnet restore .\AdhanPrayerTimes.App\AdhanPrayerTimes.csproj
dotnet build .\AdhanPrayerTimes.App\AdhanPrayerTimes.csproj
dotnet run --project .\AdhanPrayerTimes.App\AdhanPrayerTimes.csproj
```

این دستورها مسیر پروژه را نشان می‌دهند؛ شاخهٔ فعلی به‌تنهایی برای ساخت نسخهٔ جدید کامل نیست. فایل آیکن `Logo.ico` در پوشهٔ پروژهٔ جدید و پیاده‌سازی سرویس `PersianCalendarEventsService` مورد ارجاع آن در سورس جدید ثبت نشده‌اند. نسخهٔ قدیمی را از راهکار جداگانهٔ خودش در Visual Studio بررسی کنید.

## مستندات

- [طرح و ساختار نسخهٔ جدید](AdhanPrayerTimes.App/TECHNICAL_DOCS.md)
- [تغییرات بازطراحی](IMPROVEMENTS.md)
