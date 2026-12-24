# Moving from 1.0.0 to 2.0.0-rc.1 | دليل الترقية

## الترقية الآمنة

1. احفظ نسخة الإصدار الأول خارج مجلدات اكتشاف المهارات مع الدرجات والملاحظات الأصلية. لا تستبدل محاولات سابقة أو تعدّل قراراتها بأثر رجعي.
2. استخدم ملف الإصدار المرشّح وحده. بعد فك الضغط يجب أن يظهر ملف التعليمات مباشرة في مجلد المهارة وبجواره القوالب والمراجع. عطّل النسخة المكررة واتبع [خطوات المنصّة](INSTALL.md).
3. جرّب طلبًا خياليًا. اطلب مراجعة هدف ثم تحسينه مع حفظ الأصل. افحص اسم المهارة المختارة ووجود وضع التحسين وبقاء النسختين.
4. لورشة إعداد الحقائب بالذكاء الاصطناعي فقط، تحقّق من اعتماد القاعدة الجديدة قبل استخدامها. مثال الدرجات أدناه يحتاج إلى تحسين في مجال التقييم، رغم بلوغ المجموع 90. لا تعوّض الدليل المفقود بصفر.
5. لمقارنة جودة حقيبتين أعد فحصهما من الأدلة الأصلية على المقياس الجديد. إذا غابت الأدلة الأساسية علّق الحكم. عند الحاجة للرجوع عطّل الإصدار المرشّح وأعد المجلد القديم واختبره من جديد.

## English steps

1. Back up V1 outside all discovery paths. Retain its version, assessment policy, evidence, decisions and any local template changes. Preserve the [V1 ZIP](../dist/training-package-builder-1.0.0.zip).
2. Use a clean test project and the [candidate ZIP](../dist/training-package-builder-2.0.0-rc.1.zip). Follow the [platform instructions](INSTALL.md). Keep one active copy under the unchanged name. Do a clean replacement to prevent an old reference overriding a new rule. Port local edits selectively.
3. Confirm the folder contains `SKILL.md`, `assets/`, `agents/` and `references/`. Test a Guide pause and a Reviewer → Improve switch with a fictional submission. Check that both versions survive. Check the host's selection indicator and verify the new rules in the actual response.
4. Make a dated decision on the proposed workshop policy. The first four areas now have independent minimums. Keep V1 results frozen. For reassessment, identify the version, fresh evidence, reviewer, date and explicitly authorized carryover. Record the new result separately.
5. Reassess course quality from original evidence under the same scale for both versions. Do not convert old three-level ratings by interpolation. If essential evidence is absent, preserve the old observation as historical and withhold the new definitive rating.
6. To roll back, disable the candidate and restore the V1 directory or archived skill via the supported host route. Restart discovery. Retain V2 work and its policy separately.

| Complete workshop attempt | V1 | V2 candidate |
| --- | --- | --- |
| `[20,20,20,10,20]` | Passed at 90 | Needs Improvement in assessment design |
| `[20,20,20,20,18]` | Verification retry | Mandatory Reassessment Required at 98 |
| Missing observation | Inspect the original record | Pending Evidence until individually demonstrated |

The default V2 course review still weights the same eight dimensions. Its level range is 0–4. Each contribution is rating × weight ÷ 4. A critical issue can block an otherwise perfect design. No part of that review computes an individual grade.
