# خريطة تصنيف أحياء اللاذقية

مشروع بسيط لعرض مجموعات GeoJSON على Leaflet مع طبقة قمر صناعي وملصقات.

ملفات المشروع:
- `index.html` — صفحة الويب الرئيسية.
- `style.css` — أنماط الخريطة.
- `data.geojson` — بيانات المناطق (GeoJSON).

نشر بسرعة باستخدام GitHub Pages أو Netlify (انظر التعليمات في README).

طريقة تشغيل محليًا (نسخ ولصق في PowerShell):
```powershell
# اختياري: تهيئة git محلي
git init
git add .
git commit -m "Initial commit"

# افتح index.html مباشرة في المتصفح أو استخدم خادم بسيط:
# Python 3
python -m http.server 8000
# ثم افتح http://localhost:8000
```

نقاط مهمة:
- إن كانت الإحداثيات في `data.geojson` بالترتيب [lat, lon] فستحتاج إلى تبديلها إلى [lon, lat].
- عندما تنشر على GitHub Pages اختر فرع `main` أو مجلد `/` كـ Source.

إذا تريد، أستطيع: تهيئة git محليًا ورفع الملفات إلى مستودع GitHub إذا وفرت الإذن أو أنشأت الريبو بنفسك.
