สารบัญ
=================

  * [member](#member) : ข้อมูลผู้ใช้งานในระบบ
  * [system](#system) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน API
  * [systemAccess](#systemaccess) : ข้อมูลการอนุญาตให้เรียกใช้งาน Module ต่างๆ ในระบบ
  * [i18n](#i18n) : ภาษาที่ใช้ในระบบ
  * [screenMapping](#screenmapping) : สิทธิ์การใช้งานเมนูต่างๆ


**member**
======
id
----
ข้อมูลหลักของผู้ใช้งานในระบบ

_ตัวอย่างข้อมูล_

<pre>
id:{
  'm1':{
    id:'m1',
    firstname:'ชื่อจริง',
    lastname:'นามสกุล',
    nickname:'ชื่อเล่น',
    gender:'0',
    username:'rmx001',
    email:'m1@gmail.com',
    mobile:'0987654321',
    memberType:'member',
    loginCount:99,
    loginDate:'2017-04-17 10:23:18',
    updateDate:'2017-04-07 15:32:32',
    registerDate:'2010-01-05 03:36:57',
    allowMultipleLogin:false,
    ...
  },
  ...
}
</pre>

username
----
ข้อมูล Username ของผู้ใช้งานในระบบ (ใช้ในขั้นตอนการ Login)

_ตัวอย่างข้อมูล_

<pre>
username:{
  user1:{
    password:'1234',
    id:'m1'
  },
  user2:{
    password:'5678',
    id:'m2'
  },
  ...
}
</pre>


File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadMemberData)

***


**system**
======
ข้อมูลหลัก
----
ข้อมูลระบบต่างๆ ที่สามารถเรียกใช้ API ได้

_ตัวอย่างข้อมูล_
<pre>
a1:{
  secretKey:'abc123',
  name:'System Name',
  description:'System Description'
}
</pre>

origin
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบ Domain ต้นทาง

_ตัวอย่างข้อมูล_

<pre>
origin:{
  'https://www.allowed-website.com':{
    id:'a1'
  },
  ...
}
</pre>

key
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบจาก API Key

_ตัวอย่างข้อมูล_
<pre>
key:{
  'AABBCC':{
    id:'a1'
  },
  ...
}
</pre>


File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadSystemData)

***

**systemAccess**
======
ข้อมูลการอนุญาตให้เรียกใช้งาน Module ต่างๆ ในระบบ

_ตัวอย่างข้อมูล_
<pre>
{
  'S1-member-basicInfo':{
    allow:true,
    callCount:'34',
    callDate:    Wed Apr 19 2017 15:05:00    GMT+0700 (ICT)
  },
  'S1-member-login':{
    allow:true,
    callCount:'42',
    callDate:    Mon Apr 17 2017 23:07:00    GMT+0700 (ICT)
  },
  ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadSystemAccessData)

***

**i18n**
======
ภาษาที่ใช้ในระบบ

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadi18nData)

***

**screenMapping**
======
สิทธิ์การใช้งานเมนูต่างๆ

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)
