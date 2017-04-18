ติดตั้ง Packages [SocketIoClientDotNet](https://www.nuget.org/packages/SocketIoClientDotNet) [![SocketIoClientDotNet](https://img.shields.io/nuget/v/SocketIoClientDotNet.svg?maxAge=2592000)](https://www.nuget.org/packages/SocketIoClientDotNet/)
----
```Shell
PM> Install-Package SocketIoClientDotNet -Version 0.9.13
```

การเรียกใช้งาน
----
```C#
using Quobject.SocketIoClientDotNet.Client;

var socket = IO.Socket('https://www.remaxthailand.co.th');

// ตัวอย่างการรับค่าที่ส่งมาจาก Server
socket.On("online", (data) =>
{
  Console.WriteLine(data);
  socket.Disconnect();
});

// ตัวอย่างการส่งค่าไปที่ Server
socket.On(Socket.EVENT_CONNECT, () =>
{
  socket.Emit("api", {
    module: 'member'
    , action: 'basicInfo'
    , token: 'ABC123'
  });
});

Console.ReadLine();
```

ศึกษาเพิ่มเติมได้ที่
---
* [SocketIoClientDotNet : Socket.IO Client Library for .Net](https://github.com/Quobject/SocketIoClientDotNet/)