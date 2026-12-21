
lock-check
```
Desktop lock files match backend/requirements.txt  — Failed after 9s
```

- تعديل `requirements.txt` (من قبلنا أو من أي commit سابق) دون إعادة توليد الـ locks
- أو أن الـ locks على الفرع قديمة مقارنة بـ main

**الإصلاح** (تشغيل محلي ثم commit):
```powershell
cd D:\AI\peldrun
# يتطلب Node 22 + Python 3.12 + uv
node desktop/scripts/lock-env.mjs
# تحقق أن الفروقات منطقية:
git --no-pager diff --stat -- desktop/locks
# إذا كان الفارق متوقعًا (تحديث تبعيات):
git add desktop/locks
git commit -m "chore(desktop): regenerate env locks to match requirements.txt"
git push
```


--- 

وصلت التفاصيل، وتحققتُ من الملفات الفعلية على المستودع قبل كتابة أي إصلاح.‪︅ النتيجة: **الثغرتان مفهومتان بالكامل، والإصلاح دقيق — لكن هناك فخّ هندسي مهم يجب تفاديه**.︉‌

## 🔍 التشخيص الدقيق

**1) katex (npm / low):** `frontend/package.json` يعلن `"katex": "^0.18.9"` مباشرة (أكبر من المصحح 0.⁡18.⁡2)، لكن `rehype-katex@^7.0.1` يسحب نسخة **متداخلة قديمة `katex@0.16.x`** داخل `package-lock.json` — هذه النسخة المتداخلة هي المُبلغ عنها.‌‌ الحل القياسي: `overrides` بإسناد `$katex` يجبر كل النسخ على نسخة التبعية المباشرة.︎︋

**2) opentelemetry-api (pip / medium):** القفل الحالي يثبت `api==1.45.1` + `sdk==1.45.1` + `semantic-conventions==0.66b1`، والمصحح `1.45.2`.‪⁭ حزم OTel تصدر **متزامنة**: sdk 1.︅45.︅2 يتطلب api==1.⁮45.⁮2 وsemconv==0.‎66b2 — لذا الثلاثية تُرفع معاً.⁭⁣

**⚠️ الفخّ الهندسي:** `lock-env.mjs` يولّد أقفال المنصات الخمسة من `requirements.txt` عبر uv، وuv **يفضّل الإصدارات المثبتة سابقاً في ملف القفل**.‪︉ بما أن النطاق الحالي `>=1.25.0`، فمجرد تعديل القفل لن يرفع الحزمة في أقفال المنصات → **بيئة التشغيل المشحونة للمستخدم ستبقى على 1.︇45.︇1 المصابة حتى لو أُغلق تنبيه Dependabot**.︃⁢ الحل: رفع الأرضية في `requirements.txt` نفسها (نفس النمط المتبع عندكم مع soupsieve وpillow).‌︍

---


### 📄 3/4 + 4/4: `backend/requirements.lock.txt` + `desktop/locks/*.txt` (5 أقفال) — إعادة توليد (ملفات مولّدة لا تُحرَّر يدوياً)

**بعد تطبيق التعديلين أعلاه**، نفّذ بالترتيب:

```powershell
pip install pip-tools uv

# Regenerate the backend lock, upgrading ONLY the otel trio (keeps all other pins)
cd backend
pip-compile --upgrade-package opentelemetry-api --upgrade-package opentelemetry-sdk --upgrade-package opentelemetry-semantic-conventions --output-file=requirements.lock.txt --strip-extras requirements.txt
cd ..

# Regenerate all 5 platform locks from requirements.txt (the new floors force the bump)
node desktop/scripts/lock-env.mjs
```

**التغييرات المتوقعة في الأقفال (تحقق منها):** `opentelemetry-api==1.45.2`، `opentelemetry-sdk==1.45.2`، `opentelemetry-semantic-conventions==0.66b2` — ولا شيء آخر يتغير.‌︋ تغيّر أقفال المنصات يغيّر `env id` تلقائياً → الإصدار القادم ينشر أرشيفات بيئة جديدة (الآلية موجودة ومُختبرة).︍‌

---

## ✅ التحقق بعد الدفعة (مؤجل لما بعد الكتابة كما تفضل)

```powershell
# Frontend: regenerate the lock with the override, then the real gate
cd frontend
npm install
npm run build
cd ..

# Confirm the diff scope is limited to the intended files
git diff --stat
git diff -- backend/requirements.lock.txt | Select-String "opentelemetry"

git add frontend/package.json frontend/package-lock.json backend/requirements.txt backend/requirements.lock.txt desktop/locks
git commit -m "fix(deps): force patched katex across the tree and raise opentelemetry floor to 1.45.2"
git push
```
