# Form表单使用 , 分以下步骤
1. 引入标签 
其中ajax_url是提供模型与初始化数据api ， submit_url可选，如果存在此属性， 那么页面将添加提交按钮，并且点击提交会自动进行表单验证， 且把表单数据按post方式异步提交到submit_url
```js
<v-form ajax_url="/test/form/get" submit_url="/test/form/add"></v-form>
```
2. 提供服务接口 
 
[具体实现](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/controller/FormController.java) ，其中的模型是根据JavaBean注解进行生成， 使用者只需要根据注解配置就可以控制表单的展示， [模型代码点击这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/domain/XModel.java)
```java
@GetMapping("/test/form/get")
@ResponseBody
public UIModel get(){
    //just for test form
    XModel xModel = XModelStore.findOne() ;
    //xModel可以为null, 如果有数据将自动填充表单
    return  UIModel.success().formData(xModel , XModel.class) ;
}
```
```
@PostMapping("/test/form/add")
@ResponseBody
public UIModel add(@RequestBody XModel xModel) throws Exception {
    XModelStore.add(xModel);
    return  UIModel.success().setMsg("保存成功") ;
}
```
3. 模型配置属性说明
[注解Form](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/main/java/com/vue/adminlte4j/annotation/Form.java)
,该注解主要起到了全局配置的作用，如果JavaBean字段没进行配置，自动从该注解继承

  [注解UIFormItem](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/main/java/com/vue/adminlte4j/annotation/UIFormItem.java) ,该注解在javabean的field字段上面配置 ， 针对单个字段进行个信息化配置

