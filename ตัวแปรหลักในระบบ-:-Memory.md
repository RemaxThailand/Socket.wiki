สารบัญ
=================

  * [system](#system) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน API
  * [systemAccess](#systemaccess) : ข้อมูลการอนุญาตให้เรียกใช้งาน Module ต่างๆ ในระบบ
  * [company](#company) : ข้อมูลบริษัท
  * [i18n](#i18n) : ภาษาที่ใช้ในระบบ
  * [member](#member) : ข้อมูลผู้ใช้งานในระบบ
  * [memberType](#membertype) : ประเภทสมาชิกในระบบ
  * [screenGroup](#screengroup) : กลุ่มของหน้าจอในระบบ
  * [screen](#screen) : หน้าจอในระบบ
  * [screenMapping](#screenmapping) : สิทธิ์การใช้งานเมนูต่างๆ แยกตามประเภทผู้ใช้งานในระบบ

**system**
======
ข้อมูลหลัก
----
ข้อมูลระบบต่างๆ ที่สามารถเรียกใช้ API ได้

_ตัวอย่างข้อมูล_
<pre>
system1:{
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
  'https://www.allowed-website.com':'system1',
  ...
}
</pre>
_จากตัวอย่าง ค่า **system1** คือ id ของระบบ_

key
----
การอนุญาตเข้าสู่ระบบโดยตรวจสอบจาก API Key

_ตัวอย่างข้อมูล_
<pre>
key:{
  'AABBCC':'system1',
  ...
}
</pre>
_จากตัวอย่าง ค่า **system1** คือ id ของระบบ_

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
  'system1-member-basicInfo':false,
  'system2-member-login':true,
  ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadSystemAccessData)

***

**company**
=====
ข้อมูลบริษัท

_ตัวอย่างข้อมูล_
<pre>
{
  'company1':{
    name:'Company 1',
    website:'https://www.company1.com',
    ...
  },
  'company2':{
    ...
  }
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadCompanyData)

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
      memberType:'memberType1',
      loginCount:99,
      active:true,
      loginDate:"2017-04-27 12:59:42",
      updateDate:"2017-04-26 17:01:49",
      registerDate:"2010-11-05 03:36:57"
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
ประเภทสมาชิกในระบบ

_ตัวอย่างข้อมูล_
<pre>
{
  "company1":{
    "role1":{
      "index":0,
      "active":true
    },
    ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)

***

**screenGroup**
=====
กลุ่มของหน้าจอในระบบ

_ตัวอย่างข้อมูล_
<pre>
{
  "system1":{
    "group1":{
      "name":"group-name",
      "index":0
    },
    "group2":{
      ...
    },
    ...
  }
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)

***

**screen**
=====
หน้าจอในระบบ

_ตัวอย่างข้อมูล_
<pre>
{
  "system1":{
    "screen1":{
      "link":"#",
      "icon":"remax"
    },
    "screen2":{
      ...
    },
    ...
  }
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)

***

**screenMapping**
======
สิทธิ์การใช้งานเมนูต่างๆ แยกตามประเภทผู้ใช้งานในระบบ

![](https://src.remaxthailand.co.th/img/web/wiki/socket/memberScreen.png)

_ตัวอย่างข้อมูล_
<pre>
{
  "company1":{
    "memberType1":{
      "index":0,
      "active":true,
      "system1":{
        "screenGroup1":{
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
                }
                "screen2":{
		  ...
		},
		...
              }
            },
	    "mainScreen3":{
	      ...
	    },
	    ...
          }
        },
        "screenGroup2":{
	  ...
	},
	...
      },
      "system2":{
        ...
      },
      ...
    },
    "memberType2":{
      ...
    },
    ...
  },
  "company2":{
    ...
  },
  ...
}
</pre>

File ที่เกี่ยวข้อง
---
* [objects/initial.js](../blob/master/objects/initial.js) (exports.loadScreenMappingData)