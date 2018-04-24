# Quick Starter

###使用

[1] 引入webjar , Maven配置
```
<dependency>
    <groupId>com.vue.adminlte4j</groupId>
    <artifactId>vue-adminlte4j</artifactId>
    <version>1.0.2-SNAPSHOT</version>
</dependency>
```
[2] 添加controller继承ApiAdminController

[3] 添加页面 ， 新建html页面 ， 页面中加入以下代码即可
```
<script src="/lib/lib.js"></script>
<body>
<v-app :data="data">
    Hello Man!!
</v-app>
</body>
<script>app.main({})</script>
```
