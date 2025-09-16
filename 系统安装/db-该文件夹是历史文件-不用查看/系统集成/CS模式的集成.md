## 概述

1. 如果您是cs模式的程序，要集成ccbpm那就需要使用服务调用的模式,常见的就是webservices模式调用.
1. 您要熟悉ccbpm的提供的api接口（就是提供的bp.wf.dev2interface.*.* 的静态方法） .

## 步骤

1. 部署好 ccbpm . 
2. 做好组织结构的集成.
3. 把接口封装为webservices。
4. 在cs程序上引入这些ws.

## 已经为您封装好的webservices .

1. 参考我们的实例。
2. 通过cs程序调用ws实现发起列表，待办，在途，抄送的菜单展现.
2. 通过发送、退回、撤销API实现逻辑的处理.

 **For java:** 
![输入图片说明](https://images.gitee.com/uploads/images/2021/0303/121625_d8ba6ba7_358162.png "屏幕截图.png")

 **For .net:** 
 ![输入图片说明](https://images.gitee.com/uploads/images/2021/0303/121730_c5f52394_358162.png "屏幕截图.png")


 

