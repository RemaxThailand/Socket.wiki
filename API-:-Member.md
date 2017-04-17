Action
=================

  * [login](#login) : ตรวจสอบชื่อผู้ใช้งานและรหัสผ่าน เพื่อเข้าสู่ระบบ
  * [role](#role) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน APIบ
  * [roleChange](#roleChange) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน APIบ
  * [screen](#screen) : ข้อมูลระบบต่างๆ ที่เรียกใช้งาน APIบ
  * [multipleLoginAllow](#multipleLoginAllow) : อนุญาตให้มีการใช้งานในระบบต่อไปได้ หากมีการ Login โดยใช้ Username เดียวกัน
  * [multipleLoginNotAllow](#multipleLoginNotAllow) : ไม่อนุญาตให้มีการใช้งานในระบบต่อ หากมีการ Login โดยใช้ Username เดียวกัน



**login**
======
ตรวจสอบชื่อผู้ใช้งานและรหัสผ่าน เพื่อเข้าสู่ระบบ

| Required Field | รายละเอียด |
| ------------- |-------------|
| **username** | ชื่อผู้ใช้ |
| **password** | รหัสผ่าน |

_ตัวอย่าง_
<pre>
socket.emit('api', {
	module: 'member'
	, action: 'login'
	, username: 'm01'
	, password: '1234'
});
</pre>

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
| **token** | ค่า token ที่เข้ารหัสแล้ว |


* [**alert-login**](#login) : แจ้งเตือนไปยังผู้ใช้งานที่ใช้ Username นี้ ในการเข้าสู่ระบบทุกๆ คน ว่ามีคนเข้าสู่ระบบซ้ำ โดยผู้ใช้งานอยู่สามารถอนุญาตให้ผู้ใช้งานที่ Login คนล่าสุด [ใช้งานต่อได้](#multipleLoginAllow) หรือ [ห้ามไม่ให้ใช้งาน](#multipleLoginNotAllow)ก็ได้

***


**role**
======
**Required Field** : No

**roleChange**
=======

**screen**
========

**multipleLoginAllow**
======
อนุญาตให้มีการใช้งานในระบบต่อไปได้ หากมีการ Login โดยใช้ Username เดียวกัน

**Required Field** : token


***


**multipleLoginNotAllow**
======
ไม่อนุญาตให้มีการใช้งานในระบบต่อ หากมีการ Login โดยใช้ Username เดียวกัน

**Required Field** : token

### ค่าที่ส่งกลับ
* [**logout**](#multipleLoginNotAllow)

***
