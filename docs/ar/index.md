---
title: "شرح AWS بالعربي: دورة أساسيات السحابة في ساعة"
description: "تعلّم أساسيات AWS بالعربي في ساعة مجانية: الفاتورة والمناطق و IAM و VPC و EC2 و S3 و RDS والتوسع التلقائي، من خلال متجر إلكتروني واحد."
permalink: /ar/
lang: ar
alternate: "/"
video: FGqYRJMWSws
---

<div dir="rtl" lang="ar" markdown="1">

# شرح AWS بالعربي: دورة أساسيات السحابة في ساعة

متجر إلكتروني في دبي تتوقف صفحة الدفع فيه ليلة العيد. ينقل الدرس هذا المتجر إلى AWS قرارًا بعد قرار، وكل قرار يعلّم جزءًا من السحابة: الفاتورة والمناطق والأمان والشبكة والحوسبة والتخزين وقواعد البيانات والتوسع.

[شاهد الدرس على يوتيوب](https://youtu.be/FGqYRJMWSws) (ساعة واحدة، بالعربية) · [أسئلة وأجوبة](questions.md) · [النص الكامل](transcript.md) · [English](../index.md)

**قبل المختبر صفر:** إن كنت على الخطة المجانية في AWS فلا تفعّل IAM Identity Center كما يظهر في الفيديو. فذلك ينشئ منظمة في AWS Organizations، فينتقل حسابك إلى خطة مدفوعة وينتهي رصيدك المجاني ([توثيق AWS](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)). استخدم بدلًا من ذلك MFA للمستخدم الجذر ومستخدم IAM إداريًا مع MFA.

## ماذا ستتعلم

في نهاية الدرس تستطيع قراءة رسم معماري أساسي على AWS وشرح سبب وجود كل قطعة فيه.

| الوقت | الفصل |
| --- | --- |
| [00:00](https://youtu.be/FGqYRJMWSws) | الليلة التي وقع فيها الموقع |
| [01:43](https://youtu.be/FGqYRJMWSws?t=103) | ما هي السحابة |
| [05:30](https://youtu.be/FGqYRJMWSws?t=330) | من يدير ماذا: IaaS و PaaS و SaaS |
| [09:49](https://youtu.be/FGqYRJMWSws?t=589) | الفاتورة: كيف تدفع في AWS |
| [14:42](https://youtu.be/FGqYRJMWSws?t=882) | أين في العالم: Regions و Availability Zones |
| [18:33](https://youtu.be/FGqYRJMWSws?t=1113) | المختبر صفر: افتح حسابك وأمّنه |
| [21:55](https://youtu.be/FGqYRJMWSws?t=1315) | الأمان: IAM والمسؤولية المشتركة |
| [28:14](https://youtu.be/FGqYRJMWSws?t=1694) | شبكتك الخاصة: VPC |
| [35:47](https://youtu.be/FGqYRJMWSws?t=2147) | الحوسبة: EC2 و Lambda والحاويات |
| [41:50](https://youtu.be/FGqYRJMWSws?t=2510) | التخزين: S3 و EBS |
| [46:50](https://youtu.be/FGqYRJMWSws?t=2810) | قواعد البيانات: RDS و DynamoDB |
| [52:05](https://youtu.be/FGqYRJMWSws?t=3125) | الموقع الذي لا يقع: Load Balancer و Auto Scaling |
| [57:36](https://youtu.be/FGqYRJMWSws?t=3456) | اقرأ الرسمة: المراجعة والخطوة التالية |

## المختبرات العملية

| المختبر | الموضوع | الفيديو |
| --- | --- | --- |
| 0 | افتح حسابك وأمّنه | داخل الدرس عند [18:33](https://youtu.be/FGqYRJMWSws?t=1113) |
| 1 | المستخدمون والمجموعات واختبار الصلاحيات في IAM | [شاهد المختبر الأول](https://youtu.be/4CKBNuoGplA) |
| 2 | شبكة خاصة باستخدام VPC | قيد الإعداد |
| 3 | خادم ويب على EC2 ([برنامج بدء التشغيل](#lab-3-script)) | قيد الإعداد |
| 4 | قرص ونسخة منه باستخدام EBS | قيد الإعداد |
| 5 | قاعدة بيانات MySQL على RDS | قيد الإعداد |
| 6 | موازنة الأحمال والتوسع التلقائي | قيد الإعداد |

لكل فيديو مختبر صوت بالعربية وآخر بالإنجليزية. للتبديل بينهما افتح **الإعدادات** ثم **المقطع الصوتي** في مشغّل يوتيوب. تُضاف الفيديوهات الجديدة إلى [قائمة تشغيل الدورة بالعربية](https://www.youtube.com/playlist?list=PLDs1kKLflTVM).

<a id="lab-3-script"></a>

### المختبر الثالث: برنامج بدء تشغيل الخادم

تحتاج هذا البرنامج في الخطوة 8 من المختبر. عند تشغيل خادم EC2 افتح **Advanced details**، وانزل إلى خانة **User data**، والصق البرنامج كاملًا ابتداءً من سطر `#!/bin/bash`.

```bash
#!/bin/bash
set -euo pipefail
dnf install -y httpd
cat > /usr/local/bin/store-space <<'SCRIPT'
#!/bin/bash
set -euo pipefail
kib=$(df -Pk / | awk 'NR==2 {print $2}')
[[ "$kib" =~ ^[0-9]+$ ]]
size=$(awk -v b="$kib" 'BEGIN{printf "%.2f", b/1048576}')
dest=/var/www/html/index.html
cat > "$dest.tmp" <<PAGE
<!doctype html><meta charset="utf-8"><title>Dubai Store | Lab 03</title>
<style>body{background:#071623;color:#f6fafb;font:clamp(20px,3vw,48px) system-ui;display:grid;place-items:center;min-height:95vh}main{border-left:8px solid #61e1c4;padding:1em 2em}strong{font-size:2em;color:#ffc464}small{color:#61e1c4}h1,p{margin:.25em 0}</style>
<main><small>AGENTIC AI &nbsp; / &nbsp; LAB 03</small><h1>Dubai Store</h1>
<p>Linux root filesystem &nbsp; /</p><p lang="ar" dir="rtl">حجم نظام الملفات الرئيسي</p>
<strong>$size GiB</strong></main>
PAGE
chmod 644 "$dest.tmp"
mv "$dest.tmp" "$dest"
SCRIPT
chmod 755 /usr/local/bin/store-space
cat > /etc/systemd/system/store-space.service <<'UNIT'
[Unit]
Description=Publish Linux filesystem capacity
After=local-fs.target cloud-init.service
Before=httpd.service
[Service]
Type=oneshot
ExecStart=/usr/local/bin/store-space
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now store-space.service
systemctl enable --now httpd
curl -fsS http://127.0.0.1/ | grep -q 'GiB'
```

يثبّت البرنامج خادم الويب Apache وينشر صفحة واحدة تعرض حجم القرص كما يراه نظام Linux. تتحدّث الصفحة كلما بدأ الخادم، فتستطيع مقارنة الحجم قبل تكبير القرص وبعده. البرنامج مكتوب لنظام Amazon Linux 2023.

## عن الدرس

كتب الدرس د. باسل مقابلة. الصوتان مولّدان بالذكاء الاصطناعي: صوت الراوي في الدرس العربي نسخة بالذكاء الاصطناعي من صوت د. باسل نفسه، وفي الدرس الإنجليزي صوت جاهز مولّد. أما فيديوهات المختبرات فصوتها باللغتين نسخة بالذكاء الاصطناعي من صوت د. باسل. وهلا شخصية بالذكاء الاصطناعي. يدرّس د. باسل علوم الحاسوب في الجامعة التكنولوجية في دبلن.

هذا درس مستقل، لم تنتجه Amazon Web Services ولا AWS Academy ولا ترعاه أي منهما. AWS وأسماء خدماتها علامات تجارية لشركة Amazon.com أو الشركات التابعة لها. المتجر حالة تعليمية وأرقامه للتوضيح. الأسعار والعروض تتغير، فراجع موقع AWS قبل أي قرار.

</div>
