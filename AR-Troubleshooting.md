<div dir="rtl">

# حل المشكلات

[English](EN-Troubleshooting) · السابق: [الأوامر والخيارات](AR-Commands)

## تشغيل CsoKit

### Windows يقول "Windows protected your PC"

هذا لأن الأداة غير موقّعة رقمياً. تأكد من الملف أول ([التثبيت، الخطوة 2](AR-Installation))، وإذا كان مطابق اضغط **More info** ثم **Run anyway**.

### رسالة "csokit.exe is not recognized"

يعني PowerShell مو مفتوح داخل مجلد CsoKit. افتحه من شريط العنوان في المجلد ([التثبيت، الخطوة 4](AR-Installation))، وابدأ الأمر بـ `.\csokit.exe`.

### رسالة "Warning: native backend unavailable"

ملف `CsoKit.Native.dll` مو موجود أو انمنع. الأداة تشتغل، بس تطلع ملفات أكبر. خل `CsoKit.Native.dll` في نفس مجلد `csokit.exe`. وإذا برنامج الحماية حذفه، اسمح لمجلد CsoKit وفك الضغط من جديد.

## ملفات الإخراج

### `OutputFileNameTooShort` أو `OutputFileNameTooLong`

الاسم اللي كتبته مع `-o` لازم يكون من 2 إلى 10 أحرف بدون الامتداد. `game.cso` يمشي، بس `x.cso` و `verylongname.cso` لا. أو شيل `-o` والأداة تختار الاسم.

### `OutputAlreadyExists`

الأداة ما تكتب فوق أي ملف إلا إذا طلبت. احذف الملف القديم أو غيّر اسمه، أو أضف `--force`.

### `NotEnoughDiskSpace`

الهارديسك يحتاج مكان للملف الجديد كامل. فضّي مساحة، أو احفظ في هارديسك ثاني باستخدام `-o`.

## ملفات خربانة أو غير مدعومة

### `CorruptCompressedBlock` أو "Re-dump required"

جزء من الملف ما ينقرأ، يعني الملف خربان. نزّله أو انسخه من القرص من جديد. وأمر `repair` ما يقدر يرجّع بيانات ناقصة.

### رسالة "Final CSO offset (أو ZSO offset) does not match the input file size"

الملف فيه بيانات زيادة في آخره، أو ناقص. يعني خربان، جيب نسخة جديدة.

### `InvalidMagic`

الملف مو بالصيغة اللي يقولها اسمه، مثلاً ملف متغيّر امتداده. افحصه بالأمر `.\csokit.exe detect "<file>"`.

### `UnsupportedContainer: Shallow verification does not support Zso`

ملفات ZSO و DAX تحتاج فحص كامل. أضف `--deep`.

## للحين المشكلة موجودة؟

[افتح بلاغ](https://github.com/HAKAMIQ/CsoKit/issues) واكتب فيه:

- إصدار CsoKit (`.\csokit.exe --version`) وإصدار Windows،
- الأمر اللي كتبته،
- مخرجات نفس الأمر بعد ما تضيف له `--json`.

شيل اسم المستخدم والمسارات الخاصة قبل. و**لا ترفق أبداً** ألعاب أو ملفات BIOS أو صور أقراص أو مفاتيح.

</div>
