# ممیزی ایمنی Migration و Rollback همگام‌سازی چنددستگاهی

وضعیت: بررسی ایستا روی کد مخزن؛ هیچ SQL روی Supabase اجرا نشده، هیچ داده‌ای خوانده/تغییر/حذف نشده و Cutover یا Rollback عملیاتی انجام نشده است.

مبنای بررسی: شاخه `main` در commit `5e4a74827c98b70866714befa07b31033653968d`.
این commit در GitHub سه workflow موفق دارد: Holoo CI، Manual accounting and feature tests و Deploy Holoo PWA. این گزارش وضعیت commit دیگری با شناسه کوتاه `25dc990` را تأیید نمی‌کند.

## خلاصه تصمیم

- اجرای rollback خودکار یا اجرای `DROP` برای اشیای migration در وضعیت فعلی ایمن نیست.
- migration اول داده عملیاتی append-only ایجاد می‌کند؛ پاک‌کردن جدول journal یا triggerها می‌تواند شواهد audit و امکان تشخیص تاریخچه ناقص را از بین ببرد.
- migrationهای بعدی چند بار بدنه کامل RPC را جایگزین می‌کنند؛ rollback به نسخه قدیمی‌تر می‌تواند allowlist موجودیت‌ها و منطق merge را عقب ببرد.
- ابتدا باید نسخه پشتیبان قابل بازیابی، schema واقعی و وضعیت migration history از خود Supabase به‌صورت read-only تأیید شوند.
- مسیر پیشنهادی در شرایط خطا، توقف ارسال عملیات جدید و بازگشت کنترل‌شده نسخه کلاینت است؛ نه حذف journal یا پاک‌کردن داده‌های سرور.

## دامنه اشیای تغییرکرده

### `202611180001_multi_device_operation_journal.sql`

این migration:
- جدول `public.holoo_operation_log` را می‌سازد و ستون‌های تغییرات entity/root را تکمیل می‌کند.
- indexهای زمان شرکت و device/sequence ایجاد می‌کند.
- trigger append-only برای جلوگیری از UPDATE/DELETE روی journal می‌سازد.
- trigger ثبت writeهای legacy روی `holoo_sync` نصب می‌کند.
- تابع `holoo_apply_state_operation` و مجوزهای آن را ایجاد می‌کند.
- policyهای SELECT و INSERT برای journal تعریف می‌کند.

**ریسک rollback:** حذف جدول journal، triggerها یا رکوردهای آن، تاریخچه‌ای را که برای اثبات کامل بودن baseline و تشخیص writeهای legacy لازم است از بین می‌برد. این migration نباید با یک down migration مخرب برگردانده شود.

### `202611180002_payroll_fixed_asset_sync_collections.sql`
### `202611180003_guarantees_payable_commitments.sql`
### `202611180004_same_device_sequential_merge.sql`
### `20261119203748_allow_capital_plans_in_sync_merge.sql`

این migrationها بدنه RPC را با `CREATE OR REPLACE FUNCTION` جایگزین می‌کنند و دامنه entityها/قواعد تشخیص تداخل را توسعه می‌دهند.

**ریسک rollback:** بازگرداندن نسخه قدیمی تابع می‌تواند داده‌هایی را که در entityهای جدیدتر ثبت شده‌اند، هنگام merge بعدی پشتیبانی نکند و عملیات همگام‌سازی را به conflict یا خطای unsupported collection ببرد. حذف این تغییرات بدون دانستن نسخه کلاینت‌های نصب‌شده و صف‌های outbox مجاز نیست.

## یافته‌های ایمنی و موانع

| مورد | مشاهده در کد | پیامد | اقدام لازم |
|---|---|---|---|
| نبود down migration مستند و آزموده‌شده | migrationها عمدتاً create/replace هستند | rollback مکانیکی قابل اتکا نیست | runbook مرحله‌ای و forward-fix ترجیح داده شود |
| journal append-only | trigger از UPDATE/DELETE جلوگیری می‌کند | حذف/دستکاری audit ممنوع | حفظ journal در تمام سناریوهای rollback |
| چند نسخه RPC | migrationهای متوالی تابع را جایگزین می‌کنند | rollback تابع ممکن است allowlist را عقب ببرد | تثبیت نسخه RPC و تست قرارداد قبل از تغییر |
| دسترسی `anon` و `authenticated` | تابع SECURITY INVOKER و EXECUTE برای این نقش‌ها دارد | actor/device metadata احراز هویت نیست | این موضوع را مرز امنیتی تلقی نکنید؛ سخت‌سازی Auth/RLS جداگانه لازم است |
| trigger legacy و GUC | trigger با `holoo.operation_rpc = on` از ثبت legacy جلوگیری می‌کند | باید اطمینان حاصل شود این bypass فقط در مسیر کنترل‌شده RPC استفاده می‌شود | تست منفی مستقیم و بررسی مجوزهای واقعی DB |
| وضعیت RLS/policy | مستند پروژه یک policy عمومی permissive برای `holoo_sync` را گزارش می‌کند | خطر دسترسی عمومی بالقوه؛ وضعیت live باید دوباره تأیید شود | تغییر policy فقط در PR امنیتی مستقل و پس از بررسی سازگاری |
| ACK و Restore Barrier | این گزارش کد کامل ACK/Restore را ممیزی نکرده است | ادعای رفع کامل race مجاز نیست | تست‌های interleaving و fault injection مستقل لازم است |

## پیش‌شرط‌های غیرقابل‌چشم‌پوشی پیش از هر Cutover

1. از Supabase یک backup تازه تهیه شود و شناسه/زمان backup و وضعیت موفقیت آن ثبت شود.
2. بازیابی backup در یک پروژه/محیط جداگانه عملاً انجام و کنترل‌های مالی آن مقایسه شود؛ وجود فایل backup به‌تنهایی کافی نیست.
3. از schema واقعی، RLS، policyها، triggerها، function definitions، grants، indexها و migration history خروجی گرفته شود.
4. نسخه هر سه کلاینت، وضعیت outbox، تعداد عملیات pending و آخرین ACK معتبر ثبت شود.
5. قبل و بعد از backfill، تعداد رکوردها، شناسه‌ها، جمع بدهکار/بستانکار، مانده موجودی و پیوند اسناد مالی تطبیق داده شود.
6. آزمون سه دستگاه، retry تکراری، قطع شبکه در مرز ارسال/ACK، restore هم‌زمان، عملیات قدیمی و تعارض یک entity در staging پاس شود.
7. مالک پروژه معیار توقف و شخص مجاز به تأیید Cutover را مشخص کند.

## Runbook پیشنهادی برای Rollback کنترل‌شده

این runbook فقط طرح اجرایی است و در این PR اجرا نمی‌شود.

1. **Freeze:** فعال‌سازی عملیات نوشتن جدید/ارسال outbox متوقف شود؛ صف‌های محلی پاک نشوند.
2. **ثبت وضعیت:** head commit کلاینت‌ها، تعداد pending، شناسه آخرین operation و آخرین snapshot سرور ثبت شود.
3. **تصمیم درباره کلاینت:** فقط در صورت سازگاری پروتکل، کلاینت به نسخه قبلی برگردد. نسخه قبلی نباید بدون اثبات سازگاری، snapshot کامل legacy را روی داده جدید بنویسد.
4. **حفظ سرور:** جدول journal، رکوردهای audit، triggerها و migration history حذف نشوند.
5. **بازیابی داده فقط در محیط جدا:** backup به پروژه بازیابی مستقل restore شود؛ ابتدا کنترل‌های حسابداری و تعدادها مقایسه شوند.
6. **تعیین مسیر بازگشت:** اگر snapshot قدیمی باید برگردد، این کار فقط با تأیید صریح مالک، توقف همه نویسنده‌ها، snapshot فعلی جداگانه و گزارش اختلاف انجام شود. این مرحله خارج از محدوده این PR است.
7. **Reconcile:** عملیات pending با operation_id اصلی، به‌صورت idempotent بررسی شوند؛ هیچ صفی با حدس پاک یا ACK نشود.
8. **Resume:** پس از پاس شدن کنترل‌ها، نوشتن مرحله‌ای از سر گرفته و نتیجه ثبت شود.

## آزمون‌های لازم در staging

- اجرای migrationها از صفر روی دیتابیس خالی و روی کپی schema نزدیک به production.
- اجرای مجدد migrationهای طراحی‌شده برای idempotency؛ تأیید رفتار `IF NOT EXISTS` و `CREATE OR REPLACE`.
- خطا پس از تغییر snapshot و پیش از insert در journal: تراکنش باید هر دو را rollback کند.
- ارسال مجدد operation_id با همان device و با payload متفاوت: رفتار باید صریح و امن باشد.
- تلاش UPDATE/DELETE روی journal: باید رد شود.
- write مستقیم legacy: باید wildcard audit ثبت کند.
- تلاش برای جعل GUC و فراخوانی مستقیم RPC با نقش‌های واقعی: باید در سطح دسترسی و audit بررسی شود.
- rollback کلاینت با journal حفظ‌شده و outbox pending: هیچ operation نباید بی‌صدا حذف یا دوباره اعمال شود.
- بازیابی backup در پروژه جداگانه و اجرای reconciliation مالی.

## معیار خروج

مرحله Migration/Rollback فقط وقتی آماده تأیید است که:
- backup بازیابی‌شده و کنترل مالی آن مستند باشد؛
- schema و grants زنده با migrationها تطبیق داده شده باشد؛
- تست‌های staging بالا پاس شده باشند؛
- برنامه بازگشت کلاینت با وضعیت outbox سازگار باشد؛
- هیچ مرحله‌ای نیازمند حذف journal یا پاک‌کردن داده مالی نباشد.

تا تحقق این معیارها، وضعیت صحیح **NO-GO برای Cutover و NO-GO برای rollback مخرب** است.
