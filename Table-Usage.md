# Table Usage
[示例可以参考这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/resources/static/example/v_table.html)具体步骤如下：
1. 使用v-table标签 
```
<v-table ajax_url="/xmodel/list"></v-table>
```
2. 提供表格需要的数据与模型 ，接口对应的地址为ajax_url所配置的地址， [具体实现点这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/controller/TableController.java)
```
    @GetMapping("/xmodel/list")
    @ResponseBody
    UIModel query_table_data(XModelQuery xModelQuery) throws Exception {
        TableBuilder builder = TableBuilder.newBuilder(XModel.class)
            .data(page(xModelQuery))
            .isPage(true)
            //.addColunm(new FormItem("d" , "count"))
            .totalSize(count()).hiddenColumn("myIcon") ;
        return  UIModel.success().tableData(builder.build());
    }
```
属性说明
<table>
<tr><td>1</td></tr>
</table>