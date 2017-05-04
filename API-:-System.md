Action
=================

  * [**translate**](#translate) : แปลภาษาจาก Google Translate (ไม่เก็บข้อมูล)
  * [**i18nUpdate**](#i18nupdate) : แปลภาษาจาก Google Translate (เก็บข้อมูลลงในระบบ)
  * [**i18nData**](#i18ndata) : ข้อมูลภาษาที่ใช้ในระบบทั้งหมด
  * [**i18nMessage**](#i18nmessage) : แปลข้อความในภาษาที่ใช้ในระบบ
  * [**systemScreen**](#systemscreen) : ข้อมูลสิทธิ์การเข้าใช้งานหน้าจอต่างๆ ในระบบ
  * [**screenGroupUpdate**](#screengroupupdate) : เพิ่มหรือแก้ไขข้อมูลกลุ่มของเมนูหลักในระบบ
  * [**screenGroupDelete**](#screengroupdelete) : ลบข้อมูลกลุ่มของเมนูหลักในระบบ
  * [**screenUpdate**](#screenupdate) : เพิ่มหรือแก้ไขข้อมูลเมนูย่อยในระบบ
  * [**screenDelete**](#screendelete) : ลบข้อมูลเมนูย่อยในระบบ
  * [**memberScreenUpdate**](#memberscreenupdate) : เพิ่มหรือแก้ไขข้อมูลสิทธิ์การเข้าใช้งานหน้าจอต่างๆ
  * [**reload**](#reload) : สั่งให้ระบบทำการโหลดข้อมูลต่างๆ ในระบบใหม่อีกครั้ง

File ที่เกี่ยวข้อง
---
* [objects/system.js](../blob/master/objects/system.js)

***

**translate**
======
แปลภาษาจาก Google Translate (ไม่เก็บข้อมูล)

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **message** | ข้อความที่จะแปล |
| **from** | ภาษาต้นทางที่จะแปล |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'translate'
	, token: 'ABC123'
	, from: 'en'
	, message: 'Hello'
});
```

### ค่าที่ส่งกลับ
* [**api-system-translate**](#translate)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>
{
  en: 'Hello',
  lo: 'ສະບາຍດີ',
  th: 'สวัสดี',
  'zh-CN': '你好',
  ja: 'こんにちは'
}
</pre>

***

**i18nUpdate**
======
แปลภาษาจาก Google Translate (เก็บข้อมูลลงในระบบ)

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **message** | ข้อความที่จะแปล |
| **from** | ภาษาต้นทางที่จะแปล |
| [system] | ชื่อระบบ (ถ้าไม่ส่งค่ามา จะเป็นค่าระบบที่เรียกใช้งาน API) |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'i18nUpdate'
	, token: 'ABC123'
	, from: 'en'
	, message: 'Hello'
});
```

### ค่าที่ส่งกลับ
* [**api-system-i18nUpdate**](#i18nupdate)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

* [**updatei18n**](#i18nupdate) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบว่า มีข้อความ Update มาใหม่

_ตัวอย่างข้อมูล_
<pre>
{
  "system":"S1",
  "message":"Hello",
  "result":{
    "en":"Hello",
    "lo":"ສະບາຍດີ",
    "th":"สวัสดี",
    "zh-CN":"你好",
    "ja":"こんにちは"
  }
}
</pre>

***

**i18nData**
======
ข้อมูลภาษาที่ใช้ในระบบทั้งหมด

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **system** | ชื่อระบบที่จะใช้งาน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'i18nData'
	, token: 'ABC123'
	, system: 'socket'
});
```

### ค่าที่ส่งกลับ
* [**api-system-i18nData**](#i18ndata)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>
{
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
    Yes:'是'
  }
}
</pre>

***

**i18nMessage**
======
แปลข้อความในภาษาที่ใช้ในระบบ ถ้าคำใดไม่มีการแปลไว้ในระบบ ข้อความที่ส่งกลับจะเป็นค่า key ที่ส่งมา

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **key** | ข้อความที่จะแปล |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'i18nMessage'
	, token: 'ABC123'
	, key: 'Username'
});

```

### ค่าที่ส่งกลับ
* [**api-system-i18nMessage**](#i18nmessage)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>
{
  en:'Username',
  th:'ชื่อผู้ใช้',
  lo:'ຊື່ຜູ້ໃຊ້',
  ja:'ユーザー名',
  'zh-CN':'用户名'
}
</pre>

***

**systemScreen**
=====
ข้อมูลสิทธิ์การเข้าใช้งานหน้าจอต่างๆ ในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'systemScreen'
	, token: 'ABC123'
});
```

### ค่าที่ส่งกลับ
* [**api-system-systemScreen**](#systemscreen)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>
{
  "company":{
    "company1":{
      "name":"Remax (Thailand)",
      "website":"https://www.remaxthailand.co.th",
      ...
    },
    "company2":{
      ...
    },
    ...
  },
  "system":{
    "company1":[
      {
        "id":"system1",
        "name":"Remax Website"
      }
    ]
  },
  "role":{
    "company1":[
      {
        "role":"role1",
        "name":"ผู้เยี่ยมชม",
        "index":0,
        "active":true
      },
      {
        "role":"role2",
	...
      },
      ...
    ]
  },
  "screenGroup":{
    "system1":[
      {
        "id":"screenGroup1",
        "key":"screen-main",
        "name":"เมนูหลัก",
        "index":0
      },
      {
        "id":"group2",
	...
      },
      ...
    ]
  },
  "screen":{
    "system1":[
      {
        "id":"screen1",
        "name":"ชื่อหน้าจอ 1",
        "link":"#",
        "icon":"remax"
      },
      {
        "id":"screen2",
	...
      },
      ...
    ]
  },
  "screenMapping":{
    "company1":{
      "role1":{
        "system1":{
          "screenGroup1":{
            "child":{
              "screen1":{
                "insert":true,
                "update":true,
                "delete":true,
                "index":0,
                "child":{
                }
              },
	      ...
            }
          }
        }
      }
    }
  }
}
</pre>
***

**screenGroupUpdate**
======
เพิ่มหรือแก้ไขข้อมูลกลุ่มของเมนูหลักในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **id** | รหัสกลุ่มของเมนู |
| **en** | คำแปลชื่อเมนูภาษาอังกฤษ |
| **th** | คำแปลชื่อเมนูภาษาไทย |
| **lo** | คำแปลชื่อเมนูภาษาลาว |
| **ja** | คำแปลชื่อเมนูภาษาญี่ปุ่น |
| **cn** | คำแปลชื่อเมนูภาษาจีน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'screenGroupUpdate'
	, token: 'ABC123'
	, id: 'g3'
	, en: 'Hello'
	, th: 'สวัสดี'
	, lo: 'ສະບາຍດີ'
	, ja: '你好'
	, cn: 'こんにちは'
});
```

### ค่าที่ส่งกลับ
* [**api-system-screenGroupUpdate**](#screengroupupdate)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

* [**reload-memberScreen**](#screengroupupdate) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบ ให้ทำการโหลดเมนูใหม่

| ตัวแปร | ค่า |
| ------------- |-------------|
| **screen** | 'common' |

***

**screenGroupDelete**
======
ลบข้อมูลกลุ่มของเมนูหลักในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **id** | รหัสเมนู |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'screenGroupDelete'
	, token: 'ABC123'
	, id: 'g1'
});
````

### ค่าที่ส่งกลับ
* [**api-system-screenGroupDelete**](#screengroupdelete)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

***

**screenUpdate**
======
เพิ่มหรือแก้ไขข้อมูลเมนูย่อยในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **id** | รหัสของเมนู |
| **link** | URL ของเมนู |
| [**icon**](http://fontawesome.io/icons/) | [ไอคอน](http://fontawesome.io/icons/)ของเมนู |
| **en** | คำแปลชื่อเมนูภาษาอังกฤษ |
| **th** | คำแปลชื่อเมนูภาษาไทย |
| **lo** | คำแปลชื่อเมนูภาษาลาว |
| **ja** | คำแปลชื่อเมนูภาษาญี่ปุ่น |
| **cn** | คำแปลชื่อเมนูภาษาจีน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'screenUpdate'
	, token: 'ABC123'
	, id: 's7'
	, link: '/hello/world'
	, icon: 'heart'
	, en: 'Hello'
	, th: 'สวัสดี'
	, lo: 'ສະບາຍດີ'
	, ja: '你好'
	, cn: 'こんにちは'
});
```

### ค่าที่ส่งกลับ
* [**api-system-screenUpdate**](#screenupdate)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

* [**reload-memberScreen**](#screenupdate) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบ ให้ทำการโหลดหน้าจอใหม่

| ตัวแปร | ค่า |
| ------------- |-------------|
| **screen** | รหัสเมนูที่ทำการเพิ่มหรือแก้ไข |

* [**create-screen**](#screenupdate) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบว่า มีการเพิ่มเมนูเข้ามาในระบบใหม่

| ตัวแปร | ค่า |
| ------------- |-------------|
| **screen** | รหัสเมนูที่ทำการเพิ่มหรือแก้ไข |

***

**screenDelete**
======
ลบข้อมูลเมนูย่อยในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **id** | รหัสเมนู |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'screenDelete'
	, token: 'ABC123'
	, id: 's1'
});
```

### ค่าที่ส่งกลับ
* [**api-system-screenDelete**](#screendelete)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

* [**reload-memberScreen**](#screendelete) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบ ให้ทำการโหลดหน้าจอใหม่

| ตัวแปร | ค่า |
| ------------- |-------------|
| **screen** | รหัสเมนูที่ทำการลบ |

* [**delete-screen**](#screendelete) : ส่ง Trigger ไปบอกผู้ใช้งานในระบบว่า มีการลบเมนูออกจากระบบแล้ว

| ตัวแปร | ค่า |
| ------------- |-------------|
| **screen** | รหัสเมนูที่ทำการลบ |

***

**memberScreenUpdate**
=====
เพิ่มหรือแก้ไขข้อมูลสิทธิ์การเข้าใช้งานหน้าจอต่างๆ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **screen** | รหัสหน้าจอ |
| **role** | รหัสประเภทสมาชิก |
| **permission** | สิทธิ์การใช้งาน 4 หลัก (**VIUD**)<br />เช่น 1000 คือ **V**(ดู)=1, **I**(เพิ่ม)=0, **U**(แก้ไข)=0, **D**(ลบ)=0 |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'memberScreenUpdate'
	, token: 'ABC123'
	, screen: 'dashboard'
	, role: 'guest'
	, permission: '1010'
});
```

### ค่าที่ส่งกลับ
* [**api-system-memberScreenUpdate**](#memberscreenupdate)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **screen** | รหัสหน้าจอที่ทำการแก้ไข |
| **role** | รหัสประเภทสมาชิกที่ทำการแก้ไข |

***

**reload**
======
สั่งให้ระบบทำการโหลดข้อมูลต่างๆ ในระบบใหม่อีกครั้ง

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](./API-%3A-Member/#user-content-token) | [Token](./API-%3A-Member/#user-content-token) ที่ได้จากการ [Login](./API-%3A-Member/#login) |
| **data** | รหัสคำสั่งต่างๆ |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'system'
	, action: 'reload'
	, token: 'ABC123'
	, data: 'memberInfo'
});
```

### ค่าที่ส่งกลับ
* [**api-system-reload**](#reload)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |

***