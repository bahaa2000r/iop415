# إصلاح خطأ FilePicker.platform

تم تعديل استدعاء file_picker ليتوافق مع الإصدارات الحديثة من الحزمة.

## المشكلة
كان البناء يفشل برسالة:

```text
Error: Member not found: 'platform'.
final picked = await FilePicker.platform.pickFiles(
```

## الحل
تم استبدال:

```dart
FilePicker.platform.pickFiles(...)
```

بـ:

```dart
FilePicker.pickFiles(...)
```

حسب واجهة file_picker الحديثة.
