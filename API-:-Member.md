Action
=================

  * [**login**](#login)
    > ตรวจสอบชื่อผู้ใช้งานและรหัสผ่าน เพื่อเข้าสู่ระบบ
  * [**basicInfo**](#basicinfo)
    > ข้อมูลทั่วไปของผู้ใช้งาน
  * [**role**](#role)
    > ข้อมูลสิทธิ์การใช้งานต่างๆ ในระบบ
  * [**roleChange**](#rolechange)
    > เปลี่ยนสิทธิ์การใช้งานในระบบ
  * [**screen**](#screen)
    > ข้อมูลหน้าจอระบบที่ผู้ใช้งานมีสิทธิ์ใช้งานได้
  * [**multipleLoginAllow**](#multipleloginallow)
    > อนุญาตให้มีการใช้งานในระบบต่อไปได้ หากมีการ Login โดยใช้ Username เดียวกัน
  * [**multipleLoginNotAllow**](#multipleloginnotallow)
    > ไม่อนุญาตให้มีการใช้งานในระบบต่อ หากมีการ Login โดยใช้ Username เดียวกัน

File ที่เกี่ยวข้อง
---
* [objects/member.js](../blob/master/objects/member.js)

***



**login**
======
ตรวจสอบชื่อผู้ใช้งานและรหัสผ่าน เพื่อเข้าสู่ระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| **username** | ชื่อผู้ใช้ |
| **password** | รหัสผ่าน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'login'
	, username: 'm01'
	, password: '1234'
});
```

### Error Code
* **MBR0001** : ไม่ได้กรอกข้อมูลชื่อผู้ใช้
* **MBR0002** : ไม่ได้กรอกข้อมูลรหัสผ่าน
* **MBR0003** : ไม่มีชื่อผู้ใช้นี้ในระบบ
* **MBR0004** : รหัสผ่านไม่ถูกต้อง

### ค่าที่ส่งกลับ
* [**api-member-login**](#login)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| <a href="#" id="token"><b>token</b></a> | ค่า token ที่เข้ารหัสแล้ว |

_ตัวอย่างการรับค่าที่ส่งกลับ_
```javascript
socket.on('api-member-login', function(data){
	alert('Login Success');
});
```


* [**alert-login**](#login)
     > แจ้งเตือนไปยังผู้ใช้งานที่ใช้ Username นี้ ในการเข้าสู่ระบบทุกๆ คน ว่ามีคนเข้าสู่ระบบซ้ำ โดยผู้ใช้งานอยู่สามารถอนุญาตให้ผู้ใช้งานที่ Login คนล่าสุด [ใช้งานต่อได้](#multipleloginallow) หรือ [ห้ามไม่ให้ใช้งาน](#multipleloginnotallow)ก็ได้

***

**basicInfo**
======
ข้อมูลทั่วไปของผู้ใช้งาน

**Required Field** : [token](#user-content-token)

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'basicInfo'
	, token: 'ABC123'
});
```

### Error Code
* **MBR0005** : ไม่พบข้อมูลผู้ใช้งานนี้ในระบบ

### ค่าที่ส่งกลับ
* [**api-member-basicInfo**](#basicinfo)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>
{
  "name":"Remax",
  "memberType":"Member"
}
</pre>

* [**logout**](#basicinfo)
     > ถ้าเจอ Error MBR0005 ให้ทำการ Logout ออกจากระบบ

_ตัวอย่างการรับค่าที่ส่งกลับ_
```javascript
socket.on('logout', function(data){
	logoutNow();
});
```

***

**role**
======
ข้อมูลสิทธิ์การใช้งานต่างๆ ในระบบ

**Required Field** : [token](#user-content-token)

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'role'
	, token: 'ABC123'
});
```

### Error Code
* **MBR0005** : ไม่พบข้อมูลผู้ใช้งานนี้ในระบบ

### ค่าที่ส่งกลับ
* [**api-member-role**](#basicinfo)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **memberType** | สิทธิ์การใช้งานที่ใช้งานอยู่ ณ ปัจจุบัน |
| **result** | &darr;&darr;&darr; |
<pre>
[
  {
    "role":"dealer",
    "text":"ดีลเลอร์"
  },
  {
    "role":"member",
    "text":"สมาชิกทั่วไป"
  }
]
</pre>

* [**reload-member-role**](#role)
     > สั่งให้ผู้ใช้ที่ใช้ Username เดียวกัน ทำการโหลดข้อมูลสิทธิ์การใช้งานต่างๆ ในระบบใหม่

* [**logout**](#role)
     > ถ้าเจอ Error MBR0005 ให้ทำการ Logout ออกจากระบบ

_ตัวอย่างการรับค่าที่ส่งกลับ_
```javascript
socket.on('logout', function(data){
	logoutNow();
});
```


***


**roleChange**
=======
เปลี่ยนสิทธิ์การใช้งานในระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](#user-content-token) | [Token](#user-content-token) ที่ได้จากการ [Login](#login) |
| **role** | ชื่อสิทธิ์ที่จะเปลี่ยนไปใช้งาน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'roleChange'
	, token: 'ABC123'
	, role: 'member'
});
```

### ค่าที่ส่งกลับ
* [**api-member-role**](#basicinfo)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **memberType** | สิทธิ์การใช้งานที่ใช้งานอยู่ ณ ปัจจุบัน |
| **result** | &darr;&darr;&darr; |
<pre>
[
  {
    "role":"dealer",
    "text":"ดีลเลอร์"
  },
  {
    "role":"member",
    "text":"สมาชิกทั่วไป"
  }
]
</pre>

* [**reload-member-role**](#role)
     > สั่งให้ผู้ใช้ที่ใช้ Username เดียวกัน ทำการโหลดข้อมูลสิทธิ์การใช้งานต่างๆ ในระบบใหม่

***

**screen**
========
ข้อมูลหน้าจอระบบที่ผู้ใช้งานมีสิทธิ์ใช้งานได้

| Required Field | รายละเอียด |
| ------------- |-------------|
| [**token**](#user-content-token) | [Token](#user-content-token) ที่ได้จากการ [Login](#login) |
| **role** | สิทธิ์การใช้งานที่ใช้งานอยู่ ณ ปัจจุบัน |

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'screen'
	, token: 'ABC123'
	, role: 'member'
});
```

### ค่าที่ส่งกลับ
* [**api-member-screen**](#screen)

| ตัวแปร | ค่า |
| ------------- |-------------|
| **success** | true, false |
| **result** | &darr;&darr;&darr; |
<pre>{
  "main-navigation":{
    "name":"เมนูหลัก",
    "list":[
      {
        "screen":"dashboard",
        "link":"/dashboard",
        "parent":"",
        "icon":"dashboard",
        "name":"ภาพรวมระบบ"
      },
      {
        "screen":"member-profile",
        "link":"/member/profile",
        "parent":"",
        "icon":"user-circle",
        "name":"ข้อมูลส่วนตัว"
      },
      {
        "screen":"product",
        "link":"/product",
        "parent":"",
        "icon":"cubes",
        "name":"สินค้า"
      }
    ]
  },
  "system-management":{
    "name":"จัดการระบบ",
    "list":[
      {
        "screen":"system-management",
        "link":"/system/management",
        "parent":"",
        "icon":"gear",
        "name":"จัดการระบบ"
      },
      {
        "screen":"manage-member",
        "link":"/manage/member",
        "parent":"system-management",
        "icon":"circle-o",
        "name":"ผู้ใช้งานในระบบ"
      }
    ]
  }
}</pre>

***

**multipleLoginAllow**
======
อนุญาตให้มีการใช้งานในระบบต่อไปได้ หากมีการ Login โดยใช้ Username เดียวกัน

**Required Field** : [token](#user-content-token)

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'multipleLoginAllow'
	, token: 'ABC123'
});
```

**ค่าที่ส่งกลับ** : ไม่มี

***


**multipleLoginNotAllow**
======
ไม่อนุญาตให้มีการใช้งานในระบบต่อ หากมีการ Login โดยใช้ Username เดียวกัน

**Required Field** : [token](#token)

_ตัวอย่าง_
```javascript
socket.emit('api', {
	module: 'member'
	, action: 'multipleLoginNotAllow'
	, token: 'ABC123'
});
```

### ค่าที่ส่งกลับ
* [**logout**](#multipleLoginNotAllow)
     > แจ้งเพื่อให้ User ที่ Login ล่าสุด ให้ทำการ Logout ออกจากระบบ

_ตัวอย่างการรับค่าที่ส่งกลับ_
```javascript
socket.on('logout', function(data){
	logoutNow();
});
```
***
