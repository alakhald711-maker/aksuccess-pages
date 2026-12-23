# سمّعلي
تصميم وتطوير: Alaa Khaled

## التشغيل
1. فكّي الضغط وافتحي الطرفية داخل المجلد.
2. اختياري (للذكاء الاصطناعي وملفات PDF وWord): أنشئي مفتاحاً من Google AI Studio ثم:
   - Windows PowerShell: `$env:GEMINI_API_KEY="مفتاحك"`
   - Mac/Linux: `export GEMINI_API_KEY="مفتاحك"`
3. `python server.py` (أو `python3 server.py`)
4. افتحي http://localhost:8000 في Chrome أو Edge.

لا تفتحي index.html بالنقر المزدوج. للتجربة على الهاتف تحتاجين استضافة HTTPS.
لا تنشري server.py للعامة كما هو: لا يوجد فيه تسجيل دخول ولا حد للاستخدام.
