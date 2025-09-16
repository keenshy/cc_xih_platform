#### 1.后端Toolkit概述
- toolkit 是*.cs文件组成的工具包，可以放入到本机的 c# 工程文件中。
- 这些*.cs 文件都是静态的方法，通过对配置文件指向驰骋低代码BPM服务器地址，封装调用服务器API接口。
- 让开发者使用方便快捷.
- 驰骋公司为了方便用户理解与使用，做了TestCase.cs 实例，让您快速上手.
#### 2.安装步骤
1. copy 文件到自己的C#工程下面，不需要任何*.dll的依赖。
1. 设置配置服务器BPM路径.
1. 调用登录接口，让系统登录.
#### 3.调用流程Demo.

- 实例讲述了，从登录、创建workid、保存草稿、设置参数、执行保存、执行发送、执行退回、移交、撤销、删除等一系列的操作。

```
  /*
  * 说明：
  * 1. 首先在流程设计器里定义一个流程模板, 模版编号是一个string类型的3位数编号,在流程属性里可以看到. 比如:001
  * 2. 其次记录下来节点ID, 它是一个int类型的，在节点属性里可以看到比如: 101,102.
  */
  #region 1.开始节点发起.
  string flowNo = "001";
  //登陆:获得用户token.
  BP.WF.Dev2Interface.Port_Login("liping");

  //生成一个流程实例：WorkID，它是一个长整型的数据。 如果liping不能执行发起此流程系统就抛出错误。018
  Int64 workID = BP.WF.Dev2Interface.Node_CreateBlankWork(flowNo);

  //如果需要用到了草稿功能：就执行设置草稿。
  BP.WF.Dev2Interface.Node_SetDraft(workID);

  //如果需要向流程引擎写入参数,就执行写入参数,比如：按照参数控制方向条件、或者接受人。
  string paras = "@JinE=1000@JSR=zhangsna";
  BP.WF.Dev2Interface.Flow_SaveParas(workID, paras);

  //**提交表单时同时做以下两步
  //如果当前流程使用的是节点表单,需要向开始节点表单写入数据.
  Hashtable myht = new Hashtable();
  myht.Add("Tel", "18660153393");
  myht.Add("Addr", "山东济南");
  myht.Add("Age", 18);
  myht.Add("JE", 111.111);
  BP.WF.Dev2Interface.Node_SaveWork(workID, myht); //保存主表数据.

  //写入从表数据.
  string frmDtlID = "ND101Dtl1";
  GEDtl dtl = new GEDtl(frmDtlID); //创建实体.
  for (int i = 0; i < 10; i++)
  {
      Hashtable htDtl = new Hashtable();
      htDtl.Add("CPMC", "产品名称");
      htDtl.Add("ShuLiang", 1000);
      htDtl.Add("DanJia", 225.25);
      BP.WF.Dev2Interface.CCForm_AddDtl("ND101Dtl1", workID, htDtl); //增加从表数据.
  }

  //写入附件数据.
  for (int i = 0; i < 1; i++)
  {
      string filePath = "c:\\xxx.txt";
      string fileName = "我的文档";
      BP.WF.Dev2Interface.CCForm_AddAth(101, flowNo, workID, "Ath1", "ND101", filePath, fileName); //增加附件数据.
  }

  //执行发送1: 系统就按照设计器定义的接受人规则与方向流转,返回执行结果,提示给操作员.
  SendReturnObjs objs = BP.WF.Dev2Interface.Node_SendWork(flowNo, workID, null, null);
  //审核信息.
  string info = objs.ToMsgOfText();
  //**提交表单时同时做以上两步
  //如需需要撤销.
  string msgUnSend = BP.WF.Dev2Interface.Flow_DoUnSend(flowNo, workID);

  //执行抄送，需要的情景下执行完发送执行 ,抄送标题可以为空，空时默认流程标题
  string msgCCSend = BP.WF.Dev2Interface.Node_CC_WriteTo_CClist(102, workID, "zhanghaicheng", "张海成", "关于XXX的请示", "请悉知");

  //执行发送2: 发送或者跳转到执行的节点，返回执行结果,提示给操作员.
  //msgSend = Dev2InterfaceRestfulAPI.Node_SendWork(token, workID, "603", "lisi,wangwu");

  //如果需要催办.
  string msgPress = BP.WF.Dev2Interface.Flow_DoPress(workID, "请于7日前办理");

  //如果需要设置标题.
  BP.WF.Dev2Interface.Flow_SetFlowTitle(flowNo, workID, "关于2024年3月报销流程通知");
  #endregion 2.开始节点发起.

  #region 2. 第2个节点执行.
  //切换账号.
  BP.WF.Dev2Interface.Port_Login("yuwen");

  Hashtable ht = new Hashtable();
  ht.Add("Tel", "18660153393");
  ht.Add("Addr", "济南高新区碧桂园凤凰中心.");
  ht.Add("Age", "25");
  ht.Add("JinE", "12000");

  BP.WF.Dev2Interface.Node_SaveWork(workID, ht);

  //可以执行继续发送,执行发送.
  objs = BP.WF.Dev2Interface.Node_SendWork(flowNo, workID, null, null);

  BP.WF.Dev2Interface.Node_SaveWork(workID, ht);

  //再次发送
  objs = BP.WF.Dev2Interface.Node_SendWork(flowNo, workID, null, null);
  #endregion 2. 第2个节点执行.

  #region 3. 第3个节点执行.
  //切换账号.
  BP.WF.Dev2Interface.Port_Login("fuhui");

  //如果需要退回：执行退回, 返回执行结果.，第三个参数节点ID可以为空，为空时自动计算可以退回的节点ID执行退回操作
  string msgReturn = BP.WF.Dev2Interface.Node_ReturnWork(workID, 202, "", "工作有误需要退回", true);
  #endregion 3. 第3个节点执行.

  //如果需要移交.
  string msgShift = BP.WF.Dev2Interface.Node_Shift(workID, "zhangyifan", "需要您处理一下");

  //如果需要增加处理人.
  BP.WF.Dev2Interface.Node_AddTodolist(workID, "zhanghaicheng");

  //如果需要结束流程.101,102,103,stopFlowType:结束类型,写入到WF_GenerWorkFlow,AtPara字段 1=正常结束,0=非正常结束
  string msgFlowOver = BP.WF.Dev2Interface.Flow_DoFlowOver(workID, "执行流程结束");

  //如果需要删除流程.
  BP.WF.Dev2Interface.Flow_DoDeleteFlowByReal(workID);
```

#### 调用单据实体Demo.
- 请参考Demo文件.


