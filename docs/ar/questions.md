---
title: "أسئلة وأجوبة عن AWS للمبتدئين"
description: "26 إجابة قصيرة بالعربي للمبتدئين في AWS: الخطة المجانية، الفرق بين IaaS و PaaS و SaaS، الشبكة العامة والخاصة، S3 و EBS، وشهادة Cloud Practitioner."
permalink: /ar/questions.html
lang: ar
alternate: "/questions.html"
---

<div dir="rtl" lang="ar" markdown="1">

# أسئلة وأجوبة عن AWS للمبتدئين

إجابات قصيرة من [درس الساعة الواحدة](index.md)، ومع كل إجابة اللحظة التي تُشرح فيها في الفيديو. روجعت المعلومات المتغيرة في 28 ديسمبر 2026. [English](../questions.md)

## أساسيات السحابة

### ما هي الحوسبة السحابية؟

الحوسبة السحابية هي موارد تقنية، من حوسبة وتخزين وقواعد بيانات، تصلك عند الطلب عبر الإنترنت وتدفع بقدر ما تستخدم. ويلخصها الدرس في جملة: لا تشترِ الخادم، بل استأجر القدرة.

في الدرس: [02:15](https://youtu.be/FGqYRJMWSws?t=135) · المصدر: [What is cloud computing](https://aws.amazon.com/what-is-cloud-computing/)

### هل السحابة أرخص دائمًا من شراء خادم؟

لا. الخادم الذي يعمل بكامل طاقته ليلًا ونهارًا لسنوات قد يكون شراؤه أرخص. أما الاستئجار فيتفوق عندما يرتفع الحمل وينخفض، لأنك لا تدفع مقابل قدرة لا تستخدمها.

في الدرس: [03:06](https://youtu.be/FGqYRJMWSws?t=186)

### ما الفرق بين IaaS و PaaS و SaaS؟

الفرق هو مقدار ما تديره بنفسك. في IaaS، مثل Amazon EC2، تدير نظام التشغيل وكل ما فوقه. وفي PaaS، مثل AWS Elastic Beanstalk، تأتي بتطبيقك وبياناتك فقط. وفي SaaS، مثل Gmail، تستخدم المنتج جاهزًا.

في الدرس: [06:26](https://youtu.be/FGqYRJMWSws?t=386) · المصدر: [Types of cloud computing](https://aws.amazon.com/types-of-cloud-computing/)

## التكلفة والخطة المجانية

### هل السنة الأولى في AWS مجانية؟

لم تعد كذلك للحسابات الجديدة. يحصل العميل الجديد على رصيد 100 دولار عند التسجيل، ويمكنه كسب 100 دولار أخرى. وتنتهي الخطة المجانية بعد ستة أشهر أو عند نفاد الرصيد، أيهما أسبق. بعدها يُغلق الحساب، ولديك 90 يومًا للترقية قبل أن تحذف AWS بياناتك.

في الدرس: [10:37](https://youtu.be/FGqYRJMWSws?t=637) · المصدر: [Choosing a plan (AWS Billing)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)

### هل تفعيل IAM Identity Center ينهي الخطة المجانية في AWS؟

نعم، إذا فعّلت النوع الافتراضي (organization instance). فهو ينشئ منظمة في AWS Organizations، وهذا ينقل الحساب المجاني إلى خطة مدفوعة وينتهي الرصيد المجاني فورًا. **هذا تصحيح للمختبر صفر في الفيديو**، الذي ينصح بهذه الخطوة دون هذا التنبيه. إن أردت البقاء على الخطة المجانية ففعّل MFA للمستخدم الجذر، واستخدم مستخدم IAM إداريًا مع MFA لعملك اليومي.

في الدرس: [20:33](https://youtu.be/FGqYRJMWSws?t=1233) · المصدر: [Enable IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)

### هل توقف خدمة AWS Budgets الإنفاق؟

لا. الميزانية ترسل إليك تنبيهًا وتستمر خدماتك في العمل، إلا إذا أعددت بنفسك إجراءً مرتبطًا بها. ويصفها الدرس بأنها جرس إنذار وليست فرامل.

في الدرس: [11:25](https://youtu.be/FGqYRJMWSws?t=685) · المصدر: [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

### هل أدفع مقابل خادم EC2 متوقف؟

يتوقف الدفع مقابل التشغيل، لكن قرص EBS يبقى محجوزًا وتستمر تكلفته. عند انتهاء التجربة احذف الموارد ولا تكتفِ بإيقافها.

في الدرس: [12:04](https://youtu.be/FGqYRJMWSws?t=724) · المصدر: [How EC2 instance stop and start works](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)

### ما الفرق بين On-Demand و Spot Instances؟

سعة On-Demand تبقى لك حتى توقفها. أما Spot فهي سعة غير مستخدمة لدى AWS بخصم يصل إلى 90%، لكن يمكن لـ AWS استعادتها بعد تنبيه مدته دقيقتان. استخدمها لعمل يحتمل الانقطاع مثل تغيير حجم الصور، ولا تستخدمها أبدًا لصفحة الدفع.

في الدرس: [12:31](https://youtu.be/FGqYRJMWSws?t=751) · المصدر: [Amazon EC2 Spot Instances](https://aws.amazon.com/ec2/spot/)

## المناطق ومناطق التوافر

### ما الفرق بين Region و Availability Zone و Edge Location في AWS؟

الـ Region منطقة جغرافية يعمل فيها نظامك. وفي داخلها عدة مناطق توافر (Availability Zones) معزولة، في كل منها مركز بيانات أو أكثر، وتوزيع النظام عليها يحافظ على توافره. أما الـ Edge Location فتحفظ نسخًا من المحتوى قرب العميل. وفي ديسمبر 2026 تذكر AWS أن لديها 40 منطقة و127 منطقة توافر.

في الدرس: [15:33](https://youtu.be/FGqYRJMWSws?t=933) · المصدر: [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)

### كيف أختار الـ Region المناسبة في AWS؟

افحص أربعة أمور بهذا الترتيب: هل يسمح القانون بخروج بياناتك من البلد، ثم قرب المنطقة من عملائك، ثم توفر الخدمات التي تحتاجها، ثم السعر.

في الدرس: [16:29](https://youtu.be/FGqYRJMWSws?t=989)

## الأمان و IAM

### ما هو نموذج المسؤولية المشتركة في AWS؟

AWS مسؤولة عن أمان السحابة نفسها: المباني والأجهزة والشبكة. وأنت مسؤول عمّا تضعه فيها: بياناتك وصلاحيات الوصول، وتحديث نظام التشغيل في حالة EC2.

في الدرس: [22:25](https://youtu.be/FGqYRJMWSws?t=1345) · المصدر: [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

### ما الفرق بين IAM user و role و policy؟

المستخدم (user) هوية ثابتة لشخص واحد. والدور (role) مثل بطاقة الزائر: تستخدمه خدمة أو شخص عند الحاجة ويحصل على صلاحية مؤقتة. أما السياسة (policy) فهي الوثيقة التي تحدد المسموح لأي منهما.

في الدرس: [24:21](https://youtu.be/FGqYRJMWSws?t=1461) · المصدر: [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

### ماذا يحدث إذا سمحت سياسة IAM ومنعت أخرى؟

المنع الصريح يفوز دائمًا. والأصل أن كل شيء ممنوع حتى تسمح به سياسة.

في الدرس: [25:04](https://youtu.be/FGqYRJMWSws?t=1504) · المصدر: [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

### ما الفرق بين CloudWatch و CloudTrail؟

تسجل CloudTrail من فعل ماذا في حسابك ومتى. وتقيس CloudWatch أداء أنظمتك، مثل حمل المعالج، ويمكنها إطلاق إنذار.

في الدرس: [26:02](https://youtu.be/FGqYRJMWSws?t=1562)

## الشبكة و VPC

### ما الفرق بين Public Subnet و Private Subnet؟

الفرق في جدول التوجيه (Route Table) لا في الاسم. تكون الشبكة الفرعية عامة إذا كان في جدولها طريق إلى Internet Gateway، وبدونه تكون خاصة. ضع خادم الويب أو موازن الأحمال في العامة، وقاعدة البيانات في الخاصة.

في الدرس: [31:02](https://youtu.be/FGqYRJMWSws?t=1862) · المصدر: [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)

### ما وظيفة NAT Gateway؟

تسمح لخوادم الشبكة الخاصة ببدء اتصال نحو الإنترنت، مثل تنزيل التحديثات، ولا تسمح للإنترنت ببدء اتصال نحوها. وتُحسب تكلفتها بالساعة، فاحذفها بعد المختبر.

في الدرس: [31:28](https://youtu.be/FGqYRJMWSws?t=1888) · المصدر: [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

### ما الفرق بين Security Group و Network ACL؟

تحمي الـ Security Group الخادم نفسه وتتذكر حالة الاتصال: إذا سمحت بدخول الطلب خرج الرد تلقائيًا. وتحمي الـ Network ACL الشبكة الفرعية كلها ولا تتذكر الحالة، فتكتب قاعدة للدخول وأخرى للخروج.

في الدرس: [31:58](https://youtu.be/FGqYRJMWSws?t=1918) · المصدر: [Infrastructure security in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

## الحوسبة

### متى أستخدم AWS Lambda بدلًا من EC2؟

استخدم Lambda للمهام القصيرة التي تعمل عند وقوع حدث، مثل تغيير حجم صورة رُفعت. تدفع مقابل وقت التنفيذ فقط. والحد الأقصى لتشغيل دالة Lambda العادية 15 دقيقة، فالمهام الأطول تحتاج خدمة أخرى.

في الدرس: [37:47](https://youtu.be/FGqYRJMWSws?t=2267) · المصدر: [Configure Lambda function timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)

### ما الفرق بين الحاوية (Container) والخادم الافتراضي (Virtual Machine)؟

يحمل الخادم الافتراضي نظام تشغيل كاملًا، فحجمه كبير ويحتاج دقائق ليبدأ. أما الحاوية فتشارك نظام تشغيل الخادم الذي تحتها، فحجمها أصغر بكثير وتبدأ خلال ثوانٍ.

في الدرس: [39:09](https://youtu.be/FGqYRJMWSws?t=2349)

## التخزين

### ما الفرق بين Amazon S3 و EBS و EFS؟

يخزن S3 الملفات كاملة ككائنات: صور وفيديو ونسخ احتياطية. و EBS قرص مرتبط بخادم، يناسب نظام التشغيل أو قاعدة البيانات. و EFS نظام ملفات تتشاركه عدة خوادم في الوقت نفسه.

في الدرس: [45:56](https://youtu.be/FGqYRJMWSws?t=2756)

### هل أحتاج نسخة احتياطية إذا كانت متانة S3 أحد عشر رقم تسعة؟

نعم. المتانة تحميك من عطل الأجهزة، لا من حذف مجلد بالخطأ. فعّل S3 Versioning حتى تُحفظ النسخ السابقة.

في الدرس: [44:24](https://youtu.be/FGqYRJMWSws?t=2664) · المصدر: [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

## قواعد البيانات

### ما الفرق بين RDS Multi-AZ و Read Replica؟

هدف Multi-AZ هو التوافر: نسخة جاهزة في منطقة توافر أخرى تتولى العمل إذا تعطلت الأولى. وهدف Read Replica هو الأداء: تخدم القراءة والتقارير. هذا الوصف يخص Multi-AZ بنسخة احتياطية واحدة؛ أما Multi-AZ DB cluster فنسخه الاحتياطية تخدم القراءة أيضًا.

في الدرس: [47:27](https://youtu.be/FGqYRJMWSws?t=2847) · المصدر: [Multi-AZ deployments for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

### هل أستخدم Amazon RDS أم DynamoDB؟

استخدم RDS (من نوع SQL) للبيانات المترابطة التي تتطلب الدقة، مثل الطلبات والمدفوعات والمخزون. واستخدم DynamoDB (من نوع NoSQL) للبيانات التي تصل إليها بمفتاح ويتغير شكلها، مثل سلة المشتريات والجلسات.

في الدرس: [48:33](https://youtu.be/FGqYRJMWSws?t=2913)

## موازنة الأحمال والتوسع

### ما الفرق بين Application Load Balancer و Network Load Balancer؟

يعمل Application Load Balancer على الطبقة السابعة: يقرأ الطلب ويوجهه حسب المسار، فيناسب المواقع. ويعمل Network Load Balancer على الطبقة الرابعة: يوجه حسب عنوان IP والمنفذ، ويتحمل عددًا كبيرًا جدًا من الاتصالات ويدعم عناوين IP ثابتة.

في الدرس: [53:03](https://youtu.be/FGqYRJMWSws?t=3183) · المصدر: [Elastic Load Balancing features](https://aws.amazon.com/elasticloadbalancing/features/)

### كم ساعة توقف تعني نسبة توافر 99.9%؟

نحو تسع ساعات في السنة (8.8). ومع 99.99% تصبح أقل من ساعة.

في الدرس: [54:54](https://youtu.be/FGqYRJMWSws?t=3294)

## الشهادة

### مم يتكون امتحان AWS Certified Cloud Practitioner، وهل يتوفر بالعربية؟

يتكون الامتحان (CLF-C02) من 65 سؤالًا في 90 دقيقة، ورسمه 100 دولار، وتذكر AWS العربية ضمن لغاته. هذا الدرس يغطي الأساس لا الامتحان كله، فتدرّب وحلّ الأسئلة قبل الحجز.

في الدرس: [59:42](https://youtu.be/FGqYRJMWSws?t=3582) · المصدر: [AWS Certified Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/)


هذا درس مستقل، لم تنتجه Amazon Web Services ولا AWS Academy ولا ترعاه أي منهما. AWS وأسماء خدماتها علامات تجارية لشركة Amazon.com أو الشركات التابعة لها. المتجر حالة تعليمية وأرقامه للتوضيح. الأسعار والعروض تتغير، فراجع موقع AWS قبل أي قرار.

</div>
