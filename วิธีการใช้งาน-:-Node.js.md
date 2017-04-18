ติดตั้ง Packages [socket.io-client](https://www.npmjs.com/package/socket.io-client) ![NPM version](https://badge.fury.io/js/socket.io-client.svg)
----
```Shell
npm i socket.io-client
```

การเรียกใช้งาน
----
```JavaScript
var socket = require('socket.io-client')('https://www.remaxthailand.co.th');

// ตัวอย่างการรับค่าที่ส่งมาจาก Server
socket.on('online', function(data){
  console.log(data);
});

// ตัวอย่างการส่งค่าไปที่ Server
socket.emit('api', {
  module: 'member'
  , action: 'basicInfo'
  , token: 'ABC123'
});
```

ศึกษาเพิ่มเติมได้ที่
---
* [socket.io-client : Realtime application framework (client)](https://www.npmjs.com/package/socket.io-client)