<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **STB HG680P-এর জন্য Armbian সেটআপ**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

HG680P STB-কে Armbian সহ একটি মিনি সার্ভার হিসাবে ব্যবহার করার আগে, একটি মসৃণ এবং ঝুঁকিমুক্ত ইনস্টলেশন নিশ্চিত করার জন্য কয়েকটি গুরুত্বপূর্ণ ধাপ নেওয়া দরকার। অনেক ব্যর্থতা ইনস্টলেশনের সময় নয়, বরং অপর্যাপ্ত প্রস্তুতির কারণে ঘটে।

</div>

---

### গুরুত্বপূর্ণ!!!

_নিশ্চিত করুন যে আপনি আপনার মিনি সার্ভারের জন্য একটি বুটেবল USB/হার্ড ড্রাইভ তৈরি করেছেন।_
_এবং আপনি যে ডিভাইসটি ব্যবহার করছেন তা arch(arm v7) অথবা arm64 (arm64/arm v8) আর্কিটেকচার।_

## দ্রুত শুরু

### আপনার ডিভাইসের জন্য উপযুক্ত DTB নির্বাচন করুন

আপনার বুটেবল ডিভাইসে `dtb` ফোল্ডারে যান, আপনার ডিভাইসের স্পেসিফিকেশনের সাথে মিলবে এমন `dtb` ফাইলের নাম নির্বাচন করুন। উদাহরণস্বরূপ, `HG680P STB` এর জন্য, আমি `meson-gxl-s905x-p212.dtb` ব্যবহার করব, এটি অনুলিপি করুন এবং আপনার বুটেবল ডিভাইসের রুটে পেস্ট করুন।

তারপর, এটি `dtb.img` নামকরণ করুন, এবং আপনি শেষ।

### FDT লক্ষ্য অবস্থান পরিবর্তন করুন

আপনার বুটেবল সিস্টেমের মূল ডিরেক্টরিতে `uEnv.txt` বা `armbianEnv.txt` নামক একটি ফাইল খুঁজুন।
এটি খুলুন, এবং আপনি এরকম কিছু দেখতে পাবেন:

![Example of FDT configuration](../content/fdt.png)

এবং [আপনার ডিভাইসের জন্য উপযুক্ত DTB নির্বাচন করুন](#আপনার-ডিভাইসের-জন্য-উপযুক্ত-dtb-নির্বাচন-করুন) পর্যায়ে আপনি যে DTB ফোল্ডারটি নির্বাচন করেছিলেন তার অনুযায়ী অবস্থান পরিবর্তন করুন, এবং ফাইলের নামও অবশ্যই `.dtb` ফর্ম্যাটের সাথে মেলে, `.img` নয়, এবং আপনি শেষ।

### (ঐচ্ছিক) Linux কার্নেল সিস্টেম রিসোর্সগুলিকে cgroup v1-এ কাজ করতে বাধ্য করুন (যদি আপনি Docker, Podman, systemd ব্যবহার করেন)

**তথ্য:** কার্নেল 4.15 থেকে, Linux cgroup v2 (কন্ট্রোল গ্রুপস ভার্সন 2) ব্যবহার করছে, এটি সফটওয়্যার সমর্থন না করার কারণে নয়, বরং কারণ সিস্টেম স্ট্যাকটি সত্যিই সম্পূর্ণভাবে সামঞ্জস্যপূর্ণ অবস্থায় নেই।

যদি আপনি কার্নেল সিস্টেমকে cgroup v1-এ কাজ করাতে চান, নিম্নলিখিত ধাপগুলি অনুসরণ করুন:

1. [FDT লক্ষ্য অবস্থান পরিবর্তন করুন](#fdt-লক্ষ্য-অবস্থান-পরিবর্তন-করুন) ধাপে যেমনটি করা হয়েছে তেমনভাবে `uEnv.txt` অথবা `armbianEnv.txt` ফাইলটি খুলুন

2. আপনার লাইনের শেষে এই কনফিগারেশন যোগ করুন এবং নিশ্চিত করুন এটি শুধুমাত্র এক স্পেস দিয়ে পৃথক:

```bash
systemd.unified_cgroup_hierarchy=0
```

আমার মতো, চূড়ান্ত লাইন/কোডটি হল `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0`, তাই আমি `systemd.unified_cgroup_hierarchy=0` যোগ করেছি এবং এটি এইরকম হবে:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` এবং আপনি শেষ।
