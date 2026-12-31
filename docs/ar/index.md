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
| 4 | قرص ونسخة منه باستخدام EBS ([ملفات التدريب](#lab-4-files)) | قيد الإعداد |
| 5 | قاعدة بيانات MySQL على RDS ([ملفات التدريب](#lab-5-files)) | قيد الإعداد |
| 6 | موازنة الأحمال والتوسع التلقائي ([ملفات التدريب](#lab-6-files)) | قيد الإعداد |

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

<a id="lab-4-files"></a>

### المختبر الرابع: ملف التدريب على قرص EBS

يكتب هذا البرنامج طلبًا على قرص جديد، ثم يقرؤه من قرص استُعيد من نسخة (Snapshot). اضغط على اسم الملف لعرضه.

**تحذير:** يهيّئ الخادم الكاتب القرص الذي تحدده ويمسح ما عليه. لا تستخدم أبدًا قرص النظام أو قرصًا عليه بيانات.

<details markdown="1">
<summary><code>disk-demo.sh</code></summary>

```bash
#!/bin/bash
set -euo pipefail
exec >/dev/console 2>&1
trap 'echo "LAB04 stopped safely at line $LINENO"' ERR
role=REPLACE_ROLE
volume=REPLACE_VOLUME_ID
[[ "$role" == writer || "$role" == reader ]]
[[ "$volume" =~ ^vol-[0-9a-f]{17}$ ]]
serial=${volume/-/}
for i in {1..120}; do
  disk=$(lsblk -dnpo NAME,SERIAL | awk -v id="$serial" '$2==id {print $1}')
  [[ -n "$disk" ]] && break
  sleep 5
done
[[ "$disk" =~ ^/dev/nvme[0-9]+n1$ && -b "$disk" ]]
[[ $(blockdev --getsize64 "$disk") == 1073741824 ]]
[[ $(lsblk -nrpo NAME "$disk" | wc -l) == 1 ]]
[[ -z $(lsblk -nrpo MOUNTPOINTS "$disk" | tr -d '[:space:]') ]]
echo "LAB04 $role disk $serial"
mkdir -p /mnt/orders
if [[ $role == writer ]]; then
  signatures=$(wipefs --noheadings --output TYPE "$disk")
  [[ -z "$signatures" ]]
  # Before launch, check this detached disk's snapshot shows 0 written bytes.
  [[ "$volume" == "REPLACE_VERIFIED_EMPTY_ID" ]]
  echo "LAB04 verified empty snapshot REPLACE_CHECK_ID"
  mkfs.ext4 -q "$disk"
  mount -o nodev,nosuid,noexec "$disk" /mnt/orders
  echo 'EID-104 | Chocolate cake | 1' > /mnt/orders/order.txt
  sync
else
  [[ $(blkid -s TYPE -o value "$disk") == ext4 ]]
  mount -o ro,noload,nodev,nosuid,noexec "$disk" /mnt/orders
fi
cat /mnt/orders/order.txt
umount /mnt/orders
echo "LAB04 $role unmounted $serial"
```

</details>

1. اعمل في شبكة VPC منفصلة للتدريب مع إغلاق SSH. استخدم Amazon Linux 2023 على خادم من نوع Nitro. اجعل الخادم الكاتب والقرص الجديد (gp3 بحجم 1 GiB) والخادم القارئ في منطقة التوافر نفسها.
2. أنشئ قرصًا جديدًا مشفّرًا وفارغًا وسجّل معرّفه. قبل وصله بأي خادم، خذ منه نسخة وتأكد أن النسخة المكتملة تُظهر صفر بايت مكتوب. إن لم تستطع التأكد فتوقف.
3. في نسخة من البرنامج، ضع `writer` مكان `REPLACE_ROLE`. وضع معرّف القرص الجديد مكان `REPLACE_VOLUME_ID` ومكان `REPLACE_VERIFIED_EMPTY_ID`. وضع معرّف النسخة الفارغة مكان `REPLACE_CHECK_ID`. القيمة الأخيرة تسجّل فحصك فقط، فالبرنامج لا يسأل AWS عن النسخة.
4. الصق البرنامج في **User data** وشغّل الخادم الكاتب، ثم صِل القرص خلال عشر دقائق. ابحث في سجل النظام عن `EID-104` وعن رسالة `unmounted`. إذا ظهرت رسالة `stopped safely` فراجع القيم التي أدخلتها.
5. خذ نسخة من القرص بعد فصله عن نظام الملفات، وأنشئ منها قرصًا آخر. في نسخة جديدة من البرنامج استخدم `reader` ومعرّف القرص المستعاد. صِل القرص المستعاد وحده بالخادم القارئ، ثم ابحث عن `EID-104` في سجل نظامه.
6. احذف خوادم التدريب وأقراصه والنسختين والشبكة، وتحقق من كل معرّف قبل الحذف.

<a id="lab-5-files"></a>

### المختبر الخامس: ملفات التدريب على قاعدة بيانات RDS

هذه الملفات الثلاثة تطبيق طلبات صغير يعمل مع قاعدة بيانات MySQL الخاصة. احفظها كلها في مجلد واحد ولا تغيّر أسماءها.

<details markdown="1">
<summary><code>prepare.sql</code></summary>

```sql
USE store;
CREATE TABLE orders (order_no VARCHAR(20) PRIMARY KEY,item VARCHAR(80) NOT NULL);
CREATE USER 'order_app'@'10.45.0.0/255.255.0.0' IDENTIFIED BY RANDOM PASSWORD REQUIRE SSL;
GRANT SELECT, INSERT, DELETE ON store.orders TO 'order_app'@'10.45.0.0/255.255.0.0';
```

</details>

<details markdown="1">
<summary><code>shop.py</code></summary>

```python
"""Run from this directory after starting the lab Session Manager tunnel."""
import getpass, json, pathlib, re, socket
from http.server import HTTPServer,BaseHTTPRequestHandler
import pymysql
P=pathlib.Path(__file__).parent
host=input("Private lab endpoint without port: ").strip()
if not re.fullmatch(r"store-orders-05[.][a-z0-9-]+[.]us-east-1[.]rds[.]amazonaws[.]com",host):
 raise SystemExit("Check your lab endpoint and region.")
pw=getpass.getpass("order_app password: ")
normal=socket.create_connection
def tunnel(a,*args,**kw):
 return normal(('127.0.0.1',13306) if a==(host,3306) else a,*args,**kw)
socket.create_connection=tunnel
def connect(user,pw):
 return pymysql.connect(host=host,user=user,password=pw,database='store',ssl_ca='global-bundle.pem',ssl_verify_cert=True,ssl_verify_identity=True,connect_timeout=8,autocommit=True)

def session():
 global db,cur,tls,num
 db=connect('order_app',pw)
 cur=db.cursor();cur.execute("SHOW SESSION STATUS LIKE 'Ssl_cipher'");tls=cur.fetchone()[1];assert tls
 cur.execute("SELECT CONNECTION_ID()");num=cur.fetchone()[0]
session()
class API(BaseHTTPRequestHandler):
 def log_message(self,*a):pass
 def do_GET(self):
  if self.headers.get('Host')!='127.0.0.1:17405' or self.path!='/':return self.send_error(404)
  self.reply((P/'orders.html').read_bytes(),'text/html; charset=utf-8')
 def reply(self,b,m):
  self.send_response(200);self.send_header('Content-Type',m);self.send_header('Cache-Control','no-store');self.send_header('X-Frame-Options','DENY');self.end_headers();self.wfile.write(b)
 def do_POST(self):
  if self.headers.get('Origin')!='http://127.0.0.1:17405' or self.headers.get('Host')!='127.0.0.1:17405' or self.path!='/orders' or int(self.headers['Content-Length'])>200:return self.send_error(403)
  a=json.loads(self.rfile.read(int(self.headers['Content-Length'])))
  op=a[0];msg='Connected';rows=None
  if op=='Close':db.close();msg='Connection closed'
  if op=='Open' and not db.open:session()
  if op=='Save' and a==['Save','EID-105','Eid gift box']:
   cur.execute('INSERT INTO orders(order_no,item) VALUES(%s,%s)',tuple(a[1:]));msg=str(cur.rowcount)+' row saved'
  if op=='Remove':
   cur.execute("DELETE FROM orders WHERE order_no='EID-105'");msg=str(cur.rowcount)+' row removed'
  if op in ['List','Save','Remove']:
   cur.execute('SELECT order_no,item FROM orders ORDER BY order_no');rows=cur.fetchall()
   if op=='List':msg=str(len(rows))+' orders' if len(rows)!=1 else '1 order'
  print(op,msg,num,flush=True)
  self.reply(json.dumps(dict(msg=msg,rows=rows,info=f'MySQL   /   session {num}   /   {tls}' if db.open else 'Offline')).encode(),'application/json')
print('Open http://127.0.0.1:17405/ in this browser',tls,flush=True)
HTTPServer(('127.0.0.1',17405),API).serve_forever()
```

</details>

<details markdown="1">
<summary><code>orders.html</code></summary>

```html
<!doctype html><meta charset=utf-8><title>AWS Lab 05 • Store orders</title>
<style>body{background:#edf4f7;color:#112e43;font:26px system-ui;margin:54px auto;width:1380px}header,section,nav,p{display:flex;align-items:center;justify-content:space-between}small{color:#006956;font-weight:650;letter-spacing:1px}h1{font-size:52px;margin:12px 0 24px}main{background:white;border:1px solid #c8d7e1;border-radius:20px;box-shadow:0 10px 24px #1034500b;padding:38px}button,input{font:600 24px system-ui;padding:13px 27px;background:white;color:#193e59;border:2px solid #bacbd8;border-radius:12px;cursor:pointer;margin-right:10px}button:hover{background:#daecf3}button:first-child{background:#ffbc49;border-color:#ffbc49;color:#122739}button:disabled{opacity:.42}p{padding:18px 22px;background:#e5f7f3;color:#026c5a;font-weight:600;border-radius:10px}section{padding:16px 24px;border-bottom:1px solid #c9d8e1}section>*{width:33%}article{padding:28px 22px;color:#496578}input{width:380px;cursor:text}label{display:inline-grid;gap:12px;margin:22px}</style>
<header><small>DUBAI STORE　 /　 ORDERS</small><small id=info></small></header><h1>Gift box orders</h1>
<main><nav><div><button onclick="run('List')">List orders</button><button onclick="add()">Add order</button><button id=del disabled onclick="run('Remove')">Remove EID-105</button></div><button id=quit onclick="run('Close')">Close app</button></nav>
<p id=msg></p><div id=area></div></main>
<script>
function add(){msg.textContent='New order';area.innerHTML='<label>Order number<input id=no autocomplete=off></label><label>Item<input id=item autocomplete=off></label><button id=save>Save order</button>';save.onclick=()=>run('Save',no.value,item.value)}
async function run(op,...args){let r=await fetch('/orders',{method:'POST',body:JSON.stringify([op,...args])}),a=await r.json();info.textContent=a.info;msg.textContent=a.msg;del.disabled=!a.rows?.length;
if(op==='Close'){document.querySelector('main').innerHTML='<p>MySQL connection closed</p><button onclick="location.reload()">Reopen app</button>';return}
area.innerHTML='<section><b>Order number</b><b>Item</b><b>Database</b></section>';if(!a.rows?.length)area.innerHTML+='<article>'+(a.rows?'No orders found':'Select List orders to read from MySQL')+'</article>';else for(let row of a.rows){let el=document.createElement('section');for(let s of [...row,'store.orders']){let b=document.createElement('span');b.textContent=s;el.append(b)}area.append(el)}}
run('Open')
</script>
```

</details>

1. اتبع الفيديو لإنشاء قاعدة البيانات الخاصة `store-orders-05` في المنطقة `us-east-1`، مع قاعدة أولية باسم `store`، داخل شبكة VPC للمختبر نطاقها `10.45.0.0/16`. تحتاج أيضًا إلى خادم التطبيق مع Session Manager. لا يقبل المنفذ 3306 إلا مجموعة حماية التطبيق.
2. بحساب مدير قاعدة البيانات، شغّل `prepare.sql` مرة واحدة على قاعدة `store` الفارغة، عبر اتصال MySQL يتحقق من شهادة TLS. يعرض MySQL كلمة مرور عشوائية لحساب `order_app` المحدود. احتفظ بها لنفسك، ولا تضع كلمة مرور المدير في `shop.py` أبدًا.
3. على حاسوبك، ثبّت AWS CLI وإضافة Session Manager، وسجّل الدخول بحساب التدريب الخاص بك. ضع معرّف خادم التطبيق مكان `INSTANCE_ID` وعنوان قاعدة البيانات الخاص مكان `HOST`، وأبقِ نافذة الأوامر هذه مفتوحة:

   ```bash
   aws ssm start-session --region us-east-1 --target INSTANCE_ID --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters '{"host":["HOST"],"portNumber":["3306"],"localPortNumber":["13306"]}'
   ```

4. احفظ [ملف شهادات Amazon RDS](https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem) باسم `global-bundle.pem` في المجلد نفسه. افتح نافذة أوامر ثانية هناك وشغّل الأوامر التالية. على Windows استخدم `.venv\Scripts\python` بدل `.venv/bin/python`.

   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install 'PyMySQL[rsa]'
   .venv/bin/python shop.py
   ```

5. أدخل عنوان قاعدة البيانات وكلمة مرور `order_app` عند الطلب، ثم افتح `http://127.0.0.1:17405/` في المتصفح.
6. اضغط **List orders**. أضف الطلب `EID-105` والصنف `Eid gift box` كما هما مكتوبان تمامًا. أغلق التطبيق ثم افتحه واعرض الطلبات مجددًا: الطلب ما زال موجودًا، ورقم الجلسة تغيّر.
7. احذف `EID-105`، وأوقف نافذتي الأوامر بالضغط على Ctrl+C، وأكمل خطوات الحذف في الفيديو. قد تكلّفك قاعدة البيانات مالًا ما دامت موجودة.

<a id="lab-6-files"></a>

### المختبر السادس: ملف التدريب على التوسع التلقائي

يحوّل هذا البرنامج خادم التجهيز إلى متجر المختبر. يثبّت nginx وصفحة لفحص السلامة واختبار زيارات مدته خمس دقائق.

<details markdown="1">
<summary><code>builder.sh</code></summary>

```bash
#!/bin/bash
set -euo pipefail
exec >/dev/console 2>&1
dnf install -y nginx
cat > /etc/nginx/default.d/store.conf <<'NGINX'
location = /health { default_type text/plain; return 200 "ok\n"; }
location = /label { default_type text/plain; add_header Cache-Control no-store; return 200 "$hostname\n"; }
NGINX
cat >/usr/share/nginx/html/index.html <<'HTML'
<!doctype html><html lang="en"><meta charset="utf-8"><title>Dubai Store | Lab 06</title>
<style>body{background:#081828;color:#f1f6fa;font:24px system-ui;margin:4% auto;width:min(760px,85%)}h1{font-size:64px;margin:12px 0}small,strong{color:#61e1c4}button{background:#ffbe4e;color:#081828;border:0;border-radius:8px;padding:14px 20px;font:bold 20px system-ui;margin-right:15px}button:disabled{opacity:.5}section{border-block:1px solid #365369;padding:25px 0;margin:32px 0}#servers{white-space:pre-line}</style>
<small>LAB 06 &nbsp; / &nbsp; AUTO SCALING</small><h1>Dubai store</h1>
<p>Watch the servers share requests during the Eid rush.</p>
<section>Responses by server<p id="servers"></p><strong id="statusLine">Ready</strong></section>
<button id="startTest">Start 5-minute test</button><button id="endTest" disabled>Stop</button>
<p>2 requests per second · 600 maximum · same server pool only</p>
<script>
const counts=new Map();let timer,n=0,deadline=0;
async function sample(){
 try{const response=await fetch('/label',{cache:'no-store',redirect:'error',signal:AbortSignal.timeout(3000)});
 if(!response.ok)throw Error();
 const id=(await response.text()).trim().slice(-16);
 counts.set(id,(counts.get(id)||0)+1);
 servers.textContent=[...counts].map(([k,v])=>k+'   ·   '+v).join('\n')
 }catch{statusLine.textContent='Request failed';stopTest()}
}
function stopTest(){clearInterval(timer);endTest.disabled=true;startTest.disabled=false}
startTest.onclick=()=>{startTest.disabled=true;endTest.disabled=false;n=0;counts.clear();deadline=Date.now()+300000;
 timer=setInterval(()=>{if(n>=600||Date.now()>deadline){stopTest();return}
 statusLine.textContent='Requests sent   '+(++n)+' / 600';sample()},500)};
endTest.onclick=stopTest;window.addEventListener('pagehide',stopTest);sample();
</script></html>
HTML
nginx -t
systemctl enable --now nginx
curl -fsS http://localhost/health
echo 'LAB06 local health confirmed'
```

</details>

1. استخدم شبكة VPC للمختبر فيها شبكتان فرعيتان عامتان وشبكتان خاصتان، وأبقِ SSH مغلقًا. اجعل `store-entry-06` تقبل HTTP من عنوان IPv4 الخاص بك فقط مع `/32`، واجعل المجموعة الخاصة تقبل HTTP من تلك المجموعة وحدها. مجموعة خادم التجهيز بلا قواعد دخول.
2. الصق البرنامج في **User data** لخادم التجهيز. يحتاج الخادم إلى اتصال صادر بالإنترنت لتثبيت nginx. انتظر ظهور `LAB06 local health confirmed` في سجل النظام قبل إنشاء الصورة.
3. استخدم هذه الصورة في قالب التشغيل. اجعل فحص السلامة في `store-pool-06` على المسار `/health` والمنفذ 80، ووجّه مستمع `store-alb-06` إليها. ضع `store-fleet-06` في الشبكات الخاصة، بحد أدنى 1 وعدد مطلوب 1 وحد أقصى 2.
4. تأكد من وجود سياسة تتبّع واحدة (target tracking) قيمتها 60 طلبًا لكل خادم في الدقيقة، ولا تضفها إلا إن كانت غير موجودة. انتظر خادمًا سليمًا واحدًا ثم افتح صفحة المتجر.
5. شغّل اختبار الدقائق الخمس مرة واحدة. يتوقف وحده بعد خمس دقائق أو 600 طلب. راقب الإنذار وتبويب **Activity**. عندما يصبح الخادمان سليمين، حدّث الصفحة عدة مرات لمقارنة أسماء الخوادم.
6. اترك المتجر دون زيارات حتى يعود إلى خادم واحد. ثم احذف مجموعة التوسع وموازن الأحمال ومجموعة الأهداف والقالب وخادم التجهيز والصورة ونسختها وشبكة المختبر، وابحث عن أقراص متبقية. يكلّفك موازن الأحمال مالًا ما دام موجودًا.

## عن الدرس

كتب الدرس د. باسل مقابلة. الصوتان مولّدان بالذكاء الاصطناعي: صوت الراوي في الدرس العربي نسخة بالذكاء الاصطناعي من صوت د. باسل نفسه، وفي الدرس الإنجليزي صوت جاهز مولّد. أما فيديوهات المختبرات فصوتها باللغتين نسخة بالذكاء الاصطناعي من صوت د. باسل. وهلا شخصية بالذكاء الاصطناعي. يدرّس د. باسل علوم الحاسوب في الجامعة التكنولوجية في دبلن.

هذا درس مستقل، لم تنتجه Amazon Web Services ولا AWS Academy ولا ترعاه أي منهما. AWS وأسماء خدماتها علامات تجارية لشركة Amazon.com أو الشركات التابعة لها. المتجر حالة تعليمية وأرقامه للتوضيح. الأسعار والعروض تتغير، فراجع موقع AWS قبل أي قرار.

</div>
