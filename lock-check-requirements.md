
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

pip install pip-tools uv

# Regenerate the backend lock, upgrading ONLY the otel trio (keeps all other pins)
cd backend
pip-compile --upgrade-package opentelemetry-api --upgrade-package opentelemetry-sdk --upgrade-package opentelemetry-semantic-conventions --output-file=requirements.lock.txt --strip-extras requirements.txt
cd ..

# Regenerate all 5 platform locks from requirements.txt (the new floors force the bump)
node desktop/scripts/lock-env.mjs
