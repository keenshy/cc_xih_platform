### 概述
1. 在系统中有很多的地方需要用到表达式的地方，这些表达式就需要参数与变量，这些参数是以@+变量名。
2. 我们把参数与变量分为全局变量，字段变量。

### 登录信息变量
操作人员登陆系统后就有如下全局变量。
@WebUser.No  当前操作员编号
@WebUser.Name 当前操作员名称
@WebUser.FK_Dept 当前操作员部门
@AppPath 当前的文件路径。比如: http://demo.ccflow.org/ccflow 

### 实例

变量用@加变量名体现。比如:@WebUser.No。以FF中，很多的表达式需要变量的支持。
比如一个sql表达公式。SELECT No,Name, FK_Dept FROM PORT_Emp WHERE FK_DEPT=’@WebUser.FK_Dept’ 注意区分大小写。

表单字段变量： @+字段名比如:
Select generBillNo(@OID) from dual   OID 就是表单字段。
@+字段名是获取界面上的动态输入的值。
