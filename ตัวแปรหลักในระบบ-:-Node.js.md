config
----
การตั้งค่าต่างๆ ในระบบ
```JavaScript
require('./config.js')
```

***

[util](../blob/master/objects/util.js)
----
Method การทำงานต่างๆ ที่ใช้งานบ่อยๆ ในระบบ
```JavaScript
require('./objects/util')
```

_ตัวอย่างการใช้งาน_
```JavaScript
util.responseToSender(socket, name, { success: true });
```

***

[colors](https://www.npmjs.com/package/colors)
----
การพิมพ์ข้อความออกทางหน้าจอให้มีสีต่างๆ
```JavaScript
require('colors/safe')
```

_ตัวอย่างการใช้งาน_
```JavaScript
console.log(colors.bold.magenta('Remax')+colors.green('Thailand'));
```
***

[bluebird](https://www.npmjs.com/package/bluebird)
----
ให้ระบบสามารถมีการใช้งาน [Promise](https://khasathan.in.th/archives/1087) ใน Node.js ได้
```JavaScript
require("bluebird")
```

_ตัวอย่างการใช้งาน_
```JavaScript
bluebird.bind({}).then(function() {
  job1();
}).then(function() {
  job2();
});
```

***

[io](https://www.npmjs.com/package/socket.io)
----
Socket.IO Server
```JavaScript
require('socket.io')
```

_ตัวอย่างการใช้งาน_
```JavaScript
var online = io.sockets.connected;
```
* **socket.id** : รหัส Socket ของ Client ที่ทำการเชื่อมต่อเข้ามา
* **socket.handshake.headers** : ค่า Request Headers ของ Client ที่ทำการเชื่อมต่อเข้ามา

***

clientSocket
----
ข้อมูลของ Client ที่ทำการเชื่อมต่อเข้ามาในระบบโดยผ่าน Socket

**clientSocket**[socket.id]

| ตัวแปร | ค่าเริ่มต้น | รายละเอียด |
| ------------- |-------------|-------------|
| **local** | 'th' | ภาษาที่ใช้งาน |
| **isServer** | false | เป็นผู้ใช้งานทั่วไป หรืออยู่ในกลุ่ม Server |
| **id** |  | รหัสสมาชิกในระบบ (จะมีค่าเมื่อทำการ Login เข้าสู่ระบบแล้ว) |
| **systemId** |  | รหัสระบบที่เรียกใช้งาน API (จะมีค่าเมื่อลงทะเบียนว่าเป็น Server แล้ว) |

***

[memory](./ตัวแปรหลักในระบบ-:-Memory)
----
ข้อมูลต่างๆ ในระบบที่มีการเรียกใช้เป็นประจำ
