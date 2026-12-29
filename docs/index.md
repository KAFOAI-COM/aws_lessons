---
title: "AWS for beginners: free one-hour cloud foundations course"
description: "Learn AWS cloud foundations in one free hour: billing, Regions, IAM, VPC, EC2, S3, RDS and Auto Scaling, taught through one online store. English and Arabic."
permalink: /
lang: en
alternate: "/ar/"
video: j6G-9dzPNBk
---

# AWS for beginners: free one-hour cloud foundations course

An online store in Dubai loses its checkout page the night before Eid. The lesson moves that store to AWS one decision at a time, and each decision teaches one part of the cloud: billing, Regions, security, networking, compute, storage, databases and scaling.

[Watch the lesson on YouTube](https://youtu.be/j6G-9dzPNBk) (53 minutes, English) · [Questions and answers](questions.md) · [Transcript](transcript.md) · [العربية](ar/index.md)

**Before you do Lab 0:** if you are on the AWS free plan, do not enable IAM Identity Center the way the video shows. It creates an AWS organization, which moves you to a paid plan and ends your free credits ([AWS documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)). Use MFA on the root user and an IAM admin user with MFA instead.

## What you will learn

By the end you can read a basic AWS architecture diagram and explain why each piece is there.

| Time | Chapter |
| --- | --- |
| [00:00](https://youtu.be/j6G-9dzPNBk) | The night the site fell |
| [01:36](https://youtu.be/j6G-9dzPNBk?t=96) | What the cloud is |
| [04:57](https://youtu.be/j6G-9dzPNBk?t=297) | Who manages what: IaaS, PaaS, SaaS |
| [08:38](https://youtu.be/j6G-9dzPNBk?t=518) | The bill: how you pay on AWS |
| [13:02](https://youtu.be/j6G-9dzPNBk?t=782) | Regions and Availability Zones |
| [16:29](https://youtu.be/j6G-9dzPNBk?t=989) | Lab 0: open and secure your account |
| [19:28](https://youtu.be/j6G-9dzPNBk?t=1168) | Security: IAM and shared responsibility |
| [24:56](https://youtu.be/j6G-9dzPNBk?t=1496) | Your private network: VPC |
| [31:48](https://youtu.be/j6G-9dzPNBk?t=1908) | Compute: EC2, Lambda and containers |
| [37:18](https://youtu.be/j6G-9dzPNBk?t=2238) | Storage: S3 and EBS |
| [41:31](https://youtu.be/j6G-9dzPNBk?t=2491) | Databases: RDS and DynamoDB |
| [45:34](https://youtu.be/j6G-9dzPNBk?t=2734) | Load balancing and Auto Scaling |
| [50:32](https://youtu.be/j6G-9dzPNBk?t=3032) | Review and next step |

## Hands-on labs

| Lab | Topic | Video |
| --- | --- | --- |
| 0 | Open and secure your account | in the lesson at [16:29](https://youtu.be/j6G-9dzPNBk?t=989) |
| 1 | Users, groups and access tests with IAM | [Watch Lab 1](https://youtu.be/4CKBNuoGplA) |
| 2 | A private network with VPC | in preparation |
| 3 | A web server on EC2 ([startup script](#lab-3-script)) | in preparation |
| 4 | A disk and its snapshot with EBS | in preparation |
| 5 | A MySQL database on RDS | in preparation |
| 6 | Load balancing and Auto Scaling | in preparation |

Each lab video has English and Arabic audio. To switch, open **Settings**, then **Audio track** in the YouTube player. New videos are added to the [English course playlist](https://www.youtube.com/playlist?list=PLBFtFoC2Y2tI).

<a id="lab-3-script"></a>

### Lab 3: startup script for the web server

Step 8 of the lab asks for this script. When you launch the EC2 instance, open **Advanced details**, scroll down to **User data** and paste all of it, starting from the `#!/bin/bash` line.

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

It installs the Apache web server and publishes one page that shows the size of the disk as Linux sees it. The page updates each time the server starts, so you can compare the size before and after you make the disk bigger. The script is written for Amazon Linux 2023.

## About the lesson

Written by Dr. Basel Magableh. Both voices are AI-generated: in the English lesson the narrator is a stock AI voice, and in the Arabic lesson it is an AI version of Dr. Basel's own voice. The lab videos use the AI version of Dr. Basel's voice in both languages. Hala is an AI character. Dr. Basel teaches computer science at the Technological University in Dublin.

This is an independent lesson. It is not made, sponsored or endorsed by Amazon Web Services or AWS Academy. AWS and its service names are trademarks of Amazon.com, Inc. or its affiliates. The store is a teaching case and its numbers are illustrative. Prices and offers change, so check the AWS website before you decide anything.
