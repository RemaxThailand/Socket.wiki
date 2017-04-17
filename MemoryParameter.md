สารบัญ
=================

  * [member](#member)
  * [system](#system)


**member**
======
id
----
username
----
ข้อมูล Username ของผู้ใช้งานในระบบ (ใช้ในขั้นตอนการ Login)

_ตัวอย่างข้อมูล_

<pre>
user1: { password: '1234', id: 'm1' },
user2: { password: '5678', id: 'm2' }
</pre>


File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadMember)

***


**system**
======
ข้อมูลหลัก
----
ข้อมูลระบบต่างๆ ที่สามารถเรียกใช้ API ได้

_ตัวอย่างข้อมูล_
<pre>
a1:
   { secretKey: 'abc123',
     name: 'System Name',
     description: 'System Description' }
</pre>

origin
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบ Domain ต้นทาง

_ตัวอย่างข้อมูล_

<pre>
origin: { 'https://www.allowed-website.com': { id: 'a1' } }
</pre>

key
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบจาก API Key

_ตัวอย่างข้อมูล_

<pre>key: { 'AABBCC': { id: 'a1' } }</pre>


File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadSystem)

***