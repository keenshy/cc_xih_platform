#### 关于
1. TS架构也成为TypeScript架构, 他是利用typescript的面向对象的编程思想把bp架构的实体实现方式在前端使用TypeScript实现一遍.
2. TS架构保留了H5模式下的 httphandler 与 Entity, Entities 的语法使用习惯.
3. TS架构把页面的模式高度的抽象出来，使用基类，页面类的模式展现出来.
#### 关于保留H5模式下的用法.
1. Httphandler 使用方式没有变化，就是在执行前增加一个await 就好。
2. 原来执行的方法有点变化，如下代码.


```javascript
//H5的语法.
var emp = new Entity("BP.Port.Emp");
emp.No = "zhangsan";
emp.Retrieve();

```
```typescript
//TS的语法.
const emp = new BSEntity("BP.Port.Emp");          
emp.No = "zhangsan";
await  emp.Retrieve();

```


  
     
   
#### 实体基类
![输入图片说明](https://images.gitee.com/uploads/images/2022/0712/232211_5f31c7e4_358162.png "屏幕截图.png")

#### 实体类的写法.

```typescript
import { EntityNoName } from '/@/bp/en/EntityNoName';
import { UAC } from '/@/bp/en/Map/UAC';
import { Map } from '/@/bp/en/Map/Map';
import { EntitiesNoName } from '/@/bp/en/EntityNoName';
import WebUser from '../web/WebUser';

// 班级
export class BanJi extends EntityNoName {
  constructor(pkval?: string) {
    super('TS.Demo.BanJi');
    if (!!pkval) this.setPKVal(pkval);
  }

  // 实体的权限控制
  public override get HisUAC() {
    const uac = new UAC();
    if (WebUser.No === 'admin') {
      uac.IsDelete = true;
      uac.IsUpdate = true;
      uac.IsInsert = true;
    } else {
      uac.IsUpdate = true;
    }
    return uac;
  }

  public override get EnMap() {
    const map = new Map('Demo_BanJi', '班级');
    map.CodeStruct = '3';
    map.IsAutoGenerNo = true;
    map.AddTBStringPK('No', null, '编号', true, true, 3, 3, 3);
    map.AddTBString('Name', null, '名称', true, false, 0, 50, 200);
    map.AddTBString('BZR', null, '班主任', true, false, 0, 50, 200);
    map.AddTBString('Tel', null, '班主任电话', true, false, 0, 50, 200);
    this._enMap = map;
    return this._enMap;
  }
}

//班级s
export class BanJis extends EntitiesNoName {
  get GetNewEntity(): EntityNoName {
    return new BanJi();
  }
  constructor() {
    super();
  }
}

```

