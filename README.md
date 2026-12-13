<p align="center"><img src="assets/mghal-digital-automation-cover.svg" alt="M.GH.AL Digital Automation — project cover" width="100%"/></p>

![Source](https://img.shields.io/badge/source-Postiz%20%2F%20GitRoomHQ-0B1220?style=flat-square) ![License](https://img.shields.io/badge/license-AGPL--3.0-D4AF37?style=flat-square) ![Status](https://img.shields.io/badge/status-upstream%20snapshot%20%2F%20restructuring%20planned-0B1220?style=flat-square)

[العربية](#العربية) · [English](#english)

> **Project direction:** I am developing M.GH.AL Digital Automation within the M.GH.AL Technology Ecosystem. The current repository uses the Postiz open-source foundation; my planned work is to restructure and customize this foundation around the project's intended content-management and publishing workflows. I preserve the upstream history, source notices and AGPL-3.0 obligations as part of the technical record.

---

## العربية

### 1. هوية المشروع

- **الاسم ضمن منظومة M.GH.AL:** M.GH.AL Digital Automation
- **الأصل البرمجي الحالي:** Postiz
- **المالك الإداري لهذا المستودع:** حساب M.GH.AL GitHub
- **المصدر الأصلي:** [GitroomHQ / postiz-app](https://github.com/gitroomhq/postiz-app)
- **الترخيص الموجود في جذر المستودع:** GNU AGPL v3.0
- **الحالة:** قاعدة Postiz مفتوحة المصدر ضمن مشروع M.GH.AL Digital Automation؛ أدرجت إعادة الهيكلة والتخصيص ضمن خطة التطوير القادمة.
- **الانتماء:** Part of the M.GH.AL Ecosystem

### 2. نظرة عامة والخلفية

يرتبط هذا المستودع بمشروع Postiz لإدارة المحتوى والحسابات الاجتماعية وجدولة المنشورات والأتمتة والتحليلات. فحص GitHub يثبت أن المستودع الحالي **ليس موسوماً كـ Fork** في بيانات GitHub (`fork: false`)، لكنه يحمل تاريخ المصدر الأصلي: رأس فرع `main` في المستودع المحلي هو commit `207eee0dae442a642844c1de9bd7a1574d17c95e`، وهو commit موجود في المستودع الأصلي نفسه.

أعتمد في المرحلة الحالية على قاعدة Postiz مفتوحة المصدر، وأخطط لإعادة هيكلتها وتخصيصها تدريجياً لتصبح أساس M.GH.AL Digital Automation. أحتفظ بتاريخ المصدر وإشعاراته ومتطلبات AGPL-3.0 في التوثيق، وأميز بين وظائف القاعدة الحالية والعمل الذي سأضيفه ضمن مراحل التطوير.

### 3. المشكلة والأهداف

الرؤية المستقبلية هي بناء منتج أتمتة رقمية مستقل ضمن منظومة M.GH.AL، يستفيد من دراسة التجربة الحالية، ثم يفصل تدريجياً المكونات المستقلة عن المكونات الموروثة، مع احترام التراخيص وحقوق المؤلفين.

الأهداف الحالية للتوثيق:
- إظهار الأصل البرمجي بوضوح.
- الحفاظ على إشعارات حقوق النشر والترخيص.
- منع الخلط بين وظائف Postiz الموجودة في المصدر وبين وظائف طورها M.GH.AL.
- وضع خطة تحول تدريجية قابلة للتدقيق القانوني والتقني.

### 4. المستخدمون المستهدفون

المستخدمون المستهدفون مستقبلاً هم الأفراد والفرق التي تحتاج إلى إدارة تدفقات المحتوى والتكاملات والأتمتة. هذا توصيف للرؤية المستهدفة، وليس إعلاناً عن منتج M.GH.AL مستقل متاح حالياً.

### 5. الميزات المثبتة في شجرة المصدر

تحتوي شجرة المصدر على تطبيق واجهة Next.js، وخدمات NestJS، ومخطط Prisma/PostgreSQL، ومكونات تكامل اجتماعي، وأدوات/تطبيقات مساعدة، وامتداد متصفح. كما تحتوي ملفات المصدر على وحدات مرتبطة بالمحتوى والمنشورات والوسائط والتحليلات والمصادقة والاشتراكات والـ webhooks وواجهات API.

**التصنيف:** Source Present — Inherited from Postiz — Runtime Not Independently Verified.

لا يعني وجود controller أو provider أو schema أن الميزة تعمل في نشر M.GH.AL أو أنها خضعت لاختبارات مستقلة في هذه الدفعة. لم يتم تشغيل التطبيق أو إجراء اختبارات البناء والتكامل ضمن هذا التغيير التوثيقي.

### 6. المعمارية الحالية

المستودع Monorepo باستخدام pnpm workspaces. الملفات التي تمت مراجعتها تثبت المكونات التالية:

- `apps/frontend`: واجهة Next.js.
- `apps/backend`: API وخدمات NestJS.
- `apps/orchestrator`: خدمة تنسيق مستقلة ضمن شجرة المصدر.
- `apps/commands`: تطبيق أوامر ومهام.
- `apps/extension`: امتداد متصفح.
- `libraries/nestjs-libraries`: مكتبات مشتركة، ومنها Prisma schema وRedis وintegrations.
- `libraries/react-shared-libraries`: مكونات React مشتركة.
- PostgreSQL عبر Prisma، وRedis، وTemporal ضمن الاعتماديات وإعدادات التشغيل الموجودة.

![Postiz inherited source architecture](docs/diagrams/inherited-architecture.svg)

هذا المخطط يصف خريطة المكونات الظاهرة في المستودع، ولا يثبت أن كل خدمة قد شُغّلت أو تم نشرها بنجاح.

### 7. المكدس التقني

- Node.js: root `package.json` declares `22.23.4`; the inspected CI job uses `22.12.0`, while the legacy Volta field still says `20.17.0`. Align these before a reproducible release.
- pnpm: `10.6.1`
- TypeScript
- Next.js / React للواجهة
- NestJS لخدمات الخلفية
- Prisma ORM وPostgreSQL
- Redis
- Temporal
- Jest وJest JUnit reporting
- Docker Compose وRailway configuration موجودان في المستودع

إصدار المشروع المسجل في `version.txt` عند المراجعة: `v1.47.0`، بينما `package.json` الجذري يعلن `1.0.0`. يجب توحيد مصدر الإصدار قبل إصدار نسخة M.GH.AL. هذا رقم ملف المصدر المحلي، وليس ادعاءً بأنه أحدث إصدار upstream.

### 8. قاعدة البيانات والبيانات

مخطط Prisma موجود في `libraries/nestjs-libraries/src/database/prisma/schema.prisma` ويستخدم PostgreSQL. يتضمن كيانات مثل Organization وUser وUserOrganization وPost وغيرها. وجود المخطط لا يثبت اتصال قاعدة بيانات تشغيلية أو تطبيق migrations على بيئة نشر.

### 9. الأمن والتكاملات

تتضمن شجرة المصدر وحدات للمصادقة والصلاحيات وOAuth والتكاملات الاجتماعية وwebhooks ورفع الملفات. لم يتم تنفيذ مراجعة أمنية شاملة لكل endpoint أو provider أو إعداد نشر في هذه الدفعة. لا تضع أسراراً حقيقية في ملفات البيئة أو المستودع، ولا تشغّل ملفات Docker أو أوامر Prisma التي قد تعدل بيانات مشتركة ضمن مراجعة التوثيق.

### 10. الاختبارات والتحقق

يوجد إعداد Jest في الجذر، وملف `reports/junit.xml`، وإعدادات CI متعددة. لم يتم تشغيل `pnpm install` أو `pnpm test` أو build في هذه الدفعة، لذلك لا توجد نتيجة اختبار جديدة يمكن نسبها إلى هذا التغيير.

### 11. حالة التشغيل والنشر

- لا يوجد عنوان إنتاج خاص بنسخة M.GH.AL تم التحقق منه في هذه المراجعة.
- ملفات Docker Compose وRailway تمثل إعدادات موجودة في المصدر؛ لا تثبت أن بيئة M.GH.AL تعمل حالياً.
- الفرع الافتراضي المعرّف في إعدادات GitHub للمستودع هو `dependabot/npm_and_yarn/npm_and_yarn-0b6ad11b3f` وليس `main`. لم يتم تغيير إعدادات المستودع ضمن هذه الدفعة.
- فرع `main` المحلي يحمل snapshot من upstream عند commit `207eee0` بتاريخ 2026-11-02، بينما رأس upstream الحالي الذي تمت مراجعته بتاريخ 2026-12-10 هو `630f52f`. هذا يعني أن المصدر المحلي ليس أحدث حالة upstream.

### 12. الملكية الفكرية والترخيص

**الترخيص الأساسي الموجود في الجذر: GNU Affero General Public License v3.0 (AGPL-3.0).**

لا تمنح إعادة تسمية المشروع أو تغيير الواجهة أو ترتيب الملفات M.GH.AL ملكية حصرية لكود Postiz. الاستخدام التجاري مسموح من حيث المبدأ بموجب AGPL، لكنه لا يلغي شروط الترخيص.

عند توزيع نسخة مشتقة أو تعديلها:
- يجب الحفاظ على إشعارات حقوق النشر والترخيص والإشعارات القانونية ذات الصلة.
- يجب توضيح التعديلات وتاريخها وفق متطلبات AGPL عند انطباقها.
- يجب توفير Corresponding Source وفق شروط الترخيص عند نقل/توزيع العمل المشمول.
- المادة 13 تتطلب إتاحة مصدر النسخة المعدلة للمستخدمين الذين يتفاعلون معها عن بُعد عبر الشبكة، إذا كانت النسخة المعدلة تدعم ذلك.
- لا يجوز فرض قيود إضافية تمنع المستفيدين من ممارسة الحقوق التي يمنحها AGPL.

**ملاحظة تستلزم مراجعة قانونية:** ملفات `apps/backend/package.json`, `apps/frontend/package.json`, `apps/orchestrator/package.json`, و`apps/commands/package.json` تحتوي بيانات `license: ISC`، بينما ملف LICENSE الجذري وبيانات المستودع يحددان AGPL-3.0. هذه البيانات غير متسقة ويجب تحليل نطاق كل حزمة ومصدرها قبل أي إصدار أو إعادة ترخيص. لا نعتبر حقل package.json وحده دليلاً كافياً على إمكانية فصل الحقوق.

كما توجد ملفات `CCLA.md` و`ICLA.md` الأصلية المرتبطة باتفاقيات مساهمي GitroomHQ. وجودها في المستودع لا يثبت أن صاحب هذا الحساب وقّعها أو نقل حقوق أي مساهمة.

### 13. Original Project & Open-Source Acknowledgment

- **Original project:** Postiz
- **Original repository:** [https://github.com/gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)
- **Original organization / maintainers:** [GitroomHQ](https://github.com/gitroomhq) and the upstream contributor community.
- **Contributor attribution:** upstream history includes commits authored by Gilad Resisi; this is not an exhaustive author list.
- **Original license:** [GNU AGPL v3.0](https://github.com/gitroomhq/postiz-app/blob/main/LICENSE)
- **Local source snapshot:** commit `207eee0dae442a642844c1de9bd7a1574d17c95e` (2026-11-02).
- **Current upstream head checked:** `630f52f10510a713390281c2767f8bc776834000` (2026-12-10).
- **Original upstream documentation:** [Postiz docs](https://docs.postiz.com/).
- **Modification history:** no independently developed M.GH.AL application modules were verified in the inspected `main` snapshot. Dependabot branch changes are dependency maintenance, not proof of original M.GH.AL product modules.
- **Third-party notices:** preserve `LICENSE`, `CCLA.md`, `ICLA.md`, existing source headers, submodule notices, and all dependency license notices. A complete transitive dependency license inventory has not yet been generated.

### 14. M.GH.AL Digital Automation — Independent Product Evolution

هذه خطة مستقبلية فقط؛ لم تتم إعادة كتابة الكود أو تغيير المعمارية في هذه الدفعة.

1. جرد الملفات والمكونات الموروثة من Postiz وربطها بمصدرها.
2. تدقيق التبعيات والتراخيص وملفات contributor agreements.
3. تعريف حدود النطاق بين المصدر الموروث والمكونات الجديدة.
4. تصميم معمارية منتج M.GH.AL المستهدف دون نسخ مكونات محمية خارج نطاق الترخيص.
5. بناء وحدات مستقلة جديدة على مراحل مع سجل منشأ ومراجعة حقوق.
6. توثيق عقود API ونماذج البيانات والتكاملات.
7. إضافة اختبارات مستقلة ومراجعة أمن وأداء.
8. إعداد استراتيجية إصدار وتوزيع متوافقة مع AGPL والمكونات الأخرى.
9. تقييم نموذج تجاري لا يدّعي ملكية حصرية للأجزاء المشتقة.

### 15. استراتيجية الملكية والترخيص

يجب تصنيف كل وحدة مستقبلية إلى:
- Original Open-Source Components.
- Modified Upstream Components.
- Independently Developed Components.
- New Original Modules.
- Third-Party Dependencies.

لا يصدر أي إعلان عن ترخيص تجاري حصري للكود المشتق من AGPL. لا يمكن فصل مكون أو ترخيصه بشكل مستقل لمجرد وضعه في مجلد منفصل؛ يلزم تقييم الاستقلال التقني والقانوني وحدود العمل المشتق، مع مراجعة محامٍ مختص بالملكية الفكرية والبرمجيات مفتوحة المصدر قبل إطلاق نموذج تجاري.

### 16. خارطة الطريق

المراحل والاعتماديات ومعايير القبول وتقديرات الجهد في [خطة التطور المستقل](docs/PRODUCT-EVOLUTION-ROADMAP.md). لا توجد تواريخ تسليم معتمدة مثبتة؛ جميع Target Dates مسجلة `TBD — Awaiting Owner Confirmation`.

### 17. التثبيت والإعداد والتطوير

لا تعتمد هذه الوثيقة كدليل تشغيل إنتاجي. ابدأ من [دليل Postiz الأصلي](https://docs.postiz.com/) وراجع `.env.example` وملفات Docker في نسخة محلية معزولة. لا تشغّل أوامر `prisma db push` أو `prisma-reset` على أي قاعدة مشتركة أو إنتاجية. لم يتم إجراء تثبيت أو تشغيل أو تعديل بيانات ضمن هذه الدفعة.

### 18. الصور والرسومات

- غلاف تعريف M.GH.AL: [assets/mghal-digital-automation-cover.svg](assets/mghal-digital-automation-cover.svg)
- خريطة المعمارية الموروثة: [docs/diagrams/inherited-architecture.svg](docs/diagrams/inherited-architecture.svg)
- لقطات Postiz الموجودة في المستودع محفوظة كما هي داخل `.github/assets/`. هذه صور للمصدر الأصلي وليست لواجهة منتج M.GH.AL مستقلة.

### 19. روابط المشروع والمطور

- [M.GH.AL Digital Automation repository](https://github.com/mghalaosimi-web/mghal-digital-automation)
- [Related: M.GH.AL Digital OS](https://github.com/mghalaosimi-web/mghal-digital-os)
- [Related: M.GH.AL Content Studio](https://github.com/mghalaosimi-web/mghal-content-os)
- [Original Postiz repository](https://github.com/gitroomhq/postiz-app)
- [M.GH.AL GitHub](https://github.com/mghalaosimi-web)
- [Official Portfolio](https://mghalaosimi-web.vercel.app)
- [LinkedIn](https://www.linkedin.com/in/mohammed-alaosimi-038155443/)
- [ORCID](https://orcid.org/0009-0000-6007-3170)
- [Credly](https://www.credly.com/users/mohammed-ghaleb-al-aosimi)

---

## English

### 1. Project Identity

- **M.GH.AL ecosystem name:** M.GH.AL Digital Automation
- **Current software origin:** Postiz
- **Repository owner:** M.GH.AL GitHub account
- **Original source:** [GitroomHQ / postiz-app](https://github.com/gitroomhq/postiz-app)
- **Root repository license:** GNU AGPL v3.0
- **Status:** inherited open-source source snapshot; independent restructuring is planned, not implemented.
- **Ecosystem:** Part of the M.GH.AL Ecosystem

### 2. Overview and Background

This repository is connected to Postiz, an open-source social content management and scheduling platform. GitHub repository metadata reports `fork: false`, but the source lineage is directly evidenced: the local `main` head is commit `207eee0dae442a642844c1de9bd7a1574d17c95e`, which also exists in the original upstream repository.

I am using the current Postiz source foundation as the starting point for M.GH.AL Digital Automation. The repository retains its upstream history and license notices; the planned M.GH.AL restructuring and customization will be documented as that work progresses.

### 3. Problem and Objectives

The future direction is to evolve toward an independent digital automation product under the M.GH.AL ecosystem, using the current codebase as a subject for technical study while gradually separating original modules from inherited components and preserving all applicable licenses and author rights.

This documentation establishes provenance, prevents inherited Postiz capabilities from being presented as M.GH.AL-authored features, and defines a staged, reviewable evolution path.

### 4. Target Users

The future product direction targets individuals and teams managing content workflows, integrations, and automation. This is a future target-market description, not a claim that an independent M.GH.AL product is currently available.

### 5. Source-Present Capabilities

The repository tree contains a Next.js frontend, NestJS services, Prisma/PostgreSQL schema, social integration modules, helper applications, and a browser extension. Source areas include posts/content, media, analytics, authentication, subscriptions, webhooks, and API surfaces.

**Current project stage:** Postiz open-source foundation — M.GH.AL restructuring planned — runtime not independently verified.

The presence of a controller, provider, or schema does not prove that a feature is working in an M.GH.AL deployment or independently tested in this documentation batch. No application build, installation, or integration suite was run for this documentation-only change.

### 6. Current Architecture

The codebase is a pnpm-workspaces monorepo. Inspected source manifests and paths identify:

- `apps/frontend`: Next.js frontend.
- `apps/backend`: NestJS API and services.
- `apps/orchestrator`: orchestration application.
- `apps/commands`: command/task application.
- `apps/extension`: browser extension.
- `libraries/nestjs-libraries`: shared backend libraries, including Prisma schema, Redis, and integrations.
- `libraries/react-shared-libraries`: shared React components.
- PostgreSQL via Prisma, Redis, and Temporal dependencies/configuration.

![Inherited Postiz source architecture](docs/diagrams/inherited-architecture.svg)

This is a source-level component map, not proof that every service has been deployed or successfully operated.

### 7. Technology Stack

- Node.js `22.23.4` as declared in the root package manifest; CI uses `22.12.0`, while the legacy Volta field lists `20.17.0`. Align these values before release.
- pnpm `10.6.1`
- TypeScript
- Next.js / React
- NestJS
- Prisma ORM and PostgreSQL
- Redis
- Temporal
- Jest and JUnit reporting
- Docker Compose and Railway configuration are present

The local `version.txt` contains `v1.47.0`, while the root `package.json` declares `1.0.0`. Align the release-version source before issuing an M.GH.AL release. This is the local source marker, not a claim that the snapshot is the latest upstream release.

### 8. Database Design

The Prisma schema is located at `libraries/nestjs-libraries/src/database/prisma/schema.prisma` and targets PostgreSQL. It includes models such as Organization, User, UserOrganization, and Post. A schema file does not prove a live database connection or successful migrations in a deployment.

### 9. Security and Integrations

The source tree includes authentication, permission, OAuth, social integration, webhook, and upload modules. This documentation batch did not perform a comprehensive security audit of every endpoint, provider, or deployment configuration. Do not commit real secrets or run database-changing Docker/Prisma commands against shared environments.

### 10. Testing and Verification

The root includes Jest configuration and JUnit reporting artifacts, along with multiple CI workflows. No `pnpm install`, `pnpm test`, or build command was run in this documentation batch; therefore no new test result is claimed.

### 11. Operational and Deployment Status

- No M.GH.AL production URL was verified during this review.
- Docker Compose and Railway files are source configuration, not proof of a running M.GH.AL environment.
- GitHub currently designates `dependabot/npm_and_yarn/npm_and_yarn-0b6ad11b3f` as the repository default branch, not `main`. Repository settings were not changed.
- Local `main` is an upstream snapshot at commit `207eee0` from 2026-11-02; the upstream head checked on 2026-12-10 is `630f52f`. The local source is not the latest upstream state.

### 12. Intellectual Property and Licensing

**The root license file is GNU Affero General Public License v3.0 (AGPL-3.0).**

Renaming the project, changing the UI, or rearranging files does not grant M.GH.AL exclusive ownership of Postiz code. AGPL permits commercial use, but commercial activity does not remove the license conditions.

For covered modified versions:
- Preserve copyright, license, and applicable legal notices.
- Prominently identify modifications and their dates where required.
- Provide Corresponding Source under the applicable AGPL conditions when conveying covered work.
- Section 13 requires an opportunity to obtain the Corresponding Source for a modified version interacting with users remotely over a network, when that version supports such interaction.
- Do not impose further restrictions that prevent recipients from exercising AGPL rights.

**Legal review required:** `apps/backend/package.json`, `apps/frontend/package.json`, `apps/orchestrator/package.json`, and `apps/commands/package.json` contain `license: ISC` metadata, while the root LICENSE and repository metadata identify AGPL-3.0. This inconsistency requires package-by-package provenance and licensing analysis before any release or relicensing. A package.json field alone is not sufficient evidence that a component can be separated and relicensed.

The repository also contains upstream `CCLA.md` and `ICLA.md` contributor agreement documents. Their presence does not prove that this account owner signed them or assigned rights in any contribution.

### 13. Original Project & Open-Source Acknowledgment

- **Original project:** Postiz
- **Original repository:** [https://github.com/gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)
- **Original organization / maintainers:** [GitRoomHQ](https://github.com/gitroomhq) and the upstream contributor community.
- **Contributor attribution:** upstream history includes commits authored by Gilad Resisi; this is not an exhaustive author list.
- **Original license:** [GNU AGPL v3.0](https://github.com/gitroomhq/postiz-app/blob/main/LICENSE)
- **Local source snapshot:** commit `207eee0dae442a642844c1de9bd7a1574d17c95e` (2026-11-02).
- **Upstream head checked:** `630f52f10510a713390281c2767f8bc776834000` (2026-12-10).
- **Upstream documentation:** [Postiz docs](https://docs.postiz.com/).
- **Modification history:** no independently developed M.GH.AL application modules were verified in the inspected `main` snapshot. Dependabot dependency updates are maintenance changes, not evidence of original M.GH.AL product modules.
- **Third-party notices:** preserve `LICENSE`, `CCLA.md`, `ICLA.md`, source headers, submodule notices, and dependency notices. A complete transitive dependency-license inventory has not yet been generated.

### 14. M.GH.AL Digital Automation — Independent Product Evolution

This is a future plan only. No source rewrite or architecture change was performed in this batch.

1. Inventory inherited files and components and map them to upstream provenance.
2. Audit dependencies, licenses, and contributor agreements.
3. Define boundaries between inherited source and new original components.
4. Design the target M.GH.AL product architecture without copying protected components outside license scope.
5. Develop new independent modules incrementally with provenance and rights records.
6. Document API contracts, data models, and integration boundaries.
7. Add independent tests and security/performance reviews.
8. Establish a release and distribution strategy compatible with AGPL and all other component licenses.
9. Evaluate a commercial model that does not claim exclusive ownership of AGPL-derived code.

### 15. Ownership and Licensing Strategy

Every future component must be classified as one of:
- Original Open-Source Components.
- Modified Upstream Components.
- Independently Developed Components.
- New Original Modules.
- Third-Party Dependencies.

Do not announce an exclusive commercial license for AGPL-derived code. A module does not become separately licensable merely because it is placed in a separate folder. Technical independence, derivative-work boundaries, and rights ownership require a qualified open-source/IP legal review before a commercial launch.

### 16. Roadmap

Phases, dependencies, acceptance criteria, effort estimates, and target-date policy are in [Product Evolution Roadmap](docs/PRODUCT-EVOLUTION-ROADMAP.md). No approved delivery dates were verified; all target dates are `TBD — Awaiting Owner Confirmation`.

### 17. Installation, Configuration, and Development

This document is not a production deployment guide. Start with [official Postiz documentation](https://docs.postiz.com/) and inspect `.env.example` and Docker files in an isolated local environment. Never run `prisma db push` or `prisma-reset` against a shared or production database. No installation, runtime, or database operation was performed in this batch.

### 18. Screenshots and Diagrams

The following images are existing Postiz upstream screenshots retained in the repository. They document the inherited source UI only; they are **not screenshots of an independently branded M.GH.AL product**.

![Original Postiz upstream interface — screenshot 002](.github/assets/screen-002.png)

![Original Postiz upstream interface — screenshot 003](.github/assets/screen-003.png)

![Original Postiz upstream interface — screenshot 004](.github/assets/screen-004.png)

- M.GH.AL identification cover: [assets/mghal-digital-automation-cover.svg](assets/mghal-digital-automation-cover.svg)
- Inherited architecture map: [docs/diagrams/inherited-architecture.svg](docs/diagrams/inherited-architecture.svg)
- Existing screenshots remain unchanged under `.github/assets/`.

---

## M.GH.AL Technology Ecosystem | منظومة M.GH.AL التقنية

**Part of the M.GH.AL Technology Ecosystem**  
**Developed and maintained by Mohammed Ghaleb Alaosimi (M.GH.AL).**

An independent project identity within the M.GH.AL technology ecosystem.

> **Source and licensing boundary:** This repository contains the upstream Postiz codebase and related M.GH.AL documentation/evolution planning. Original Postiz authorship and the AGPL-3.0 license remain acknowledged. This attribution does not claim exclusive ownership of upstream or derivative code, nor does it grant a separate commercial license.

### Official Developer & Contact Links | الروابط الرسمية للمطور

- **Official Portfolio:** https://mghalaosimi-web.vercel.app
- **GitHub:** https://github.com/mghalaosimi-web
- **LinkedIn:** https://www.linkedin.com/in/mohammed-alaosimi-038155443/
- **ORCID:** https://orcid.org/0009-0000-6007-3170
- **Credly:** https://www.credly.com/users/mohammed-ghaleb-al-aosimi
- **Instagram:** https://www.instagram.com/q_v94/
- **TikTok:** https://www.tiktok.com/@m.gh.al.2006

---

<p align="center"><strong>Part of the M.GH.AL Technology Ecosystem</strong></p>
<p align="center">Developed and maintained by <strong>Mohammed Ghaleb Alaosimi</strong>.</p>
<p align="center">جزء من منظومة M.GH.AL التقنية — تطوير وصيانة محمد غالب العصيمي.</p>
