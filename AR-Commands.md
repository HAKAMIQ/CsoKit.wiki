<div dir="rtl">

# الأوامر والخيارات

[English](EN-Commands) · السابق: [البدء السريع](AR-Quick-Start) · التالي: [حل المشكلات](AR-Troubleshooting)

ما تحتاج أي خيار عشان تبدأ، الإعدادات الافتراضية هي المنصوح فيها. والأمر `.\csokit.exe --help` يعرض كل شي.

## الأوامر

| الأمر | وش يسوي |
| --- | --- |
| `compress <file.iso>` | يضغط ISO إلى CSO. |
| `compress <file.iso> --measure` | يقدّر حجم CSO بدون ما يكتب ملف. |
| `decompress <file.cso|file.zso|file.dax>` | يرجّع CSO أو ZSO أو DAX إلى ISO. |\|file.zso>` | يرجّع CSO أو ZSO إلى ISO. |
| `verify <file>` | يفحص ملف CSO أو ZSO أو DAX. أضف `--deep` عشان يقرأ كل الأجزاء. |
| `repair <file> -o <new.cso>` | يعيد بناء ISO أو CSO أو ZSO أو DAX إلى CSO نظيف. ما يقدر يرجّع بيانات ناقصة. |
| `detect <file>` | يعرض صيغة الملف. |
| `info <file.cso>` | يعرض رأس ملف CSO. |
| `analyze <file.iso> --psp` | يفحص تركيب ISO حق PSP بدون ما يغيّره. |
| `native-info` | يتأكد إن محرك الضغط السريع شغّال. |

## الخيارات

| الخيار | مع | وش يسوي |
| --- | --- | --- |
| `-o <path>` | compress, decompress, repair | تختار ملف الإخراج. الاسم لازم من 2 إلى 10 أحرف. |
| `--force` | compress, decompress, repair | يسمح بالكتابة فوق ملف موجود. |
| `--profile <name>` | compress, repair | تختار ملف إعداد الضغط (تحت). |
| `--deep` | verify | يقرأ ويفك كل الأجزاء. |
| `--sha256` | verify | يطبع بصمة SHA-256 لبيانات ISO الأصلية بعد. |
| `--deep-verify` | compress, repair | يفحص الملف الجديد بعد ما ينكتب. |
| `--threads <n>` | compress | عدد أنوية المعالج. |
| `--json` | الكل | مخرجات للسكربتات والبرامج. |
| `--quiet` | compress, decompress | يطبع أقل. |

## ملفات إعداد الضغط

| الملف | متى تستخدمه |
| --- | --- |
| `game-safe` | **الافتراضي.** أفضل خيار للعب. |
| `compat` | للمحاكيات أو الأجهزة اللي تدقق على ملفات CSO. |
| `fast` | أسرع، والملفات أكبر شوي. |
| `smallest` | يحاول أكثر عشان ملفات أصغر، وأبطأ. |
| `archive-smallest` | أصغر ملفات للتخزين، وتجريبي. |

</div>

```powershell
.\csokit.exe compress "C:\PSP\game.iso" --profile fast
```

<div dir="rtl">

<details>
<summary>أكواد الخروج (للسكربتات)</summary>

| الكود | المعنى |
| ---: | --- |
| 0 | نجاح |
| 1 | فشل عام |
| 2 | أمر أو خيار غلط |
| 10 | ملف الإدخال مو موجود |
| 11 | رأس الملف غير صالح |
| 12 | صيغة غير مدعومة |
| 13 | فهرس خربان |
| 14 | ملف الإخراج موجود من قبل |
| 15 | ما يقدر يكتب ملف الإخراج |
| 16 | المساحة ما تكفي |
| 20 | فشل فك الضغط |
| 21 | فشل الضغط |
| 130 | انلغت العملية |

</details>

---

التالي: **[حل المشكلات ←](AR-Troubleshooting)**

</div>
