### 视频教程 
 URL:`https://www.bilibili.com/video/BV1Hp4y1v7pv`
### 关于流程接口
1. 所谓的流程接口就是一系列的静态的方法. bp.wf.Dev2Interface.*
2. java与.net版本方面名完全相同.
3. 方法包括：登录、退出、发起列表、待办列表、在途列表、创建workid、发送、退回、转发、移交、撤销等操作。
4. ccbpm的前端也是调用这些接口完成流程运转.

### 简单的接口 demo.

```

  //让张三登录.
            BP.WF.Dev2Interface.Port_Login("zhangsan");

            //创建workid.
            Int64 workid = BP.WF.Dev2Interface.Node_CreateBlankWork("001");

            //执行发送.
            BP.WF.Dev2Interface.Node_SendWork("001", workid);

           //发送到指定的节点.
            BP.WF.Dev2Interface.Node_SendWork("001", workid, null, 105, null);

            //发送到指定的节点，指定的人员。
            BP.WF.Dev2Interface.Node_SendWork("001", workid, null, 105, "lisi,wangwu");

            //让李四登录.
            BP.WF.Dev2Interface.Port_Login("lisi");

            //退回接口.
            BP.WF.Dev2Interface.Node_ReturnWork(workid, 102, "lisi", "请假天数太久，项目太忙，不允许。", false);

            //执行流程结束..
            BP.WF.Dev2Interface.Flow_DoFlowOver(workid,"我要结束流程");

            //执行删除流程.
            BP.WF.Dev2Interface.Flow_DoDeleteFlowByReal(workid);

long workid= bp.wf.de

```

#### 静态的接口方法
![静态的接口方法](https://images.gitee.com/uploads/images/2021/0702/162325_f5a33f0a_358162.png "屏幕截图.png")

### 接口的分类

1. CCFlow 的对外的接口都是以静态方法来实现的.
2. 以 DB_ 开头的是需要返回结果集合的接口.
3. 以 Flow_ 是流程接口.
4. 以 Node_ 是节点接口.
5. 以 Port_ 是组织架构接口.
6. 以 DTS_ 是调度. data tranr system.
7. 以 WorkOpt_ 用工作处理器相关的接口。 
   

### 门户类的方法
1. 登录 Port_Login(userNo);
2. 退出 Port_LoginOut(); 

### 菜单类API
![输入图片说明](https://images.gitee.com/uploads/images/2021/0702/170104_720ecd7c_358162.png "屏幕截图.png")

### 待办接口说明
首先通过接口获得待办列表。
![待办列表Json](https://images.gitee.com/uploads/images/2021/1011/175857_e7b9334e_358162.png "屏幕截图.png")

-- 待办接口字段解释 --

```
{
     "WorkID": 108, *** 流程实例ID **
      "FK_Flow": "002",   **流程模板编号** 
      "WFState": "2", **流程状态：0空白,1草稿，2运行中，3已经完成, 5退回. 关注：退回状态就好了 ** 
      "NodeName": "审核人审核",   **停留节点名称** 
      "FK_FlowSort": "100",   **流程类别编号** 
      "PRI": 1,  **优先级，0=低，1=中，2=高**    
      "Title": "监理党支部-admin,admin在2021-10-11 17:30发起.",  **流程标题** 
      "Starter": "admin",  ** 发起人账号 **
"StarterName": "管理员",   **发起人名称** 
      "IsRead": 0, ** 是否读取? 0=未读 , 1=已读 **
      "ADT": "2021-10-11 17:30:33",  **最近活动日期**
      "BillNo": "",  **单据编号** 
      "FK_Node": 202,  **停留节点** 
      "FK_Dept": "3",  **流程发起人的隶属部门编号** 
"DeptName": "监理党支部",  **部门名称** 
      "ListType": "0", ** 列表类型：0=待办,1=抄送**      
      "SysType": "",  **弃用了**
      "PressTimes": "0",   **催办次数** 
      "GuestName": "",  **外部用户名称** 
      "GuestNo": "",  **外部用户账号** 
      "FID": 0,  **分合流上的干流程ID** 
      "SDTOfNode": "2021-10-12 17:30",  **节点应完成日期** 
      "AtPara": "@LastTruckID=410246457",  **系统参数可以忽略**       
      "SDT": "2021-10-12 17:30:33",  **应完成日期** 
      "RDT": "2021-10-11 17:30:33",  **记录日期** 
      "PWorkID": 0,  **父流程编号** 
      "PFlowNo": "", **父亲流程编号** 
      "TodoEmps": "zhangsan,张三;lisi,李四;",  **当前待办人员,多个人员分隔符,注意格式** 
      "TaskSta": "0",  **弃用了** 
      "FK_Emp": "admin", **当前人员**
      "FlowNote": "", **弃用了** 
      "TodoSta": "0", **弃用了** 
      "Sender": "admin", **发送人**     
      "FlowName": "一级审核", **流程名称**     
      "TodoEmpsNum": 1,  **当前节点有多少个待办人员.** 
      "Domain": "" 域，该值配置在 WF_FlowSort 比如OA, CRM，为流程做的标记，可以忽略**
    }
```






