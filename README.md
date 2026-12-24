# Training Package Builder · مساعد إعداد الحقائب التدريبية

[**Download v2.0.0-rc.1 · تحميل النسخة المرشّحة**](https://raw.githubusercontent.com/otosaka808-commits/training-package-builder/v2.0.0-rc.1/dist/training-package-builder-2.0.0-rc.1.zip)

[Stable v1.0.0 · تحميل الإصدار المستقر](https://raw.githubusercontent.com/otosaka808-commits/training-package-builder/v1.0.0/dist/training-package-builder-1.0.0.zip) · [Installation | التثبيت](docs/INSTALL.md) · [Migration | الترقية](docs/MIGRATION.md)

## ابدأ بمهمة حقيقية

اختر مهمة يحتاج المتدرّب إلى تنفيذها في العمل. اذكر ما يخطئ فيه الآن، وما ستعدّه دليلًا على النجاح، والوقت المتاح شاملًا الاستراحات، وعدد الأشخاص والمقيّمين. أرفق مثالًا منزوع البيانات وقاعدة معتمدة إن توفّرا. إن لم تعرف مستوى المشاركين، اطلب تشخيصًا قصيرًا.

في كودكس ضع المجلد المستخرج كاملًا تحت المسار التالي ثم افحص قائمة المهارات بالأمر `/skills`.

```text
.agents/skills/training-package-builder/SKILL.md
```

**مثال جاهز للتجربة**

```text
$training-package-builder أنشئ حقيبة كاملة بالعربية لثمانية مشرفي ورديات جدد. تتكرر مذكرات التسليم بلا مسؤول واضح. وفق بطاقة التمرين الخيالية، القسم 1، يجب أن تتضمن المذكرة الإجراء والمسؤول والموعد. المطلوب أن يكتب كل مشرف مذكرة من سجل جديد خلال ثلاث دقائق بلا أخطاء في العناصر الثلاثة. لدينا 45 دقيقة حضوريًا ومقيّم واحد، بلا إنترنت. أعطني دليل المدرب وكراسة المشارك ونشاطًا وتقييمًا فرديًا ومفتاحًا منفصلًا. احسب وقت الرصد وميّز الافتراضات عن الحقائق.
```

- **التعلّم الموجّه** — علّمني اختيار دليل الأداء لهذه المهمة، وأعطني تمرينًا واحدًا وانتظر محاولتي.
- **الإنشاء** — ابنِ الحقيبة معي على مراحل، وابدأ بطريقة فحص المذكرة. ويمكنك طلب مكوّن واحد أو الحقيبة كاملة.
- **المراجعة** — راجع الخطة المرفقة. أين يكتب كل شخص مذكرة مستقلة؟ حدّد الخلل وأثره وكيف نتحقق من إصلاحه.
- **التحسين** — افحص ملاحظات المراجعة، واحتفظ بالأصل وأنشئ نسخة منقّحة في 45 دقيقة، ثم قارن النسختين بالمعيار نفسه.

احذف البيانات الشخصية والسرية قبل مشاركة الأمثلة. تحقّق من مخرجات المهارة ومن صلاحية الحساب قبل تقديم التدريب.

## Start with a work task

Give the skill a sample of the work, the error that matters, an observable definition of success and the constraints on practice and assessment. Supply an approved source with personal details removed. If the baseline is unknown, request a diagnostic. For Codex, extract the whole skill folder under `.agents/skills/` in your project. Check `/skills` and try the example.

```text
$training-package-builder Build the full package in English for eight new shift leads. Handover notes often omit the owner. Our fictional exercise card §1 requires an action, an owner and a deadline. Each person must write a note from a fresh log in three minutes with all three accurate. We have 45 minutes in person, one assessor and no internet. Give me a facilitator guide, workbook, activity, individual assessment and a separate key. Calculate observation time and label assumptions.
```

| Mode | Try this in the same conversation |
| --- | --- |
| Guide | Teach me how to choose evidence for this task. Give me one exercise and wait for my attempt. |
| Builder | Build in stages with me. Start with the handover check. Alternatively, make just the activity sheet. |
| Reviewer | Review the attached plan. Where does each person write a fresh note? Locate weaknesses and give a way to verify each fix. |
| Improve | Check the findings against my original. Preserve it, revise the affected materials within 45 minutes and compare both under the same rubric. |

Use the [platform guide](docs/INSTALL.md) for ChatGPT, Codex, Claude and Claude Code. Remove sensitive details from sample files. Confirm that the intended version was selected before teaching with it.

## Validation and compatibility | التحقق والتوافق

نجح فحص ملفات المهارة واكتشافها في مشروع كودكس محلي على لينكس. تعذّرت تجربة التشغيل الفعلي بسبب المصادقة. إرشادات المنصّات الأخرى مستندة إلى وثائقها الرسمية.

The ZIP passed extraction and file checks. Local Codex discovery passed on Linux. Authentication blocked the live Codex test. Other platform instructions are based on vendor documentation. Test the candidate in your environment before relying on it for a workshop.

[Skill source](training-package-builder/SKILL.md) · [Change history](CHANGELOG.md)

**SHA-256** · `ab59cc1fd56eea76f4ebdde76e78f2ca2bd20b9e3f4fccf6bdee146102985892`
