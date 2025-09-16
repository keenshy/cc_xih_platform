#### 菜单api: 
- 常用的菜单分为：发起、待办、在途、抄送等.
- 通过接口获得菜单Json，然后渲染功能页面.


```
 /*
  * 说明：
  * 1. 通过api获得json数据集合，并构建自己的发起、待办、...页面。
  */
 //登陆:获得用户token.
 string token = Dev2InterfaceRestfulAPI.Port_LoginReToken("liping", "100");

 //获得发起列表.
 string jsonStart = Dev2InterfaceRestfulAPI.DB_Start(token, "");

 //获得待办.
 string jsonTodolist = Dev2InterfaceRestfulAPI.DB_Start(token, "");

 //获得待办(待阅/已阅).
 string jsonTodolistByIsRead = Dev2InterfaceRestfulAPI.DB_TodolistByIsRead(token, "0", "");

 //获得在途
 string jsonRuning = Dev2InterfaceRestfulAPI.DB_Runing(token, "");

 //草稿:暂存的表单,请参考流程属性草稿规则
 string draftCCList = Dev2InterfaceRestfulAPI.DB_Draft(token, "");

 //根据已读未读参数获取抄送列表数据
 string CCListByIsRead = Dev2InterfaceRestfulAPI.DB_CCListByIsRead(token, "0");

 string jsonCCList = Dev2InterfaceRestfulAPI.DB_CCList(token, "", "001");
```
