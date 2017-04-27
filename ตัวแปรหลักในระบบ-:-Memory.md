สารบัญ
=================

  * [member](#member) : ข้อมูลผู้ใช้งานในระบบ
  * [memberType](#membertype) : ข้อมูลประเภทผู้ใช้งานในระบบ
  * [memberScreen](#memberscreen) : ข้อมูลเมนูการใช้งานแยกตามประเภทผู้ใช้งานในระบบ
  * [system](#system) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน API
  * [systemAccess](#systemaccess) : ข้อมูลการอนุญาตให้เรียกใช้งาน Module ต่างๆ ในระบบ
  * [i18n](#i18n) : ภาษาที่ใช้ในระบบ
  * [screen](#screen) : สิทธิ์การใช้งานเมนูต่างๆ


**member**
======
ข้อมูลของผู้ใช้งานในระบบ

_ตัวอย่างข้อมูล_

<pre>
{
  company1:{
    memberId1:{
      allowMultipleLogin:false,
      firstname:'ชื่อจริง',
      lastname:'นามสกุล',
      nickname:'ชื่อเล่น',
      gender:0,
      username:'rmx001',
      email:'memberId1@gmail.com',
      mobile:'0987654321',
      memberType:'member',
      loginCount:99,
      active:true,
      loginDate:"2017-04-27 12:59:42",
      updateDate:"2017-04-26 17:01:49",
      registerDate:"2014-11-05 03:36:57"
    },
    memberId2:{
      ...
    },
    ...
    username:{
      rmx001:{
        password:"1234",
        id:"memberId1"
      },
      ...
    }
  },
  company2:{
    ...
  },
  ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadMemberData)

***

**memberType**
=====
ข้อมูลประเภทผู้ใช้งานในระบบ

_ตัวอย่างข้อมูล_
<pre>
{
  "dev":9,
  "member":1,
  "guest":0,
  ...
}
</pre>
_จากตัวอย่าง ตัวเลข คือ ลำดับความสำคัญ_

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData
)
***

**memberScreen**
=====
ข้อมูลเมนูการใช้งานแยกตามประเภทผู้ใช้งานในระบบ

_ตัวอย่างข้อมูล_
<pre>
[
  {
    "screenGroup":"screenGroup1",
    "screen":"dashboard",
    "link":"/dashboard",
    "parent":"",
    "icon":"dashboard",
    "index":0
  },
  {
    "screenGroup":"screenGroup1",
    "screen":"product",
    "link":"/product",
    "parent":"",
    "icon":"cubes",
    "index":1
  },
  ...
]
</pre>

File ที่เกี่ยวข้อง
---
* [objects/member.js](../blob/master/objects/member.js) (exports.loadScreen
)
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
  description:'System Description',
  company:'company1'
}
</pre>

origin
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบ Domain ต้นทาง

_ตัวอย่างข้อมูล_

<pre>
origin:{
  'https://www.allowed-website.com':'a1',
  ...
}
</pre>
_จากตัวอย่าง ค่า **a1** คือ id ของระบบ_

key
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบจาก API Key

_ตัวอย่างข้อมูล_
<pre>
key:{
  'AABBCC':'a1',
  ...
}
</pre>
_จากตัวอย่าง ค่า **a1** คือ id ของระบบ_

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
  'W0001-member-basicInfo':false,
  'W0001-member-login':true,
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

_ตัวอย่างข้อมูล_
<pre>
{
  system1:{
    en:{
      Success:'Success',
      Username:'Username',
      Yes:'Yes',
    },
    ja:{
      Success:'成功',
      Username:'ユーザー名',
      Yes:'はい',
    },
    lo:{
      Success:'​ສໍາ​ເລັດ',
      Username:'ຊື່ຜູ້ໃຊ້',
      Yes:'ແມ່ນ',
    },
    th:{
      Success:'สำเร็จ',
      Username:'ชื่อผู้ใช้',
      Yes:'ใช่',
    },
    'zh-CN':{
      Success:'成功',
      Username:'用户名',
      Yes:'是',
    }
  },
  system2:{
    en:{
      Hello:'Hello'
    },
    ja:{
      Hello:'こんにちは'
    },
    lo:{
      Hello:'ສະບາຍດີ'
    },
    th:{
      Hello:'สวัสดี'
    },
    'zh-CN':{
      Hello:'你好'
    }
  }
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadi18nData)

***

**screen**
======
สิทธิ์การใช้งานเมนูต่างๆ

![](https://src.remaxthailand.co.th/img/web/wiki/socket/screenTree.png)

_ตัวอย่างข้อมูล_
<pre>
{
  "company1":{
    "system1":{
      "memberType1":{
        "screenGroup1":{
          "index":0,
          "child":{
            "mainScreen1":{
              "insert":false,
              "update":false,
              "delete":false,
              "index":0,
              "child":{
              }
            },
	    ...
          }
        }
      },
      "memberType2":{
        "screenGroup2":{
          "index":0,
          "child":{
            "mainScreen1":{
              "insert":true,
              "update":true,
              "delete":true,
              "index":0,
              "child":{
              }
            },
            "mainScreen2":{
              "insert":false,
              "update":false,
              "delete":false,
              "index":5,
              "child":{
                "screen1":{
                  "insert":true,
                  "update":true,
                  "delete":true,
                  "index":10
                },
		...
              }
            },
	    ...
          }
        },
	...
      },
      ...
    },
    ...
  },
  ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)
