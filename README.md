# Training Package Builder · مساعد إعداد الحقائب التدريبية

[**Download v1.0.0 · تحميل المهارة**](https://github.com/otosaka808-commits/training-package-builder/releases/download/v1.0.0/training-package-builder-1.0.0.zip)

## الاستخدام في Codex

تساعدك المهارة على إعداد حقيبة تدريبية أو تعلّم تصميمها خطوة بخطوة أو مراجعة حقيبة موجودة. نزّل الملف أعلاه وفك الضغط، ثم ضع المجلد كاملًا في المسار التالي داخل مشروعك.

```text
.agents/skills/training-package-builder/SKILL.md
```

افتح المشروع في Codex وجرّب هذا الطلب.

```text
$training-package-builder صمّم ورشة لمدة ساعة لموظفي الاستقبال عن التعامل مع الشكاوى، مع نشاط ثنائي وتقييم فردي.
```

## English quick start

Download the linked skill ZIP. Extract it and move the entire training-package-builder folder into your project's `.agents/skills/` directory. Open the project in Codex and check `/skills`.

- **Guide** — Teach me how to build a training package one decision at a time.
- **Builder** — Design a 60-minute complaint handling workshop for receptionists.
- **Reviewer** — Review an existing course and suggest a practical assessment.

```text
$training-package-builder Review this lesson. The goal is to handle a complaint in person. The test only asks for a definition. Suggest a scored role-play.
```

The [skill](training-package-builder/SKILL.md) uses Markdown with seven templates and four references. Remove sensitive information from examples before sharing them. Local Codex discovery was tested on Linux. Other hosts may handle installation differently.
