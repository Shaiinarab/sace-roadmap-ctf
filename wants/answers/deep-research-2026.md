# Cybersecurity & CTF in 2026 — مسیر امن و رایگان برای دانشجوی ایرانی

**Task:** deep-research-2026  
**Checked:** 2026-12-25  
**مخاطب:** دانشجوی ایرانی با بودجه محدود، بدون کارت بین‌المللی و بدون KYC

## خلاصه اجرایی

برای این مسیر، اولویت باید **یادگیری در محیط مجاز، ثبت شواهد، تحلیل و اصلاح دفاعی** باشد؛ نه جمع‌آوری ابزار یا اجرای تست روی هدف واقعی. مسیر فعلی ده مرحله‌ای از Scope و ایمنی تا طراحی چالش، ترتیب مناسبی دارد.

هیچ سرویس پولی، bug-bounty account یا KYC-only platform نباید پیش‌نیاز باشد. بهترین ترکیب رایگان، آزمایشگاه‌های محلی و منابع عمومی است. وضعیت دسترسی از شبکه داخل ایران برای سرویس‌های میزبانی‌شده OPEN است؛ این بررسی دسترسی منطقه‌ای را از ایران آزمایش نکرده است.

## الف) ده منبع رایگان و قابل استفاده

| منبع | کاربرد | هزینه/حساب | ایران | بررسی |
|---|---|---|---|---|
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | آموزش و آزمایشگاه‌های تعاملی امنیت وب در محیط آموزشی خود پلتفرم | ۱۰۰٪ رایگان؛ حساب رایگان برای ذخیره پیشرفت؛ Burp Community Edition رایگان است | OPEN | 2026-12-25 |
| [picoCTF](https://picoctf.org/) | چالش‌های مقدماتی CTF برای دانش‌آموز/دانشجو و تمرین در محیط کنترل‌شده | رایگان؛ حساب برای شرکت و ذخیره پیشرفت لازم است | OPEN؛ صفحه اصلی در ابزار مرور این بررسی قابل دریافت نبود | 2026-12-25 |
| [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/) | شروع از Linux و command line با چالش‌های سطح‌بندی‌شده | رایگان؛ اتصال SSH؛ حساب پرداختی لازم نیست | صفحه در ابزار مرور باز شد؛ اتصال SSH از ایران OPEN | 2026-12-25 |
| [CryptoHack](https://cryptohack.org/faq/) | تمرین رمزنگاری آموزشی با puzzleهای کوچک و توضیح مفهومی | رایگان؛ حساب برای ذخیره پیشرفت؛ بدون پرداخت | OPEN | 2026-12-25 |
| [OWASP Juice Shop](https://owasp.org/projects/juice-shop/) | برنامه عمداً آسیب‌پذیر برای آموزش Web Security و CTF | متن‌باز MIT و رایگان؛ اجرای محلی با Docker/Node؛ بدون حساب | پس از دریافت محلی؛ دانلود OPEN | 2026-12-25 |
| [OWASP WebGoat](https://owasp.org/projects/webgoat/) | آزمایشگاه تعاملی برنامه وب عمداً آسیب‌پذیر، با هشدارهای ایمنی روشن | متن‌باز و رایگان؛ اجرای محلی؛ بدون حساب | پس از دریافت محلی؛ دانلود OPEN | 2026-12-25 |
| [MITRE ATT&CK](https://attack.mitre.org/) | واژگان مشترک برای رفتار مهاجم، threat modeling و نگاشت رفتار به دفاع | دانش‌نامه عمومی و رایگان؛ بدون حساب | OPEN | 2026-12-25 |
| [OWASP Top 10:2025](https://owasp.org/projects/top-ten) | آشنایی با ریسک‌های اصلی برنامه‌های وب؛ نسخه منتشرشده فعلی ۲۰۲۵ است | رایگان و عمومی؛ بدون حساب | OPEN | 2026-12-25 |
| [OWASP ASVS 5.0](https://github.com/OWASP/ASVS) | الزامات قابل آزمون برای طراحی، پیاده‌سازی و بررسی امنیت برنامه | رایگان؛ CC BY-SA 4.0؛ بدون حساب برای مطالعه | OPEN | 2026-12-25 |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | تحلیل ایستای فایل‌های آموزشی، disassembly و decompilation | رایگان و متن‌باز Apache-2.0؛ نصب محلی؛ JDK 25 لازم است؛ بدون حساب | پس از دریافت محلی؛ دانلود OPEN | 2026-12-25 |

### مرجع تکمیلی

[NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) یک راهنمای رایگان و قدیمی‌تر (۲۰۰۸) برای برنامه‌ریزی و ارزیابی آزمون امنیتی است. آن را برای روش، محدوده و گزارش‌نویسی استفاده کن، نه برای فهرست تهدیدهای امروز.

## ب) تغییرات مهم ۲۰۲۴ تا پایان ۲۰۲۶

### ۱. OWASP Top 10 به نسخه ۲۰۲۵ رسیده است

نسخه منتشرشده فعلی OWASP Top 10، نسخه ۲۰۲۵ است. در آن Software Supply Chain Failures، Insecure Design و Mishandling of Exceptional Conditions برجسته‌اند. برای آموزش، Top 10 سند آگاهی‌بخشی است؛ ASVS 5.0 برای تبدیل نیاز امنیتی به معیار قابل آزمون مناسب‌تر است.

### ۲. امنیت سامانه‌های GenAI و agentic جدی‌تر شده است

OWASP GenAI Security Project در ۲۰۲۶، LLM Top 10 و منابع Agentic AI Security را توسعه داده است. برای مسیر CTF، این موضوع باید به شکل دفاعی و آزمایشگاهی اضافه شود: prompt injection، excessive agency، data leakage، tool permissions و اعتماد به خروجی ابزار. هیچ تمرین نباید به سرویس عمومی یا حساب واقعی گسترش پیدا کند.

### ۳. Supply chain و cloud/container در مهندسی امنیت اهمیت بیشتری دارند

فقط ضعف کد کافی نیست. وابستگی‌های third-party، imageهای container، build pipeline، secrets، artifact provenance و permissionهای CI باید بخشی از مدل تهدید باشند. یک challenge خوب می‌تواند خطای پیکربندی را در محیط محلی نشان دهد و راه اصلاح را مطالبه کند.

### ۴. AI می‌تواند نوشتن و بازبینی را سریع کند، اما evidence را جایگزین نمی‌کند

AI می‌تواند فرضیه، سوال راهنما، تست دفاعی و بازخورد writeup پیشنهاد کند. خروجی باید با source، آزمایش در sandbox و توضیح انسانی تایید شود. flag به‌تنهایی evidence نیست؛ باید scope، روش، فرض و remediation ثبت شوند.

## پ) بررسی مخزن و سایت

### وضعیت زنده

https://shaiinarab.github.io/sace-roadmap-ctf/ در ابزار مرور این بررسی قابل دریافت نبود. هر دو workflow اعتبارسنجی و GitHub Pages deployment روی commit 0f1d6c5624cfbc223c2e59c63988180da0fd6dff موفق بودند. موفقیت Actions به معنی دسترسی HTTP از همه شبکه‌ها نیست؛ دسترسی زنده و ایران OPEN است.

### محتوای فعلی

- README، docs/roadmap.md و manifest.json ده مرحله از 00 تا 09 را هماهنگ توصیف می‌کنند.
- docs/safety.md محدوده مجاز، ممنوعیت هدف بیرونی، حریم خصوصی، malware isolation و OSINT اخلاقی را روشن کرده است.
- assets/app.js فقط چک‌لیست پیشرفت را در localStorage مرورگر ذخیره می‌کند؛ داده حساس یا حساب کاربری ایجاد نمی‌کند.
- مسیر خروجی‌محور است: Scope Sheet، Challenge Log، writeup، تحلیل، remediation و challenge pack.

### مشکلات مستند

1. **AGENTS.md:** به ../../AGENTS.md، ../../.agents/skills/... و مسیرهای خارج از clone اشاره می‌کند. این دستورالعمل‌ها در مخزن مستقل موجود نیستند.
2. **SIDEWAYS.md:** مسیرهای نسبی ../../hub/sace-hub/... و ../networking-roadmap/ در clone مستقل resolve نمی‌شوند. باید به URLهای canonical GitHub تبدیل شوند.
3. **llms.txt:** SACE را «Zand CE association» معرفی می‌کند و نمایندگی رسمی موسسه را القا می‌کند؛ این هویت باید اصلاح شود.
4. **index.html و stages.html:** کارت شروع می‌گوید آزمون تشخیصی «جایت را دقیق می‌گوید». با آزمون کوتاه و یک سوال در برخی مراحل، این ادعا بیش از حد قطعی است؛ باید «نقطه شروع پیشنهادی» باشد.
5. **assets/sace-diag.js:** از shared engine قدیمی استفاده می‌کند؛ renderer و URL handling باید پس از تایید نسخه canonical در sace-roadmap-ai همگام شوند. در نسخه فعلی، الگوی innerHTML و لینک‌های بدون اعتبارسنجی باید بازبینی شود.
6. **دسترسی آنلاین:** PortSwigger، CryptoHack و OverTheWire منابع بیرونی‌اند؛ هیچ‌کدام نباید تنها مسیر عبور باشد. برای هر بخش، یک lab محلی یا writeup آفلاین جایگزین نگه دار.
7. **OSINT:** README مرز اخلاقی را درست بیان می‌کند؛ این بخش باید فقط تحلیل منابع عمومی و داده ساختگی باشد، نه شناسایی یا تماس با افراد واقعی.

## ت) حداقل پورتفولیوی قابل دفاع

| پروژه | خروجی | معیار پذیرش |
|---|---|---|
| ۱. Web lab writeup | گزارش یک چالش آموزشی PortSwigger یا Juice Shop | scope، فرض، شواهد، اثر در همان lab و remediation |
| ۲. Crypto challenge | توضیح ریاضی/مفهومی یک puzzle آموزشی | تفاوت encoding، hashing و encryption درست بیان شود؛ حل قابل بازتولید باشد |
| ۳. Digital forensics | گزارش یک فایل ساختگی با hash و timeline | اصل فایل حفظ شود؛ ابزار/نسخه و chain of custody ثبت شود |
| ۴. Reverse engineering | تحلیل ایستای یک برنامه toy با Ghidra | رفتار مورد انتظار، ورودی/خروجی و محدودیت تحلیل روشن باشد؛ malware اجرا نشود |
| ۵. Challenge pack | یک چالش آموزشی containerized با راهنما و solution | scope، نسخه، reset، hint، rubric، remediation و روش اجرای localhost |
| ۶. Security review | threat model برای یک برنامه نمونه | دارایی، مرز اعتماد، ریسک و کنترل قابل آزمون مشخص باشد |

## ث) پنج روش استفاده از AI بدون واگذاری فکر

1. **Hint ladder:** مدل فقط یک سرنخ در هر نوبت بدهد؛ راه‌حل کامل تا بعد از تلاش مستقل ممنوع.
2. **Writeup reviewer:** مدل از تو شواهد، scope، فرض و remediation بخواهد؛ متن نهایی را خودت بنویس.
3. **Defensive test generator:** از مدل بخواه تست‌های منفی و مرزی برای برنامه toy بسازد؛ آن‌ها را فقط در lab اجرا کن.
4. **Safety reviewer:** قبل از تمرین، از مدل بخواه بررسی کند آیا scope، مالک، reset و شبکه آزمایش مشخص‌اند؛ مدل جای مجوز واقعی را نمی‌گیرد.
5. **AI-free viva:** در پایان، بدون AI روش، شواهد، محدودیت و اصلاح را در سه دقیقه توضیح بده.

هیچ secret، داده شخصی، token یا آدرس هدف واقعی را به مدل عمومی نده. AI هرگز مجوز انجام آزمایش را ایجاد نمی‌کند.

## چه چیزهایی در این مخزن باید تغییر کند

1. **AGENTS.md:** دستورالعمل‌های لازم را داخل clone قرار بده و تمام workspace-relative references را حذف کن.
2. **SIDEWAYS.md:** مسیر SACE Hub و Networking را به URLهای canonical GitHub تبدیل کن.
3. **llms.txt:** هویت مستقل SACE را جایگزین «Zand CE association» کن.
4. **index.html و stages.html:** ادعای «دقیقاً می‌گوید کجایی» را به «نقطه شروع پیشنهادی» تغییر بده؛ root تشخیصی باید aria-live داشته باشد.
5. **assets/sace-diag.js:** پس از تایید shared engine canonical، نسخه امن textContent/createElement و HTTPS-only links را همگام کن.
6. **docs/roadmap.md:** برای هر مرحله یک acceptance rubric، زمان تخمینی و یک lab محلی جایگزین مشخص کن.
7. **docs/safety.md:** اجرای WebGoat/Juice Shop را فقط روی localhost یا VM ایزوله، با reset و داده ساختگی توضیح بده؛ هیچ port عمومی باز نشود.
8. **docs/deployment.md:** نسخه Node/Docker و روش توقف/حذف محیط آزمایش را مستند کن؛ deployment عمومی هدف تمرین نیست.
9. **wants/:** link-audit و safe-CTF-practice-path را جدا نگه دار؛ این گزارش آن‌ها را انجام‌شده علامت نمی‌زند.

## منابع اولیه و تاریخ بررسی

- PortSwigger Web Security Academy — https://portswigger.net/web-security
- picoCTF — https://picoctf.org/
- OverTheWire Bandit — https://overthewire.org/wargames/bandit/
- CryptoHack FAQ — https://www.cryptohack.org/faq/
- OWASP Juice Shop — https://owasp.org/projects/juice-shop/
- OWASP WebGoat — https://owasp.org/projects/webgoat/
- MITRE ATT&CK — https://attack.mitre.org/
- OWASP Top 10 2025 — https://owasp.org/projects/top-ten
- OWASP ASVS 5.0 — https://github.com/OWASP/ASVS
- Ghidra — https://github.com/NationalSecurityAgency/ghidra
- NIST SP 800-115 — https://csrc.nist.gov/pubs/sp/800/115/final
- OWASP GenAI Security Project — https://genai.owasp.org/

تمام منابع در ۲۰۲۶-۱۲-۲۵ بررسی شدند. دسترسی ایران برای همه سرویس‌های میزبانی‌شده OPEN است؛ ابزارهای محلی پس از دریافت می‌توانند بدون cloud account اجرا شوند.

**وضعیت:** گزارش پژوهشی تکمیل است. اصلاح دستورالعمل‌ها، لینک‌های فرعی و همگام‌سازی shared diagnostic engine کارهای پیاده‌سازی جداگانه‌اند.
