# Quick Starter

### 使用 , 熟悉如何使用vue ，简单的能现学现用即可 

[1] 引入webjar , Maven配置
```java
<dependency>
    <groupId>com.vue.adminlte4j</groupId>
    <artifactId>vue-adminlte4j</artifactId>
    <version>1.0.2-SNAPSHOT</version>
</dependency>
```
[2] 添加controller继承ApiAdminController
```java
@Controller
public class IndexController extends ApiAdminController {

}
```
[3] 添加页面 ， 新建html页面 ， 页面body标签中加入以下代码即可
```html
<v-box title="下单测试">
    just for test!
</v-box>
<script>
        new Vue({
            el:"#app" ,
            data :{ }
        })
</script>
```
[4] 例如新建html为test.html , 访问http://localhost:8080/test.html 即可

NOTE:如果你的应用不是springboot通过main方法运行， 例如使用tomcat容器运行， 可在启动加入可选参数 `-Dadmin.src.dir=D:\git_wks\jd.customize\customize-man` ，把`"D:\git_wks\jd.customize\customize-man"`改成你自己的module路径， 这样框架就可以找到你的源码路径，配置好的菜单，默认放到resources下面
