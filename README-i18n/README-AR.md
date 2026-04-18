<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **إعداد Armbian لجهاز STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

قبل أن تتمكن من استخدام HG680P STB كخادم مصغر مع Armbian، يجب اتخاذ عدة خطوات مهمة لضمان تثبيت سلس وخالٍ من المخاطر. تحدث العديد من حالات الفشل ليس أثناء التثبيت، بل بسبب إعداد غير كافٍ.

</div>

---

### هام!!!

_تأكد من أنك قد أنشأت USB/قرص صلب قابل للتمهيد لخادمك المصغر._
_وأن الجهاز الذي تستخدمه هو بنية arch(arm v7) أو arm64 (arm64/arm v8)._

## البدء السريع

### اختر ملف DTB الذي يناسب جهازك

انتقل إلى مجلد `dtb` على جهاز التمهيد الخاص بك، واختر اسم ملف `dtb` الذي يتوافق مع مواصفات جهازك. على سبيل المثال، بالنسبة لـ `HG680P STB`، سأستخدم `meson-gxl-s905x-p212.dtb`، انسخه والصقه في جذر جهاز التمهيد.

ثم قم بإعادة تسميته إلى `dtb.img`، وتم الأمر.

### قم بتغيير موقع الهدف لـ FDT

ابحث عن ملف باسم `uEnv.txt` أو `armbianEnv.txt` في جذر نظام التمهيد الخاص بك.
افتحه، وسترى شيئًا مثل هذا:

![Example of FDT configuration](../content/fdt.png)

وقم بتغيير الموقع وفقًا لمجلد DTB الذي قمت بتحديده في المرحلة [اختر ملف DTB الذي يناسب جهازك](#اختر-ملف-dtb-الذي-يناسب-جهازك)، ويجب أيضًا أن يكون اسم الملف بتنسيق `.dtb` وليس `.img`، ثم انتهيت.

### (اختياري) فرض عمل موارد نظام نواة Linux في cgroup v1 (إذا كنت تستخدم Docker أو Podman أو systemd)

**معلومة:** منذ النواة 4.15، يستخدم Linux cgroup v2 (مجموعات التحكم الإصدار 2) ليس لأن البرنامج لا يدعمه، بل لأن طبقة النظام ليست في حالة متوافقة تمامًا بعد.

إذا كنت تريد فرض عمل نظام النواة في cgroup v1، فقم بالخطوات التالية:

1. افتح الملف `uEnv.txt` أو `armbianEnv.txt` كما في الخطوة [قم بتغيير موقع الهدف لـ FDT](#قم-بتغيير-موقع-الهدف-لـ-fdt)

2. أضف هذا التكوين في نهاية السطر الخاص بك وتأكد من أنه مفصول بمسافة واحدة:

```bash
systemd.unified_cgroup_hierarchy=0
```

مثل نهاية السطر/الكود الخاصة بي هو `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` لذلك أعددت `systemd.unified_cgroup_hierarchy=0` وسيكون هكذا:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` وتم الأمر.
