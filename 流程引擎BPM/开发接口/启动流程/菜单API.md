#### 说明
- 流程的菜单分为：发起、待办、在途、抄送等.
- 通过调用接口获取json数据，渲染成本机上的发起、待办、在途、抄送页面

#### for .net版本

```
  /// <summary>
  /// 菜单api: 获得发起、待办、在途、抄送等菜单
  /// </summary>
  public void Demo0_MenuDBApi()
  {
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
  }
```


#### for java版本
/// <summary>
/// 菜单api: 获得发起、待办、在途、抄送等菜单
/// </summary>
public static void Demo0_MenuDBApi() throws Exception {
    /*
     * 说明：
     * 1. 通过api获得json数据集合，并构建自己的发起、待办、...页面。
     */
    //登陆:获得用户token.
    String token = Dev2InterfaceRestfulAPI.Port_LoginReToken("liping", "100");

    //获得发起列表.
    String jsonStart = Dev2InterfaceRestfulAPI.DB_Start(token, "");

    //获得待办.
    String jsonTodolist = Dev2InterfaceRestfulAPI.DB_Start(token, "");

    //获得待办(待阅/已阅).
    String jsonTodolistByIsRead = Dev2InterfaceRestfulAPI.DB_TodolistByIsRead(token, "0", "");

    //获得在途
    String jsonRuning = Dev2InterfaceRestfulAPI.DB_Runing(token, "");

    //草稿:暂存的表单,请参考流程属性草稿规则
    String draftCCList = Dev2InterfaceRestfulAPI.DB_Draft(token, "");

    //根据已读未读参数获取抄送列表数据
    String CCListByIsRead = Dev2InterfaceRestfulAPI.DB_CCListByIsRead(token, "0");

    String jsonCCList = Dev2InterfaceRestfulAPI.DB_CCList(token, "", "001");

}