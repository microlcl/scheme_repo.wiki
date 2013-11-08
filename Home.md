# 简要说明
### 数据库设计
**有语意的ID设计：**
由于mysql等数据库不支持类似Oracle的嵌套查询（connect by  prior），为了简化简化祖先节点的查找,特设计这类有语意的ID.<br/>
涉及的table为：<br/>
category, departments, modules<br/>
同时这类tree结构的table，也保留了一个冗余字段pid(parient id)。<br/>
举例说明如下：<br/>
比如Modules里面的一条记录，他的Module_id为M1-3-6-7<br/>
那么他的祖先节点（包含它本身）如下：<br/>
M1, M1-3, M1-3-6, M1-3-6-7
