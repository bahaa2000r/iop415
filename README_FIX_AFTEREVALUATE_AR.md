# إصلاح خطأ afterEvaluate في Codemagic

هذه النسخة تعالج الخطأ:

`Cannot run Project.afterEvaluate(Action) when the project is already evaluated.`

سبب الخطأ كان وجود كود داخل `android/build.gradle.kts` يستخدم `afterEvaluate` لإجبار إضافات Android على `compileSdk 36`.
تم حذف هذا الأسلوب واستبداله بإصلاح آمن يقوم بتعديل ملفات Gradle الخاصة بالتطبيق والإضافات مباشرة بعد `flutter pub get`.

## ما تم تعديله

- حذف كود `afterEvaluate` من إصلاحات Gradle.
- إضافة تنظيف تلقائي لأي بقايا من الإصلاح القديم داخل `android/build.gradle` أو `android/build.gradle.kts`.
- تحديث `codemagic.yaml` حتى يحذف مجلد `android` القديم وينشئه من جديد:
  - `rm -rf android`
  - `flutter create --platforms=android .`
- تشغيل سكربت الإصلاح قبل البناء مباشرة.

## طريقة الاستخدام على GitHub / Codemagic

1. ارفع هذه النسخة مكان النسخة القديمة.
2. تأكد أن GitHub لا يحتوي مجلد `android` قديم من النسخة السابقة.
3. شغل Build جديد على Codemagic.

إذا ظهر خطأ جديد، أرسل آخر 40 سطر من Log فقط.
