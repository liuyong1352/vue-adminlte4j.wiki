## 1.Get请求  
``` java
调用形式 ： $.get(url , params).then(callback);  
url : 请求地址  
params：请求参数，json格式，例如 {id：1 ,name :"xiaoming"} 最终请求的格式变成，url?id=1&name=xiaoming
callback: 类型为回调函数， 请求成功的回调函数， function(data){}
```
## 2. Post请求
```java
调用形式 ： $.post(url , params).then(callback);  
url : 请求地址  
params：请求参数，json格式，例如 {id：1 ,name :"xiaoming"} 请求数据放到Http请求requestBody中
callback: 类型为回调函数， 请求成功的回调函数， function(data){}  
```
## 3. Delete请求

