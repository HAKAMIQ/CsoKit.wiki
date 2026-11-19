<div dir="rtl">

# التثبيت

[English](EN-Installation) · التالي: [البدء السريع](AR-Quick-Start)

**تحتاج:** Windows 10 أو 11 (64-bit). وبس، لأن .NET موجود داخل الأداة.

## 1. نزّل الأداة

ادخل على [آخر إصدار](https://github.com/HAKAMIQ/CsoKit/releases/latest) ونزّل ملف `csokit-X.Y.Z-win-x64.zip`.

## 2. تأكد من الملف (يُفضّل)

صفحة الإصدار تعرض كود SHA-256 لملف ZIP. افتح PowerShell في مجلد التنزيلات واكتب (غيّر الاسم لاسم الملف اللي نزّلته):

</div>

```powershell
Get-FileHash .\csokit-0.6.5-win-x64.zip -Algorithm SHA256
```

<div dir="rtl">

إذا طلع الناتج نفس الكود اللي في صفحة الإصدار فالملف سليم. وإذا اختلف، احذفه ونزّله من جديد.

## 3. فك الضغط

فك ضغط الملف في مكان عادي، مثل `C:\Apps\CsoKit`، وخل كل الملفات مع بعض، خصوصاً:

- `csokit.exe`
- `CsoKit.Native.dll`: محرك الضغط السريع. بدونه الأداة تشتغل، بس تطلع ملفات أكبر وتنبّهك.

لا تشغّلها من داخل ملف ZIP، ولا من مجلد محمي مثل `C:\Program Files`.

## 4. أول فحص

افتح PowerShell داخل مجلد CsoKit: اضغط على شريط العنوان فوق في المجلد، واكتب `powershell` واضغط Enter. بعدين اكتب:

</div>

```powershell
.\csokit.exe native-info
```

<div dir="rtl">

لازم يطلع لك `Native available: True`:

![CsoKit native-info](https://raw.githubusercontent.com/wiki/HAKAMIQ/CsoKit/img-01-native-info.png)

- لو طلعت لك شاشة زرقاء من Windows مكتوب فيها "Windows protected your PC"، فهذا طبيعي لأن الأداة غير موقّعة رقمياً. إذا كان الكود في الخطوة 2 مطابق، اضغط **More info** ثم **Run anyway**.

وبس، ما فيه مثبّت.

<details>
<summary>هل CsoKit يحفظ إعدادات في أي مكان؟ وكيف أحذفه؟</summary>

CsoKit ما يحفظ أي إعدادات، وما يكتب شي غير الملفات اللي تطلبها منه. للحذف: احذف مجلده وبس.

</details>

---

التالي: **[البدء السريع ←](AR-Quick-Start)**

</div>
