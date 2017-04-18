```html
<script src='https://cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.slim.min.js'></script>
<script src='https://cdnjs.cloudflare.com/ajax/libs/socket.io/1.7.3/socket.io.slim.min.js'></script>

<script type="text/javascript">
  $(function () {
    socket = io('https://www.remaxthailand.co.th');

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

  });
</script>
```

ศึกษาเพิ่มเติมได้ที่
---
* [Socket.IO : Client API](https://socket.io/docs/client-api)
### 