#### 总体说明
- 我们为您提供了封装好的API接口。
- 下面是一个例子，您可以copy这些代码到您的系统中。

#### 1. 单组织版
```
 /// <summary>
 /// 单组织:组织结构数据数据同步API.
 /// </summary>
 public void Organization_Single_API()
 {
     /*
      * 说明：
      * 1. 阅读本代码之前需要了解ccbpm的组织结构表结构设计. https://gitee.com/opencc/JFlow/wikis/pages/preview?sort_id=3557782&doc_id=31094
      * 2. 该组织结构系列api就是通过接口的模式对这些表进行增加、删除、修改.
      * 3. 您也可以使用自己的方法，直接对表进行操作.
      */

     //登陆:获得token. 只有管理员这个账号才能执行组织结构同步.
     string adminToken = Dev2InterfaceRestfulAPI.Port_Login("admin", "");

     #region 1. 对角色类型的操作.
     /*
      * 说明：
      * 1. 角色类型是对表： Port_StationType 的操作.
      * 2. 角色类型用于对角色的分组，没有计算意义,对于角色表来说它是外键，如果您的系统没有这个表，就插入一笔编号：001, 名称：通用角色 的记录。
      */

     // 保存或者新增角色, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_StationType_Save(adminToken, "", "001", "通用角色", "");

     //删除角色.
     Dev2InterfaceRestfulAPI.Port_StationType_Delete(adminToken, "", "001");
     #endregion 1. 对角色类型的操作.

     #region 2. 对角色的操作.
     /*
      * 说明：
      * 1. 角色是对表 Port_Station 的操作.
      */

     // 保存或者新增角色, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_StationType_Save(adminToken, "", "001", "财务经理岗", "");

     //删除角色.
     Dev2InterfaceRestfulAPI.Port_StationType_Delete(adminToken, "", "001");
     #endregion 2. 对角色的操作.

     #region 3. 对部门的操作.
     /*
      * 说明：
      * 1. 部门是对 Port_Dept 的操作.
      */
     // 保存或者新增, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_Dept_Save(adminToken, "", "001", "总经理办公室", "100", "");

     //删除.
     Dev2InterfaceRestfulAPI.Port_Dept_Delete(adminToken, "001");
     #endregion 3. 对部门的操作.

     #region 4. 对人员的操作.
     /* 增加或者保存人员,对应的表:Port_Emp.
      * 1. 如果有此zhangsan的账号就更新，没有就插入，详细的参数请参考结构说明.
      * 2. OrgNo 是组织编号,对单组织为空.
      * 3. 如果一人多部门就可以调用多次,stationNos 是当前人员在该部门下的角色.
      */
     string userNo = "zhangsan", userName = "张三";
     string deptNo = "1001"; // 部门编号.
     string keyValues = "@Tel=xxxx@Leader=lisi@Email=zhangsan##ccflow.org"; // 字段值..
     string stationNos = "001,003,003"; // 更新的岗位编号，这些岗位的信息更新到 deptNo 部门下.
     Dev2InterfaceRestfulAPI.Port_Emp_Save(adminToken, "", userNo, userName, deptNo, keyValues, stationNos);

     //删除兼职部门,以及他在该部门下的岗位集合.
     Dev2InterfaceRestfulAPI.Port_Emp_DeleteOneDept(adminToken, "", userNo, deptNo);

     //删除账号
     Dev2InterfaceRestfulAPI.Port_Emp_Delete(adminToken, userNo);
     #endregion 4. 对人员的操作.
 }

```
#### 2. 集团版

```
 public void Organization_Group_API()
 {
     /*
     * 说明：
     * 1. 阅读本代码之前需要了解ccbpm的组织结构表结构设计. https://gitee.com/opencc/JFlow/wikis/pages/preview?sort_id=3557782&doc_id=31094
     * 2. 该组织结构系列api就是通过接口的模式对这些表进行增加、删除、修改.
     * 3. 您也可以使用自己的方法，直接对表进行操作.
     * 4. 参考单组织版.
     */
     //登陆:获得token. 只有管理员这个账号才能执行组织结构同步.
     string adminToken = Dev2InterfaceRestfulAPI.Port_Login("admin", "100");

     #region 1. 对角色类型的操作.
     /*
      * 说明：
      * 1. 角色类型是对表： Port_StationType 的操作.
      * 2. 角色类型用于对角色的分组，没有计算意义,对于角色表来说它是外键，如果您的系统没有这个表，就插入一笔编号：001, 名称：通用角色 的记录。
      */

     // 保存或者新增角色, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_StationType_Save(adminToken, "100", "001", "通用角色", "");

     //删除角色.
     Dev2InterfaceRestfulAPI.Port_StationType_Delete(adminToken, "100", "001");
     #endregion 1. 对角色类型的操作.

     #region 2. 对角色的操作.
     /*
      * 说明：
      * 1. 角色是对表 Port_Station 的操作.
      */

     // 保存或者新增角色, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_StationType_Save(adminToken, "100", "001", "财务经理岗", "");

     //删除角色.
     Dev2InterfaceRestfulAPI.Port_StationType_Delete(adminToken, "100", "001");
     #endregion 2. 对角色的操作.

     #region 3. 对部门的操作.
     /*
      * 说明：
      * 1. 部门是对 Port_Dept 的操作.
      */
     // 保存或者新增, 有编号=001的数据就更新，没有就增加。
     Dev2InterfaceRestfulAPI.Port_Dept_Save(adminToken, "100", "001", "总经理办公室", "100", "");

     //删除.
     Dev2InterfaceRestfulAPI.Port_Dept_Delete(adminToken, "001");
     #endregion 3. 对部门的操作.

     #region 4. 对人员的操作.
     /* 增加或者保存人员,对应的表:Port_Emp.
      * 1. 如果有此zhangsan的账号就更新，没有就插入，详细的参数请参考结构说明.
      * 2. OrgNo 是组织编号,对单组织为空.
      * 3. 如果一人多部门就可以调用多次,stationNos 是当前人员在该部门下的角色.
      */
     string userNo = "zhangsan", userName = "张三";
     string deptNo = "1001"; // 部门编号.
     string keyValues = "@Tel=xxxx@Leader=lisi@Email=zhangsan##ccflow.org"; // 字段值..
     string stationNos = "001,003,003"; // 更新的岗位编号，这些岗位的信息更新到 deptNo 部门下.
     Dev2InterfaceRestfulAPI.Port_Emp_Save(adminToken, "100", userNo, userName, deptNo, keyValues, stationNos);

     //删除兼职部门,以及他在该部门下的岗位集合.
     Dev2InterfaceRestfulAPI.Port_Emp_DeleteOneDept(adminToken, "100", userNo, deptNo);

     //删除账号
     Dev2InterfaceRestfulAPI.Port_Emp_Delete(adminToken, userNo);
     #endregion 4. 对人员的操作.

 }
```

