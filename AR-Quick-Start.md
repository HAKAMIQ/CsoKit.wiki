<div dir="rtl">

# البدء السريع

[English](EN-Quick-Start) · السابق: [التثبيت](AR-Installation) · التالي: [الأوامر والخيارات](AR-Commands)

كل الأوامر تكتبها في PowerShell مفتوح داخل مجلد CsoKit ([التثبيت، الخطوة 4](AR-Installation)). وحط مسار الملف بين علامتي تنصيص.

## وش الأمر اللي أحتاجه؟

| عندك | تبي | الأمر |
| --- | --- | --- |
| `.iso` | ملف `.cso` أصغر | `compress` |
| `.cso` أو `.zso` | ترجّع ملف `.iso` الأصلي | `decompress` |
| `.cso` أو `.zso` أو `.dax` | تتأكد إنه سليم | `verify --deep` |
| `.cso` أو `.zso` أو `.dax` غريب أو خربان | ملف `.cso` نظيف وقياسي | `repair` |

## ضغط ISO إلى CSO

</div>

```powershell
.\csokit.exe compress "D:\PSP\game.iso"
```

<div dir="rtl">

ملف CSO ينحفظ جنب ملف ISO. إذا طلع `Status: OK` فخلاص. وملف ISO الأصلي ما يتغيّر أبداً.

## فك CSO أو ZSO إلى ISO

</div>

```powershell
.\csokit.exe decompress "D:\PSP\game.cso"
.\csokit.exe decompress "D:\PSP\game.zso"
```

<div dir="rtl">

ملف ISO ينحفظ جنب الملف الأصلي.

## فحص ملف

</div>

```powershell
.\csokit.exe verify "D:\PSP\game.cso" --deep
```

<div dir="rtl">

إذا طلع `Status: OK` فالملف سليم. خيار `--deep` يقرأ كل الأجزاء، وبدونه يفحص رأس ملف CSO وفهرسه بس.

> نصيحة: خل ملفك الأصلي لين تفحص الملف الجديد بـ `verify --deep`.

## أسماء الملفات الناتجة

بدون `-o`، الأداة تسمّي الملف الجديد على اسم الأصلي وما تكتب فوق أي ملف. والاسم ينقص لأول 10 أحرف: `Street Cricket Champions Europe.iso` يصير `Street Cri.cso`.

إذا تبي تختار الاسم بنفسك استخدم `-o`. ولازم يكون الاسم من 2 إلى 10 أحرف، بدون الامتداد:

</div>

```powershell
.\csokit.exe compress "D:\PSP\game.iso" -o "D:\PSP\cricket.cso"
```

<div dir="rtl">

## الإيقاف

اضغط **Ctrl+C**. الأداة توقف وتحذف الملف الناقص.

---

التالي: **[الأوامر والخيارات ←](AR-Commands)**

</div>
