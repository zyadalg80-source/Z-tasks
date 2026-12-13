# Z BUSINESS

Mobile-first business management MVP for small businesses.

## Included in this first build
- Dashboard, sales, inventory, customers, expenses, reports, subscription-plan preview and settings.
- Language selector for Arabic, Egyptian Arabic, English, Spanish, French, German, Hindi, Chinese, Japanese, Portuguese and Russian. Arabic/Egyptian/English have the first UI translation pass; remaining languages currently fall back to English and need full localization QA.
- Local device storage for prototype data.
- CSV export for sales.
- Android APK build through GitHub Actions on the `z-business` branch.

## Important limitations
This is an MVP prototype. Data is stored locally on the device only. Authentication, cloud sync, multi-company isolation, live AI API, live payment processing, recurring billing, tax compliance and production-grade accounting are not connected yet. Subscription prices are placeholders and the payment buttons do not charge money.

## Build Android APK
Push to branch `z-business` or manually run the workflow **Build Z BUSINESS Android APK**. Download the `Z-BUSINESS-APK` artifact from the successful GitHub Actions run.
