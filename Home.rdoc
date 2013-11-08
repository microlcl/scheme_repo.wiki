Welcome to the scheme_repo wiki!
**### 数据库设计：**
1. 有语意的ID设计：
由于mysql等数据库不支持类似Oracle的嵌套查询（connect by  prior），为了简化简化祖先节点的查找,特设计这类有语意的ID.
涉及的table为：
category, departments, modules
同时这类tree结构的table，也保留了一个冗余字段pid(parient id)。
举例说明如下：
比如Modules里面的一条记录，他的Module_id为M1-3-6-7
那么他的祖先节点（包含它本身）如下：
M1, M1-3, M1-3-6, M1-3-6-7