# تثبيت مساعد إعداد الحقائب التدريبية | Installation

**Training Package Builder · v2.0.0-rc.1**

## البدء بالعربية

استخدم أرشيف المهارة وحدها من النسخة المرشّحة. احفظ الإصدار القديم خارج مسارات اكتشاف المهارات. في ويندوز، اختر «استخراج الكل» للتثبيت المحلي وانقل المجلد الذي يحتوي مباشرةً على `SKILL.md` مع جميع مرفقاته. تجنّب تكرار المجلد داخل نفسه. تتطلب المنصّة صلاحية وصول مناسبة، وقد تعالج الطلبات عبر الشبكة حتى عند حفظ الملفات محليًا.

### Codex

ضع المجلد داخل `.agents/skills/` في مشروعك. افتح المشروع في واجهة سطر الأوامر أو إضافة المحرّر. افحص القائمة ثم اختر المهارة صراحةً وأضف طلبك.

```text
/skills
$training-package-builder علّمني كيف أصوغ هدفًا تدريبيًا وانتظر محاولتي.
```

### Claude Code

ضع المجلد داخل `.claude/skills/` في المشروع. شغّل `claude` من جذر المشروع، ثم اكتب الأمر التالي.

```text
/training-package-builder أنشئ نشاطًا لتدريب موظفي الاستقبال على تأكيد موعد في عشر دقائق.
```

### ChatGPT

إذا أتاح حسابك ومساحة العمل رفع المهارات، اتبع المسار التالي. تأكد من الصيغ التي تقبلها الواجهة. انتظر اكتمال الفحص وتحقّق من ظهور المهارة ضمن المثبّتة ثم اخترها بعلامة `@`. لا يوجد تأكيد لقبول هذا الأرشيف بعينه.

`Plugins → Skills → Add → Upload from your computer`

### Claude

تحقّق من إتاحة المهارات وتفعيل تنفيذ التعليمات البرمجية وإنشاء الملفات وفق سياسة المؤسسة. قد يظهر الخيار باسم «Create and edit files». ارفع ملف المهارة المضغوط دون فكّه عبر المسار التالي. تأكّد من تفعيلها، ثم اطلب استخدامها بالاسم.

`Plugins → Add → Upload plugin`

**اختبار التشغيل** — اطلب من المساعد مراجعة هدف «معرفة أهمية التواصل» ثم انتقل إلى وضع التحسين واطلب نسخة منقّحة مع حفظ الأصل. تحقّق من المهارة المستخدمة في واجهة المنصّة ومن بقاء النسختين. لا تكفي جودة الإجابة لإثبات التفعيل.

**عند غياب الدعم** — في محادثة معتمدة، انسخ نص التعليمات والمراجع والقوالب المرتبطة بمهمتك مع تسمية كل ملف. يقتصر الأثر على سياق المحادثة. عند انقطاع الاتصال استخدم مثالًا مطبوعًا لممارسة النقد، وأجّل التحقق من التشغيل الفعلي إلى عرض فردي. احذف البيانات الشخصية ولا ترفع مواد مقيّدة.

## English quick start

Use the RC skill ZIP. Keep backups outside active skill paths. For local installs on Windows choose **Extract All** and move the whole folder containing `SKILL.md` directly. Keep its resources together. Use an approved account and host. Local installation may still involve remote model processing. Upload only authorized material.

### Codex

Open the local project containing `.agents/skills/training-package-builder/SKILL.md`. In the CLI or IDE extension check `/skills`, then select `$training-package-builder` and append a request. Explicit selection is useful for demonstrations. The CLI may omit descriptions from its initial context.

### Claude Code

Use `.claude/skills/training-package-builder/SKILL.md` within the project. Start `claude` there and enter `/training-package-builder` followed by a request. Check for a synced copy before adding another with the same name.

### ChatGPT

On an eligible workspace with uploads enabled, go to **Plugins → Skills → Add → Upload from your computer**. Follow the file picker’s accepted formats. Wait for scanning, check the installed list, then select the skill with `@`. OpenAI documents uploads. Acceptance of this particular ZIP remains unconfirmed.

### Claude

Confirm that Skills and code execution and file creation are enabled. The latter may be labeled **Create and edit files**. Organization policies can restrict access. Under **Plugins → Add → Upload plugin**, select the intact skill ZIP. In the older interface use **Customize → Skills → + → + Create skill → Upload a skill**. Check that the skill is enabled, then ask Claude to use Training Package Builder.

**Smoke test** — Ask for a review of “Know why communication matters.” Then request Improve mode and a revised objective preserving the original. Check which skill the host actually used, both versions and the proposed observable action. If missing, check the project root, double nesting, duplicate copies, account permissions and scan status. Retry in a fresh session.

**Fallback** — Paste the instructions and relevant labeled resources into an approved conversation. This supplies temporary context. For an outage, critique a printed transcript and keep live performance pending until individually demonstrated.

## Evidence and limits | حدود التحقق

المسارات موثّقة في المصادر الرسمية. نجح اكتشاف المهارة محليًا في كودكس على لينكس. تعذّرت تجربة التشغيل بحساب موثّق، ولم نختبر التثبيت على المنصّات الأخرى. قد تختلف الواجهة والصلاحيات حسب الحساب والإصدار.

**Verified in published documentation.** Each link below identifies the provider and section checked. These are changing web documents without a fixed publication date shown in the inspected passages. Recheck before delivery. Local Codex discovery on Linux passed after extraction. Authentication blocked the live model test. Windows, ChatGPT, Claude and Claude Code installation and automatic selection remain untested.

| Provider | Official source and section | What the source establishes |
| --- | --- | --- |
| Agent Skills | [Specification](https://agentskills.io/specification) · Directory structure, Frontmatter, File references | Portable folder, required metadata and relative links. Host packaging may differ. |
| OpenAI | [Build skills](https://learn.chatgpt.com/docs/build-skills) · How ChatGPT and Codex use skills, Skill descriptions in Codex CLI | Explicit selection and version-dependent descriptions. |
| OpenAI | [Codex skills](https://developers.openai.com/codex/skills/) · Where Codex loads local skills | Project discovery. This URL points to the same Build skills guidance. |
| OpenAI | [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · Access and create skills, Uploaded skills | Upload path and scan, subject to eligibility and permissions. |
| Anthropic | [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · How to enable skills, Add and use custom skills | Capabilities, ZIP upload and alternate interface. |
| Anthropic | [Extend Claude with skills](https://code.claude.com/docs/en/skills) · Create your first skill, Choose where skills load | Local project location and slash command. |
