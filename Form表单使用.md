# Form表单使用
1. 引入标签
```js
<v-form ajax_url="/test/form/get" submit_url="/test/form/add"></v-form>
```
2. 提供服务接口 ,url为'/test/form/get' ，  
[具体实现](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/controller/FormController.java) ，其中的模型是根据JavaBean注解进行生成， 使用者只需要根据注解配置就可以控制表单的展示， [模型代码点击这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/domain/XModel.java)

3. 模型配置属性说明
[注解Form](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/main/java/com/vue/adminlte4j/annotation/Form.java)

