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


## یافته تکمیلی پس از بررسی تست‌ها و مجوزهای SQL

### پوشش تست فعلی چه چیزی را ثابت می‌کند و چه چیزی را ثابت نمی‌کند؟

در شاخه `main` تست‌های زیر وجود دارند: `multi-device-concurrency.test.js`, `multi-device-rpc-contract.test.js`, `operation-journal-failure.test.js`, `three-device-concurrent-conflicts.test.js`, `three-device-restart-recovery.test.js` و `three-device-sync-scenarios.test.js`.

این تست‌ها عمدتاً قراردادهای منبع (source-contract) و مدل‌های مصنوعی/in-memory را بررسی می‌کنند. برای مثال سناریوی سه‌دستگاهی از مدل جاوااسکریپت و fake RPC استفاده می‌کند و به PostgreSQL یا Supabase وصل نمی‌شود. بنابراین وجود PASS برای این تست‌ها، صحت تراکنش‌های واقعی SQL، رفتار قفل‌گذاری هم‌زمان، RLS زنده، قطع اتصال در میانه تراکنش یا بازیابی واقعی backup را اثبات نمی‌کند. این تفکیک باید در معیار پذیرش مرحله حفظ شود.

### مانع امنیتی مهم در migration اولیه

بازبینی مستقیم `202611180001_multi_device_operation_journal.sql` نشان می‌دهد:

- به نقش‌های `anon` و `authenticated` مجوز `SELECT, INSERT` روی `holoo_operation_log` داده شده است.
- policy خواندن برای هر دو نقش با `USING (true)` تعریف شده است.
- policy درج برای هر دو نقش با `WITH CHECK (true)` تعریف شده است.
- RPC با `SECURITY INVOKER` اجرا می‌شود و برای همین نقش‌ها مجوز `EXECUTE` دارد.

در نتیجه، در سطح تعریف‌شده در migration، دسترسی به journal به شرکت/مالک رکورد محدود نشده است. هر client دارای کلید عمومی و نقش مجاز می‌تواند از نظر policy رکوردهای journal را بخواند و درج کند؛ این امر هم محرمانگی metadata را تهدید می‌کند و هم امکان درج رکوردهای ساختگی برای آلوده‌کردن تاریخچه‌ای را ایجاد می‌کند که merge به آن اعتماد می‌کند. actor و device_id نیز در کد صرفاً برچسب عملیاتی هستند، نه هویت احراز‌شده.

**تصمیم امنیتی: BLOCKER برای Cutover.** پیش از هر rollout باید مدل هویت شرکت/دستگاه، محدودسازی tenant، سیاست SELECT و INSERT و مجوز RPC بازطراحی و در یک PR مستقل بررسی شود. تغییر policy در این ممیزی انجام نشده است؛ زیرا بدون شناخت قرارداد کلاینت‌ها و داده زنده ممکن است دسترسی معتبر را قطع کند.

### تست‌های الزامی جدید

- اجرای migrationها روی PostgreSQL/Supabase آزمایشی واقعی، نه صرفاً بررسی رشته‌های SQL.
- تست نقش `anon` و `authenticated` برای خواندن و درج journal متعلق به شرکت دیگر؛ انتظار باید deny باشد.
- تست درج journal جعلی با operation_id، device_id، actor و timestamp دستکاری‌شده؛ انتظار باید deny یا ثبت‌شدن فقط از مسیر قابل‌اعتماد باشد.
- تست اجرای مستقیم RPC بدون هویت معتبر و با شناسه شرکت/رکورد دیگر.
- تست هم‌زمانی واقعی دو تراکنش روی یک رکورد و بررسی atomicity بین snapshot و journal.
- تست Restore/ACK با interleaving کنترل‌شده و fault injection در مرزهای قبل/بعد از ACK.

تا رفع blocker امنیتی و اجرای این تست‌ها، وضعیت همچنان **NO-GO برای Cutover** است؛ حتی اگر تست‌های فعلی جاوااسکریپت موفق باشند.


## ممیزی read-only اتصال Supabase در 2026-11-29

### تعیین پروژه

از بین پروژه‌های قابل مشاهده، پروژه `Holoo pro` با شناسه مرجع `qsdlthvnfmjbodtdkbqc` دارای جدول‌های `public.holoo_sync` و `public.holoo_operation_log` و تاریخچه Migration منطبق با این مسیر است؛ از جمله `20261118075529 multi_device_operation_journal` و چهار Migration تکمیلی ثبت‌شده تا `20261119203748`. این پروژه به‌عنوان هدف ممیزی read-only این سند انتخاب شد. پروژه جداگانه `Billion` ساختار و تاریخچه متفاوتی دارد و در این ممیزی هدف تغییر قرار نگرفت.

### وضعیت مشاهده‌شده در پروژه Holoo pro

- پروژه در وضعیت `ACTIVE_HEALTHY` و PostgreSQL 17.12 است.
- جدول `holoo_sync` فعال است، RLS آن روشن است و شمارش تقریبی متادیتای جدول 1 ردیف را نشان می‌دهد.
- جدول `holoo_operation_log` فعال است، RLS آن روشن است و شمارش تقریبی متادیتای جدول 62 ردیف را نشان می‌دهد.
- هیچ مقدار حسابداری یا payload رکوردها خوانده نشد؛ این ممیزی فقط metadata، policy، grant، function definition و migration history را خوانده است.

### یافته بحرانی تأییدشده در دیتابیس زنده

**1. `holoo_sync` عملاً برای نقش عمومی باز است.**

Policy زنده با نام `Allow public access` برای `PUBLIC` و command برابر `ALL` دارای `USING (true)` و `WITH CHECK (true)` است. علاوه بر آن، نقش‌های `anon` و `authenticated` روی جدول مجوزهای `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES` و `TRIGGER` دارند. بنابراین روشن بودن RLS به‌تنهایی محافظت ایجاد نکرده؛ policy فعلی تمام ردیف‌ها و عملیات را مجاز می‌کند. این یک ریسک بحرانی محرمانگی و یکپارچگی برای snapshot اصلی است.

**2. `holoo_operation_log` برای نقش‌های عمومی قابل خواندن و درج است.**

Policyهای زنده `holoo_operation_log_client_select` و `holoo_operation_log_client_insert` به `anon` و `authenticated` تعلق دارند؛ شرط SELECT برابر `true` و شرط INSERT نیز `true` است. این یعنی metadata و تاریخچه عملیات برای نقش عمومی قابل خواندن است و درج رویدادهای غیرقابل‌اعتماد از این نقش‌ها ممکن است. Trigger append-only مانع UPDATE/DELETE عادی می‌شود، اما به‌تنهایی جلوی INSERT جعلی را نمی‌گیرد.

**3. RPC اصلی از نوع SECURITY INVOKER است، اما همچنان برای anon و authenticated قابل اجراست.**

تابع `holoo_apply_state_operation` با `SECURITY INVOKER` تعریف شده و ACL فعلی EXECUTE را برای `anon` و `authenticated` نگه می‌دارد. این تابع در محیطی اجرا می‌شود که policy و grantهای بالا اجازه دسترسی عمومی می‌دهند؛ بنابراین صرف INVOKER بودن، مجوزدهی نامحدود جدول‌ها را اصلاح نمی‌کند.

**4. دو هشدار دیگر Security Advisor نیازمند بازبینی‌اند.**

- `holoo_is_active_member(uuid)` یک تابع `SECURITY DEFINER` است و در ACL فعلی برای `anon` و `authenticated` قابل اجراست. بدنه آن membership را با `auth.uid()` و `active = true` بررسی می‌کند؛ این شرط مفید است، اما باید روشن شود چرا اجرای anon مجاز است و آیا تمام callerها واقعاً به این endpoint نیاز دارند.
- `rls_auto_enable()` نیز در ACL فعلی EXECUTE عمومی دارد و `SECURITY DEFINER` است. این تابع از نوع event trigger است و نباید به‌عنوان endpoint عمومی برنامه در نظر گرفته شود؛ مجوزهای آن باید حداقلی شوند و event-trigger وابسته حفظ شود.

Security Advisor همچنین هشدارهایی درباره توابع SECURITY DEFINER در زیرسامانه `billion_*`، سیاست‌های anonymous access و غیرفعال بودن Leaked Password Protection گزارش می‌کند. این موارد در محدوده اصلاح مستقیم این PR نیستند و باید جداگانه triage شوند.

### تصمیم و محدوده اصلاح

**NO-GO برای Cutover و NO-GO برای اجرای اصلاح روی پروژه زنده تا زمان تأیید مدل احراز هویت و سازگاری کلاینت‌ها.**

محدودسازی مستقیم دسترسی `anon` به `holoo_sync` یا `holoo_operation_log` می‌تواند نسخه فعلی کلاینت را از sync خارج کند؛ در مقابل، نگه‌داشتن policy عمومی، داده و تاریخچه را در معرض تغییر/خواندن عمومی قرار می‌دهد. پیش از انتخاب سیاست نهایی باید از روی کد کلاینت و deployment config مشخص شود که آیا برنامه از Supabase Auth session استفاده می‌کند، یا عمداً به anon key و دسترسی بدون ورود متکی است؛ همچنین باید مسیر read/write قدیمی و RPC جدید فهرست شود.

اصلاح پیشنهادی به‌صورت مرحله‌ای:

1. طراحی مسیر سازگار: احراز هویت کاربر/دستگاه و اتصال آن به عضویت شرکت؛ از actor/device_id ارسالی کلاینت به‌تنهایی به‌عنوان هویت قابل اعتماد استفاده نشود.
2. انتقال دسترسی‌های لازم به RPCهای محدود و اعتبارسنجی‌شده؛ دسترسی مستقیم جدول به نقش‌های عمومی فقط در صورت نیاز دقیق و با policy مالکیت/شرکت حفظ شود.
3. برای `holoo_operation_log` درج مستقیم عمومی حذف شود و ثبت رویداد فقط در همان تراکنش RPC مورد اعتماد انجام شود؛ خواندن تاریخچه نیز بر اساس شرکت/عضویت محدود گردد.
4. برای `holoo_sync` policy عمومی ALL حذف شود، اما فقط پس از آماده‌شدن مسیر جایگزین کلاینت و آزمون سازگاری نسخه‌های فعلی.
5. مجوز EXECUTE توابع SECURITY DEFINER غیرضروری از `anon` و `PUBLIC` سلب شود؛ توابع موردنیاز فقط برای نقش و caller ضروری باقی بمانند.
6. در محیط آزمایشی، تست منفی با anon، تست دسترسی cross-company، تست عضویت معتبر، تست legacy client، و تست RPC برای operation replay/conflict اجرا شود.

### محدودیت تأیید

این مرحله فقط metadata و تعریف‌های امنیتی زنده را خواند. هیچ policy، grant، function، table، row یا migration تغییر نکرد. هیچ تست write-path، تست API با anon token، تست حساب کاربری واقعی یا تست چنددستگاهی اجرا نشد. نتیجه قطعی این ممیزی وجود misconfiguration در policy/grant است؛ اما اثر دقیق اصلاح روی نسخه فعلی کلاینت هنوز با تست سازگاری تعیین نشده است.
