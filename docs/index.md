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
| 4 | A disk and its snapshot with EBS ([practice files](#lab-4-files)) | in preparation |
| 5 | A MySQL database on RDS ([practice files](#lab-5-files)) | in preparation |
| 6 | Load balancing and Auto Scaling ([practice files](#lab-6-files)) | in preparation |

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

<a id="lab-4-files"></a>

### Lab 4: practice file for the EBS disk

This script writes an order to a new disk, then reads it back from a disk restored from a snapshot. Open the file name to see it.

**Warning:** the writer formats the disk you give it. Never use a root disk or a disk that holds data.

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

1. Work in a separate practice VPC with SSH closed. Use Amazon Linux 2023 on a Nitro instance. Keep the writer server, the new 1 GiB gp3 disk and the reader server in the same Availability Zone.
2. Create a new, encrypted, empty disk and note its volume ID. Before you attach it, take a snapshot and check that the finished snapshot shows zero written bytes. If you can't confirm that, stop.
3. In a copy of the script, replace `REPLACE_ROLE` with `writer`. Put the new disk's ID in both `REPLACE_VOLUME_ID` and `REPLACE_VERIFIED_EMPTY_ID`. Put the empty snapshot's ID in `REPLACE_CHECK_ID`. That last value only records your check, because the script doesn't ask AWS about the snapshot.
4. Paste the script into **User data**, launch the writer and attach the disk within ten minutes. Look for `EID-104` and the unmounted message in the system log. If the script says it stopped safely, check your values again.
5. Take a snapshot of the unmounted disk and create a different disk from it. In a fresh copy of the script, use `reader` and the restored disk's ID. Attach only the restored disk to the reader, then find `EID-104` in its system log.
6. Delete the practice servers, disks, both snapshots and the network. Check every ID first.

<a id="lab-5-files"></a>

### Lab 5: practice files for the RDS database

These three files are a small order app for the private MySQL database. Save all of them in one folder and keep their names.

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

1. Follow the video to create the private database `store-orders-05` in `us-east-1`, with the initial database `store`, in a lab VPC that uses `10.45.0.0/16`. You also need the application server with Session Manager. Port 3306 accepts only the application's security group.
2. As the database administrator, run `prepare.sql` once on the empty `store` database, over a MySQL connection that checks the TLS certificate. MySQL shows a random password for the limited `order_app` login. Keep it private, and never put the administrator password in `shop.py`.
3. On your computer, install the AWS CLI and the Session Manager plugin, and sign in with your own practice profile. Replace `INSTANCE_ID` with the application server's ID and `HOST` with the private database endpoint, then keep this terminal open:

   ```bash
   aws ssm start-session --region us-east-1 --target INSTANCE_ID --document-name AWS-StartPortForwardingSessionToRemoteHost --parameters '{"host":["HOST"],"portNumber":["3306"],"localPortNumber":["13306"]}'
   ```

4. Save the [Amazon RDS certificate file](https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem) as `global-bundle.pem` in the same folder. Open a second terminal there and run these commands. On Windows, use `.venv\Scripts\python` instead of `.venv/bin/python`.

   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install 'PyMySQL[rsa]'
   .venv/bin/python shop.py
   ```

5. Enter the endpoint and the `order_app` password when asked, then open `http://127.0.0.1:17405/` in your browser.
6. Choose **List orders**. Add order `EID-105` with the item `Eid gift box`, exactly as written. Close the app, reopen it and list again: the order is still there, and the session number has changed.
7. Remove `EID-105`, stop both terminals with Ctrl+C and finish the clean-up in the video. The database can cost money while it exists.

<a id="lab-6-files"></a>

### Lab 6: practice file for Auto Scaling

This script turns the builder server into the lab store. It installs nginx, a health check page and a five-minute traffic test.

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

1. Use the lab VPC with two public and two private subnets, and keep SSH closed. Let `store-entry-06` accept HTTP only from your own IPv4 address with `/32`. Let the private group accept HTTP only from that entry group. The builder's group has no inbound rules.
2. Paste the script into the builder's **User data**. The builder needs outbound internet access to install nginx. Wait for `LAB06 local health confirmed` in the system log before you make the image.
3. Use that image in the launch template. Set the health check of `store-pool-06` to `/health` on port 80, and send the `store-alb-06` listener to it. Put `store-fleet-06` in the private subnets, with minimum 1, desired 1 and maximum 2.
4. Check that there is one target tracking policy, for 60 requests per target per minute. Add it only if it is missing. Wait for one healthy target, then open the store page.
5. Start the five-minute test once. It stops by itself after five minutes or 600 requests. Watch the alarm and the **Activity** tab. When both servers are healthy, refresh the page a few times to compare the server names.
6. Leave the store idle until it returns to one server. Then delete the scaling group, load balancer, target group, template, builder, image, its snapshot and the lab network, and check for disks left behind. The load balancer costs money while it exists.

## About the lesson

Written by Dr. Basel Magableh. Both voices are AI-generated: in the English lesson the narrator is a stock AI voice, and in the Arabic lesson it is an AI version of Dr. Basel's own voice. The lab videos use the AI version of Dr. Basel's voice in both languages. Hala is an AI character. Dr. Basel teaches computer science at the Technological University in Dublin.

This is an independent lesson. It is not made, sponsored or endorsed by Amazon Web Services or AWS Academy. AWS and its service names are trademarks of Amazon.com, Inc. or its affiliates. The store is a teaching case and its numbers are illustrative. Prices and offers change, so check the AWS website before you decide anything.
