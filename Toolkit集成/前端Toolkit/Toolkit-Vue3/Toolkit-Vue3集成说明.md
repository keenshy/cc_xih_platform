#### 1.概要说明
- Toolkit的作用：Toolkit 是一个对ccfast的页面接口、API接口的实例集合。
- Toolkit的安装没有数据库，连接的是 http://vue3.ccbpm.cn 服务来完成的。
- 因为vue3的环境引用的文件较多，平台也较多，所以使用toolkite是采用页面功能引用的模式开展的。
- ccfast 提供了两种类型的接口: 页面功能引用，RestFull模式的WebApi接口。
- 页面功能引用：http://ccfastserve.xx/WF/Port?DoWhat=xxx&Token=xxxxx 把返回的页面嵌入到自己的开发架构里。
- ResutFull接口：通过webApi的模式获取json数据，范围：流程引擎、表单引擎、低代码功能，比如：发送、退回、移交。
#### 2.使用步骤
1. 首先下载到本机，请参考章节5。
1. 把Toolkit目录copy到自己的应用系统前台文件夹，该文件夹里包含 WebUser.ts、Dev2Interface.ts文件。
1. 组织结构集成：做好ccbpm的集成，请参考组织结构集成章节。
1. 登录集成：参考Toolkit的demo，集成Login窗口获取token。
1. 功能页面集成：参考ToolkitVue3的Demo。
1. API接口集成：参考ToolkitVue3的Demo，固定资产调用流程发起。

#### 3.应用结构
- 如下图:
- ![输入图片说明](https://foruda.gitee.com/images/1740295417359130484/ae11ace8_358162.png "屏幕截图")
- 发起-工作处理器
- ![输入图片说明](https://foruda.gitee.com/images/1740295302600629788/31e754fa_358162.png "屏幕截图")
#### 4.开发接口内容
![输入图片说明](https://foruda.gitee.com/images/1741084692930595831/16dd8712_358162.png "屏幕截图")
#### 5.下载地址
- 下载地址: https://gitee.com/opencc/CCFast
- 文件： ![输入图片说明](https://foruda.gitee.com/images/1740292176041624779/ddd92924_358162.png "屏幕截图")
- 不需要安装数据库，一个纯粹的vue3+typescript框架。

#### 配置说明
- 打开配置文件如下：默认的前端服务器、后端服务器。
- ![输入图片说明](https://foruda.gitee.com/images/1740294473611901282/105ee1bc_358162.png "屏幕截图")
#### 登录窗口
- 登录窗口
![输入图片说明](https://foruda.gitee.com/images/1748832322181039121/d0d35175_358162.png "屏幕截图")
- 如何获取token? 请参考代码：根据用户名、密码，生成一个私钥，然后调用端口获取token。
- 这个token是在访问服务器功能时必选的参数。
#### 主页面
- 流程前端用户操作：发起、待办、在途、抄送。
- 流程设计部分：组织、流程、表单、低代码、数据源。
- 低代码部分前端：单据、实体。
- 如下图:
![输入图片说明](https://foruda.gitee.com/images/1740292334640574143/5176514d_358162.png "屏幕截图")
##### 1.流程引擎前端-页面功能调用
- 前端页面包含：发起、待办、在途、已完成、查询、抄送等功能页面。
- 这些页面是通过访问ccfast指定的页面传入token加访问的标记完成，比如：发起、待办。
- 发起：http://vue3.ccbpm.cn/#/WF/Port?DoWhat=Start&Token=xx 调用发起页面。
- 待办：http://vue3.ccbpm.cn/#/WF/Port?DoWhat=Todolist&Token=xxxx 调用待办。
- 更多的格式参考：实例，帮助文档参考：二次开发接口\功能页面调用。
##### 2.流程引擎前端-API功能调用
- 通过访问ccfast的后端服务器，restfull接口，输入参数，返回json的方式获取发起、待办、抄送接口。
- 当ccfast的提供的页面不能满足您的要求的时候可以采用此方案。
##### 3.流程引擎前端-管理员功能调用
- 管理员用到的功能，有如下4个：
- 组织：组织结构管理
- 流程：流程设计
- 表单：表单设计、实体、单据
- 数据源：本机数据源、外部数据源
##### 4.低代码前端调用
- 菜单调用
- 实体、单据调用
- 大屏、数据列表调用
