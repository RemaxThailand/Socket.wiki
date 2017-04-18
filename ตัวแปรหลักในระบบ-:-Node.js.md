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

***

[io](https://www.npmjs.com/package/socket.io)
----
Socket.IO Server
```JavaScript
require('socket.io')
```

***

[colors](https://www.npmjs.com/package/colors)
----
การพิมพ์ข้อความออกทางหน้าจอให้มีสีต่างๆ
```JavaScript
require('colors/safe')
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

clientSocket
----
ข้อมูลของ Client ที่ทำการเชื่อมต่อเข้ามาในระบบโดยผ่าน Socket

***

[memory](./ตัวแปรหลักในระบบ-:-Memory)
----
ข้อมูลต่างๆ ในระบบที่ใช้งานบ่อยๆ
