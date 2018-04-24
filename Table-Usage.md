# Table Usage
[示例可以参考这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/resources/static/example/v_table.html)具体步骤如下：
1. 使用v-table标签 
```
<v-table ajax_url="/xmodel/list"></v-table>
```
2. ajax_url属性提供表格数据与模型 ， [具体实现点这](https://github.com/liuyong1352/vue-adminlte4j/blob/master/src/test/java/api/data/controller/TableController.java)

属性说明
| 水果        | 价格    |  数量  |
| --------   | -----:   | :----: |
| 香蕉        | $1      |   5    |
| 苹果        | $1      |   6    |
| 草莓        | $1      |   7    |