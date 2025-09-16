#### 说明.
 - TS架构也成为TypeScript架构, 他是利用typescript的面向对象的编程思想把bp架构的实体实现方式在前端使用TypeScript实现一遍.
 - TS架构保留了H5模式下的 Httphandler 与 Entity, Entities 的语法使用习惯.
-  利用Typescript面向对象的特征,我们实现更丰富的抽象类.

#### 结构图
-  结构图如下, 比cs模式下的增加了EntityWorkID , EntityNodeID 两个基类.
-  此图也叫类的继承图.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0712/232841_c9e95e03_358162.png "屏幕截图.png")
##### EntityNoName 
-  该基类比较常用, 具有编号名称特征的子类，都可以从这个类上集成下来.
  比如：人员、角色、角色类型、流程.
-  主键是No，生成主键可以使用GUID，也可以让调用基类的方法生成 001，002，003这样类型的编号。
##### EnittyTree 
-  具有树结构属性的实体都需要使用它, 具有No,Name,ParentNo,Idx，4 个基本的属性。
-  比如：流程树、表单树、组织结构树。
##### EntityMyPK
- 是一个string类型的主键，长度一般设置varchar(50).
- 这类的主键对一些实体来说是本表中的多个枚举或者外键组合成的一个不重复的字段做为主键，比如：方向表。
- 如图：![输入图片说明](https://foruda.gitee.com/images/1668150701156169698/adf22b62_358162.png "屏幕截图")
- 数据值是通过本表中多个字段加在一起组合的,从业务上保障逻辑的完整性.
- 也可以使用GUID生成不重复的数据做为主键，比如：新闻,公告,的主键.

##### EntityWorkID 
- 由于历史的原因, 我们设计了WorkID做主键的 WF_GenerWorkFlow 的实体.
- 现在原则上不让在使用该主键.
##### EntityNodeID
- 同上.


#### 相关DEMO代码.

-  我们按照BP架构后台类库的模式下创建了同样一套结构.
- 您可以参考这个结构.
- 仍然遵守CS模式，有属性类，实体类，集合类三部分组成.
- 编写实体类前，选择正确的基类（父类）.

- ![输入图片说明](https://images.gitee.com/uploads/images/2022/0712/233154_42ac3ff4_358162.png "屏幕截图.png")

4. 代码结构.

```typescript
//属性列表
export class BanJiAttr extends EntityNoNameAttr {
  // 班主任
  public static readonly BZR = "BZR";
  // 电话
  public static readonly Tel = "Tel";
  // 位置
  public static readonly WZ = "WZ";
}

// 班级
export class BanJi extends EntityNoName {

  // 班主任
  get BZR() {
    return this.GetValStringByKey(BanJiAttr.BZR);
  }
  set BZR(value: any) {
    this.SetValByKey(BanJiAttr.BZR, value);
  }

  //位置.
  get WZ() {
    return this.GetValStringByKey(BanJiAttr.WZ);
  }
  set WZ(value: any) {
    this.SetValByKey(BanJiAttr.WZ, value);
  }


  constructor(no?: string) {
   // super("bp.demo.BanJi","BP.Demo.BPFramework.BanJi");
    super("BP.Demo.BanJi");

    this.No = no;
  }

  // 实体的权限控制
  public override get HisUAC() {
    const uac = new UAC();
    uac.IsDelete = true;
    uac.IsUpdate = true;
    uac.IsInsert = true;
    return uac;
  }

  public override get EnMap() {

    const map = new Map("Demo_BanJi", "班级");
    map.CodeStruct = "2";
    map.IsAutoGenerNo = true;

    map.AddTBStringPK(BanJiAttr.No, null, "编号", true, true, 3, 3, 50);
    map.AddTBString(BanJiAttr.Name, null, "名称", true, false, 0, 50, 200);
    map.AddTBString(BanJiAttr.BZR, null, "班主任", true, false, 0, 50, 200);
    map.AddTBString(BanJiAttr.Tel, null, "班主任电话", true, false, 0, 50, 200);
    //map.AddTBInt(BanJiAttr.WZ, BanJiAttr.WZ, null, FieldType.Normal, "位置", true, false, 0, 50, 200);
    this._enMap = map;
    return this._enMap;
  }
}

//班级s
export class BanJis extends EntitiesNoName {
  get GetNewEntity(): Entity {
    return new BanJi()
  }
  constructor() {
    super();
  }
}

```


#### 保留H5模式下的用法.
1. 对Handler的操作。

```typescript

//h5的用法.
   var handler = new HttpHandler("BP.WF.HttpHandler.WF");
            handler.AddUrlData():
           var data= handler.DoMethodReturnJSON("MyMethodName")

//TS的用法.
   var handler = new HttpHandler("BP.WF.HttpHandler.WF");
            handler.AddUrlData();
       const data=  await  handler.DoMethodReturnJSON("MyMethodName")


```


1. 对实体的操作。
```typescript
//H5的语法.
var emp = new Entity("BP.Port.Emp");
emp.No = "zhangsan";
emp.Retrieve();

//TS的语法.
const emp = new BSEntity("BP.Port.Emp");
await emp.Init();
emp.No = "zhangsan";
await emp.Retrieve();
```

#### 特别说明.
1. 每个实体类，都要必须给他起一个名字，我们称为EnName, 他要全局唯一.
1. 如果此表有前端的TS实体类，也有服务端的实体类，我们建议EnName相同, 比如: BP.WF.Flow .
1. TP的实体类的我们建议遵守ccflow的语法，以BP.*开头.
1. 如果实体类，对应后台的也有同样的实体类. 在当前的实体类，删除，修改的时候，能够调用server端的实体的业务逻辑，就需要在当前实体类上增加一个类名即可.
2. 如下图所示,在当前的实体类 与server的实体类产生对应关系， 如果tp的实体类执行删除，同样service端对应的BP.WF.Flow 实体类也执行对应的方法,这样一来，就可以保障业务逻辑的执行一致性.

![输入图片说明](https://images.gitee.com/uploads/images/2022/0712/234322_dfb58c64_358162.png "屏幕截图.png")

#### 关于反射.
1. TS实体类目前无法实现发射，就是通过类名的方式获得实体类，要实现反射必须在ClassFactory.GetEn里面获取.
1. 我们打开该类，就可以看到手工注册的方法.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/080250_71ee246a_358162.png "屏幕截图.png")

1. 获得反射的方法.

```typesctipt
 const emp=ClassFactory.GetEn("BP.Port.Emp");
 const emps=ClassFactory.GetEn("BP.Port.Emp");
```

