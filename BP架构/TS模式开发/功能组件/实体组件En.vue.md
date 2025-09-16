#### 说明.
1. 实体类最大的使用场景就是，增删改查，就需要用到En.vue,EnOnly.vue.
2. En.vue是有附属功能的页面, EnOnly仅仅是实体字段的呈现于修改.
3. 典型应用: 节点属性，流程属性，表单属性，人员管理的增删改查.

#### 新建调用格式.
1. 新建： /src/WF/Comm/En?EnName=xxxxxx&Attr1=p1&Attr2=p2
1. EnName必须参数, 如果对其他字段设置默认值，就需要AttrKey=Val. 打开后就是默认值.
1. 比如: /src/WF/Comm/En?EnName=BP.Port.Emp&FK_Dept=1001&Name=新建人员

#### 修改调用格式
1. 修改实体:  /src/WF/Comm/En?EnName=xxxxxx&PKVal=xxxxx
2. EnName,PKVal都是必填参数, 注意此地方于serves端的实体类有区别，不在能使用 No,MyPK,OID传递主键值.
1. 比如:/src/WF/Comm/En?EnName=BP.Port.Emp&PKVal=zhangsan

#### 运行效果


#### 附加：从表组件
1. 从表组件的两种方式:批量编辑模式,查看模式.
1. 批量编辑:
1.1 标准模式
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/093949_ccca4f30_358162.png "屏幕截图.png")
1.1 自定义按钮.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094236_7495ed60_358162.png "屏幕截图.png")
1. 列表编辑:
1.1 标准模式.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094051_7a829e69_358162.png "屏幕截图.png")
1.1 自定义按钮.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094151_8b23a663_358162.png "屏幕截图.png")

#### 附加: 多多对多关系组件.
1. 平铺模式
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094359_a2c0f18b_358162.png "屏幕截图.png")
2. 分组模式
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094417_2f4c915b_358162.png "屏幕截图.png")
3. 树实体结构.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094459_11b94e34_358162.png "屏幕截图.png")
4. 树结构.
![输入图片说明](https://images.gitee.com/uploads/images/2022/0713/094530_c3e8e402_358162.png "屏幕截图.png")

   