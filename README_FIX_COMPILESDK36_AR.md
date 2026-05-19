# إصلاح خطأ file_picker / compileSdk 36

تم تعديل هذه النسخة لحل خطأ البناء على Codemagic:

`Dependency :flutter_plugin_android_lifecycle requires compileSdk 36, but :file_picker is compiled against android-34`

## التعديلات

- تحديث `file_picker` إلى `^11.0.2`.
- إجبار Android app/plugins على استخدام `compileSdk 36` عبر سكربت `tool/apply_android_internet_fix.py`.
- تشغيل السكربت مرة ثانية بعد `flutter pub get` حتى يتم إصلاح إضافات Flutter داخل Pub cache مثل `file_picker`.
- إضافة `flutter clean` قبل `flutter pub get` في Codemagic وسكربت Windows.

## الاستخدام

ارفع هذه النسخة مكان القديمة على GitHub، ثم شغل Codemagic من جديد.
