#### html5版本创建流程提示：

问题描述：创建流程错误 null

![输入图片说明](https://gitee.com/uploads/images/2018/0131/153648_5f7d8c1d_106651.png "31.png")

        原因分析：部署环境问题导致，
        解决方案：修改tomcat-server配置，双击servers
 
配置如下图所示
    
![输入图片说明](https://gitee.com/uploads/images/2018/0131/153629_1c640836_106651.png "32.png")
#### html5版本创建流程js报错：

问题描述：报错信息  
![输入图片说明](https://gitee.com/uploads/images/2018/0131/153601_d6121bd6_106651.png "33.png")

原因分析：报错信息开头若为“main.js:load() Exception:”的，一般都是因为workspacce的编码问题导致
解决方案：修改eclipse/myeclipse工具的编码方式：window  -> preference -> general  -> Workspace  找到 Text file encoding ，勾选other修改为utf-8格式。

![输入图片说明](https://gitee.com/uploads/images/2018/0131/153524_2e953b9d_106651.png "34.png")
 
####   html5版本创建流程 名称乱码

        问题描述：创建流程成功，流程名称中文时显示乱码
        原因分析：创建流程时，request请求发送到服务器，中文已乱码，其浏览器默认编码和系统内不一致，系统默认取部署的tomcat编码。
        解决方案：修改部署的tomcat的配置文件server.xml，在端口号的Connector连接器上增加编码方式：URIEncoding="UTF-8"
        例：

![输入图片说明](https://gitee.com/uploads/images/2018/0131/153451_4caf98c7_106651.png "35.png")

####   linux环境运行时连接数据库用户非配置

    问题描述：linux环境运行jflow时，提示连接失败，异常信息提示：不是配置文件jflow.properties配置的用户和密码
    原因分析：linux环境下，其环境变量可能为User和Password，jflow.properties的key值也是user和password，linux默认优先取本地环境变量作为连接数据库的账号和密码，jflow和linux环境变量冲突了。
    解决方案：jflow.properties的key值修改为JFlowUser和JflowPassword，避免和linux环境变量冲突。
####   mysql数据库安装错误

问题描述：mysql数据库安装过程中 页面提示如下信息

 ![输入图片说明](https://gitee.com/uploads/images/2018/0131/153821_ade606e9_106651.png "51.png")

查看后台日志：@异常信息: Illegal mix of collations for operation 'UNION'
原因分析：根据日志信息提示：在执行脚本的过程中，数据库不能识别UNION 操作符，根据数据库提示信息，数据库默认字符集和执行脚本字符不一致导致。
解决方案：修改mysql数据库字符集，jflow默认字符集如图：

 ![输入图片说明](https://gitee.com/uploads/images/2018/0131/153831_c7aa4f88_106651.png "52.png")

####  Linux环境mysql数据库安装失败

问题描述：mysql数据库安装过程中 页面提示如下信息

 ![输入图片说明](https://gitee.com/uploads/images/2018/0131/153841_7a920afb_106651.png "53.png")

查看后台日志如下：

 ![输入图片说明](https://gitee.com/uploads/images/2018/0131/153856_75c6bbbd_106651.png "54.png")

原因分析：用户是在linux下安装的数据库，在linux环境下mysql数据库表名区分大小写
    导致jflow去查询数据库时查询不到对应的表。
解决方案：使用root登录，修改文件 /etc/my.cnf，在配置文件my.conf上面的mysqld字段增加lower_case_table_name=1 ，最后重启MySQL。
####  前端登录发起失败

问题描述：登录前端点击流程，弹出如下提示
           ![输入图片说明](https://gitee.com/uploads/images/2018/0131/153956_39eb6086_106651.jpeg "211.jpg")
后台日志提示如下：
           ![输入图片说明](https://gitee.com/uploads/images/2018/0131/154010_c407058f_106651.png "213.png")

原因分析：根据页面提示和日志提示分析，流程缺少所需表。
解决方案：1、使用admin登录流程设计器（html5和silverlight都可），双击或右键编辑该流程，打开流程后，点击上方的流程检查按钮，会自动创建该流程所需表，
2、检查无报错信息，再次在前端发起该流程即可。若有报错请检查并修改该流程的配置信息（参考流程设计文档）。

