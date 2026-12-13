# گزارش پروژه سیستم‌عامل H4X
## افزودن فراخوانی سیستمی getppid

### ۱. هدف پروژه

هدف این بخش از پروژه، اضافه‌کردن فراخوانی سیستمی `getppid` به سیستم‌عامل آموزشی H4X است. این فراخوانی، شناسهٔ فرایند والد (Parent Process ID یا PPID) فرایند جاری را برمی‌گرداند.

برای قابل‌آزمایش‌بودن قابلیت، فرمان `getppid` نیز به shell اضافه شد تا کاربر بتواند شناسهٔ فرایند والد را مستقیماً در محیط سیستم‌عامل مشاهده کند.

مخزن فورک‌شده:
https://github.com/PayamAlim/H4X

### ۲. فایل‌های تغییر‌یافته و دلیل هر تغییر

برای پیاده‌سازی این قابلیت، شش فایل تغییر کردند:

| فایل | تغییر انجام‌شده و دلیل آن |
|---|---|
| `kernel/syscall.h` | تعریف شمارهٔ جدید `SYS_getppid` با مقدار ۲۴ و افزایش `NSYSCALL` به ۲۵؛ برای اختصاص شماره به فراخوانی جدید و افزایش اندازهٔ جدول. |
| `kernel/syscall.c` | معرفی تابع `sys_getppid` و ثبت آن در جدول `handlers`؛ تا هسته بتواند شمارهٔ فراخوانی را به تابع مربوط متصل کند. |
| `kernel/sysproc.c` | پیاده‌سازی `sys_getppid`؛ برای پیدا کردن فرایند جاری و برگرداندن `parent_pid` آن. |
| `user/user.h` | افزودن اعلان تابع `getppid`؛ تا کدهای فضای کاربر بتوانند این تابع را فراخوانی کنند. |
| `user/ulib.c` | افزودن wrapper تابع `getppid` با استفاده از `usyscall`؛ برای ارسال درخواست از فضای کاربر به هسته. |
| `user/sh.c` | افزودن فرمان `getppid` به shell؛ تا مقدار بازگشتی نمایش داده شود و خطا نیز مدیریت شود. |

فیلد `parent_pid` از قبل در ساختار فرایندهای پروژه وجود داشت و هنگام ایجاد فرایند مقداردهی می‌شد؛ بنابراین نیازی به تغییر فایل‌های مربوط به تعریف ساختار یا ایجاد فرایند نبود.

### ۳. نحوهٔ پیاده‌سازی و مسیر رفت‌وبرگشت درخواست

مسیر اجرای فراخوانی سیستمی به این صورت است:

```text
فرمان getppid در shell
          |
          v
تابع getppid() در فضای کاربر
          |
          v
wrapper در user/ulib.c
          |
          v
usyscall(SYS_getppid, ...)
          |
          v
ورود درخواست به هسته و بررسی شمارهٔ system call
          |
          v
جدول handlers در kernel/syscall.c
          |
          v
تابع sys_getppid در kernel/sysproc.c
          |
          v
myproc()  --->  دریافت فرایند جاری
          |
          v
خواندن parent_pid
          |
          v
بازگشت مقدار به فضای کاربر
          |
          v
چاپ PID والد در shell
```

جزئیات مراحل:

1. کاربر در shell فرمان `getppid` را وارد می‌کند. بخش پردازش فرمان‌ها در `user/sh.c` تابع `getppid()` را صدا می‌زند.
2. تابع `getppid()` که در `user/ulib.c` پیاده‌سازی شده، شمارهٔ `SYS_getppid` را از طریق تابع عمومی `usyscall` به مسیر فراخوانی سیستمی ارسال می‌کند.
3. درخواست وارد هسته می‌شود. هسته با استفاده از شمارهٔ فراخوانی سیستمی، خانهٔ متناظر را در جدول `handlers` پیدا می‌کند.
4. چون خانهٔ شمارهٔ ۲۴ به `sys_getppid` متصل شده است، این تابع اجرا می‌شود.
5. تابع `sys_getppid` با `myproc()` فرایند جاری را به دست می‌آورد. اگر فرایند جاری معتبر باشد، مقدار `parent_pid` آن برگردانده می‌شود؛ در غیر این صورت مقدار `-1` به‌عنوان خطا برگردانده می‌شود.
6. مقدار بازگشتی از مسیر system call به wrapper فضای کاربر و سپس به کد shell می‌رسد. shell در صورت منفی‌بودن مقدار، پیام خطا چاپ می‌کند و در غیر این صورت PID والد را نمایش می‌دهد.

کد اصلی تابع هسته:

```c
int sys_getppid(struct trapframe *tf) {
  (void)tf;
  struct proc *p = myproc();
  return p ? p->parent_pid : -1;
}
```

کد wrapper در فضای کاربر:

```c
int getppid(void) {
  return (int)usyscall(SYS_getppid, 0, 0, 0, 0, 0);
}
```

### ۴. محیط و مراحل ساخت و اجرای پروژه

آزمایش در محیط Ubuntu داخل ماشین مجازی VMware انجام شد.

- سیستم‌عامل: Ubuntu 22.04.5 LTS
- معماری هدف: RISC-V 64-bit
- شبیه‌ساز: QEMU نسخهٔ 6.2.0
- کامپایلر متقاطع: xPack RISC-V Embedded GCC نسخهٔ 15.2.0
- استاندارد زبان C: GNU C17

پس از نصب و آماده‌سازی ابزارهای لازم، در مسیر پروژه دستور ساخت زیر اجرا شد:

```bash
make CROSS=riscv-none-elf- CFLAGS="-std=gnu17 -march=rv64imac_zicsr_zifencei -mabi=lp64 -mcmodel=medany -ffreestanding -fno-stack-protector -fno-pie -nostdinc -nostartfiles -nodefaultlibs -O2 -g -Wall -Wextra -Wno-unused-parameter -Ikernel -Iinclude -Iuser" LDFLAGS="-m elf64lriscv -T kernel/kernel.ld -nostdlib"
```

ساخت پروژه با موفقیت انجام شد و فایل‌های خروجی در پوشهٔ `build/` تولید شدند.

برای اجرای سیستم‌عامل در QEMU دستور زیر اجرا شد:

```bash
make CROSS=riscv-none-elf- CFLAGS="-std=gnu17 -march=rv64imac_zicsr_zifencei -mabi=lp64 -mcmodel=medany -ffreestanding -fno-stack-protector -fno-pie -nostdinc -nostartfiles -nodefaultlibs -O2 -g -Wall -Wextra -Wno-unused-parameter -Ikernel -Iinclude -Iuser" LDFLAGS="-m elf64lriscv -T kernel/kernel.ld -nostdlib" qemu
```

پس از اجرای موفق، پیام راه‌اندازی هسته و shell نمایش داده شد و محیط دریافت فرمان آماده شد.

### ۵. مراحل آزمایش و خروجی‌ها

#### ۵-۱. آزمایش در shell اصلی

پس از راه‌اندازی سیستم، فرایند `init` دارای PID برابر ۱ و shell اصلی دارای PID برابر ۲ بود. در shell اصلی فرمان زیر اجرا شد:

```text
H4X[1]:/$ getppid
1
```

خروجی `1` نشان می‌دهد والد shell اصلی، فرایند `init` با PID برابر ۱ است.

برای تطبیق نتیجه، دستور `ps` نیز اجرا شد:

```text
PID  STATE      NAME       PPID
1    SLEEPING   init       0
2    RUNNING    sh         1
```

در این خروجی، مقدار PPID مربوط به shell با PID برابر ۲، عدد ۱ است؛ بنابراین با نتیجهٔ `getppid` مطابقت دارد.

#### ۵-۲. آزمایش در shell تو‌در‌تو

در shell اصلی فرمان `shell` اجرا شد تا یک shell جدید ایجاد شود:

```text
H4X[1]:/$ shell
Entering shell level 2 (pid 3). Type exit to return.
H4X[2]:/$ getppid
2
```

shell جدید دارای PID برابر ۳ است و خروجی `getppid` برابر ۲ شد. این نتیجه نشان می‌دهد والد shell تو‌در‌تو، shell اصلی با PID برابر ۲ است.

برای بررسی مستقل، در shell تو‌در‌تو دستور `ps` اجرا شد:

```text
PID  STATE      NAME       PPID
1    SLEEPING   init       0
2    SLEEPING   sh         1
3    RUNNING    sh         2
```

در جدول نیز PPID فرایند شمارهٔ ۳ برابر ۲ است؛ پس نتیجهٔ `getppid` با اطلاعات فهرست فرایندها مطابقت دارد.

#### ۵-۳. بررسی بازگشت به shell اصلی و فرمان‌های قبلی

پس از اجرای `exit` در shell تو‌در‌تو، به shell اصلی بازگشتیم. اجرای دوبارهٔ `getppid` در shell اصلی مقدار ۱ را برگرداند.

برای اطمینان از اینکه تغییرات، عملکرد فرمان‌های قبلی را مختل نکرده‌اند، فرمان‌های `help`، `pwd`، `ls`، `echo`، `history`، `fork-demo` و `exit` نیز آزمایش شدند و اجرا شدند. فرمان `fork-demo` نیز ایجاد فرزند و جمع‌آوری آن توسط والد را نشان داد.

### ۶. نتیجه‌گیری

فراخوانی سیستمی `getppid` با موفقیت به H4X اضافه شد. برای این کار، شمارهٔ system call تعریف شد، تابع متناظر در هسته پیاده‌سازی و به جدول فراخوانی‌ها متصل شد، wrapper فضای کاربر ایجاد شد و فرمانی برای نمایش نتیجه در shell اضافه شد.

پروژه با موفقیت ساخته و در QEMU اجرا شد. آزمایش در shell اصلی مقدار ۱ و در shell تو‌در‌تو مقدار ۲ را برگرداند. هر دو مقدار با ستون PPID در خروجی `ps` مطابقت داشتند. همچنین فرمان‌های قبلی shell پس از تغییرات قابل اجرا باقی ماندند.

### ۷. محتویات تحویلی

- `github_link.txt`: لینک مخزن فورک‌شدهٔ پروژه
- `report.md`: گزارش پیاده‌سازی، توضیح تغییر فایل‌ها، مسیر رفت‌وبرگشت درخواست، مراحل ساخت و اجرای پروژه و نتایج آزمایش
