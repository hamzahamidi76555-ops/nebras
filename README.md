# نشر نبراس على GitHub وتحويله إلى APK

## 1) رفع الملفات على GitHub
1. أنشئ مستودعاً (Repository) جديداً عاماً (Public) على GitHub.
2. اضغط على **Add file → Upload files**.
3. ارفع الملفات الثلاثة الموجودة في هذا المجلد:
   - `index.html`
   - `manifest.json`
   - `sw.js`
4. اضغط **Commit changes**.

## 2) تفعيل GitHub Pages
1. ادخل إلى **Settings → Pages** داخل المستودع.
2. تحت **Build and deployment** اختر:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` ثم `/ (root)`
3. اضغط **Save** وانتظر دقيقة واحدة حتى يظهر لك رابط الموقع:
   `https://USERNAME.github.io/REPO-NAME/`

## 3) تحويل الرابط إلى ملف APK
1. افتح موقع **PWABuilder**: `https://www.pwabuilder.com/`
2. الصق رابط GitHub Pages الخاص بك واضغط **Start**.
3. اختر **Package for stores → Android → Generate Package**.
4. نزّل الحزمة؛ ستجد بداخلها ملف `.apk` جاهزاً للتثبيت على هاتفك!
