# محفظة توكي – MAHFAZET TOKI
apps/user  = تطبيق المستخدم | apps/admin = تطبيق الإدارة
الخادم: Supabase (مشروع mahfazet-toki). الـ APK بيتبني تلقائياً على GitHub Actions.

## الرفع من Termux (مرة واحدة)
pkg update -y && pkg install git unzip -y
termux-setup-storage
cd ~ && unzip -o ~/storage/downloads/toki-wallet.zip && cd toki-wallet
git init && git add . && git commit -m "first"
git branch -M main
git remote add origin https://github.com/USERNAME/toki-wallet.git
git push -u origin main
# عند طلب كلمة المرور: استخدم Personal Access Token (صلاحية repo) مش كلمة مرور GitHub.

## تنزيل الـ APK
GitHub > Actions > آخر Run > Artifacts: toki-user-apk و toki-admin-apk (ملف zip فيه app-debug.apk).
