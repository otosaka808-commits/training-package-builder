# Teaching a tool | التدريب على استخدام أداة

Include a dedicated onboarding block whenever learners must operate a tool. Adapt the following to the actual environment, skill level and job task. Count setup, practice, recovery and evidence collection in the timetable.

## Access and demonstration

1. Define what the tool does, why the work calls for it, the limit of its authority and the expected artifact. For example, an AI assistant can draft a case. A human must compare factual claims with the applicable source and decide whether the task measures the objective.
2. Check the current vendor instructions for **this host and version** before giving installation steps. Record access, account, permission, supported platform and device needs in the [source register](../assets/source-register.md). Verify on the intended device if possible. If offline, identify the last checked guidance and leave current installation unconfirmed. Do not promise eligibility, cost or universal ZIP support.
3. Demonstrate with a fictional case without personal data on an approved device. Display each action, narrate the expected result and caption the demonstration in plain text. Invite prediction before revealing the result. Repeat in pairs with rotating control, then have each person run a fresh case independently and explain a change they made.
4. If blocked, check the chosen host, project folder, feature availability, role permissions and version. If a response is weak, locate the missing constraint and rerun with one change. For outages, compare printed instructions, sample outputs and a source card. Record which decisions were demonstrated. Require a later independent run for live proficiency.

## Training Package Builder demonstration

A **prompt** supplies the current request. An **Agent Skill** packages reusable instructions and supporting files for a host to apply across tasks. A skill still needs the trainer's local facts. Show the same brief before and after explicit selection, compare observable changes and report actual use only when the host confirms selection.

For example, after confirming the [current Codex instructions](https://learn.chatgpt.com/docs/build-skills), show the extracted project file at `.agents/skills/training-package-builder/SKILL.md` and its sibling resources. Open that project in Codex CLI or the IDE extension. Find the skill with `/skills` or select it using `$`. In a chat without native support, provide approved instruction text and relevant resources manually and label the exercise a simulation of the workflow.

Demonstrate one conversation with a stable brief. Show each result beside its caption in the learner's language.

| Request | Expected visible change |
| --- | --- |
| Guide · علّمني اختيار دليل الأداء | One example, one task and a pause for the learner's attempt |
| Builder · حوّل قراري إلى نشاط مدته عشر دقائق | A timed activity that uses the accepted decision |
| Reviewer · راجع النشاط وحدّد موضع الخلل | Located evidence and a testable correction |
| Improve · أصلح الخلل واحفظ الأصل | A separate revision with change evidence and recalculated timing |

Verify important claims against the named source. Save the original and revision separately using a verified export feature or copy the text into two UTF-8 Markdown files. Reopen each, compare the objective, minutes and evidence, and check that learner copies contain no answer key. For the selected AI workshop use [its profile](ai-workshop.md).

## Prompt practice | صياغة الطلب

Use this teaching checklist when the quality of AI instructions affects performance. The ten elements can fit a short paragraph.

**Role · الدور** / **Context · السياق** / **Task · المهمة** / **Target audience · الفئة** / **Learning objective · الهدف** / **Constraints · القيود** / **Expected output · المخرجات** / **Quality criteria · معايير الجودة** / **Reference materials · المراجع** / **Verification requirements · التحقق**

Fictional card A, section 1 — A valid booking lists room, date and headcount. بطاقة أ الخيالية، القسم 1 — يشترط للحجز تحديد القاعة والتاريخ وعدد الحضور.

- **Weak** — “Teach booking.” / «اشرح الحجز».
- **Improved** — “As a trainer, help new receptionists reduce incomplete room bookings. Design a ten-minute paper exercise. Each person must record all three required fields accurately from a new request. Give timed steps and a checklist that measures actual entries. Use only card A §1. Match each field against that section and flag any unsupported rule.”
- **صياغة محسّنة** — «بصفتك مدرّبًا، ساعد موظفي الاستقبال الجدد على تقليل طلبات حجز القاعات الناقصة. صمّم تمرينًا ورقيًا من عشر دقائق. على كل موظف تسجيل الحقول الثلاثة بدقة من طلب جديد. قدّم خطوات محددة الزمن وقائمة تفحص المدخلات الفعلية. استخدم القسم الأول من البطاقة أ وحده. طابق كل حقل مع القسم ونبّه إلى أي شرط بلا سند».

The first request permits a generic explanation. The second should elicit inspectable work. Check both outputs for actual fields, total time and unsupported additions. Reject invented policy even in polished prose.

**Practice** — In pairs, rewrite “Teach handovers” using a fictional rule requiring an action, owner and deadline. Have a partner mark where each element appears. Independently choose a fresh work task, supply a safe source, run the request and save an annotated revision. Check whether another person could identify all relevant elements, perform the task within time, test it individually and trace claims to the source. Ask for one targeted rewrite where evidence is missing.

## Interactive checks | التفاعل

Use a poll when the distribution of answers changes the next explanation. For instance, use an approved classroom poll or paper ballots for a two-minute knowledge check. Give 30 seconds to read, 30 to vote privately and one minute to explain and retry.

**Learner item** — Which evidence shows accurate booking entry? A. Define booking. B. Complete a fresh request against the card. / «ما الذي يثبت دقة إدخال الحجز؟ أ. تعريف الحجز. ب. تعبئة طلب جديد وفق البطاقة».

**Move to trainer-only key** — B earns one practice point. A earns zero. Ask someone choosing A to show where a definition demonstrates correct entries. Repeat with a different task. No workshop performance marks.

For each new interaction specify purpose, instructions, timing, question, private key, scoring, feedback and a comparable offline response. Check current import requirements before promising import-ready content. If unconfirmed, give plain copyable items. Do not publish forms, collect personal identifiers or invite participants without authorization.
