Action
=================

  * [**translate**](#translate)
    > แปลภาษา (Google Translate)

File ที่เกี่ยวข้อง
---
* [objects/system.js](../blob/master/objects/system.js)

***

**translate**
======
แปลภาษา (Google Translate)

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
* [**api-system-translate**](#basicinfo)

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