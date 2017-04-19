dateFormat(format)
----
```JavaScript
util.dateFormat('DDMMYY hh:mm:ss')
```

_ผลลัพธ์_
```
190917 09:09:09
```

***

removeArray(array, key)
----
ลบข้อมูลใน Array 1 มิติ โดยค้นหาจากค่าใน Array
```JavaScript
var arr = ['aaa', 'bbb', 'ccc'];
util.removeArray(arr, 'bbb');
```
_ผลลัพธ์_
```
arr = ['aaa', 'ccc']
```