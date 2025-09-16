#### 数据库连接配置
- 存储在:D:\JFlow2024\jflow-web\src\main\resources\application.properties
- 按照说明配置数据库连接.

#### 后端全局文件配置内容 For java 的 D:\JFlow\jflow-web\src\main\resources\jflow.properties

```properties

###### 基础配置项.

# 运行模式：0=工具运行/war包，1=jar包 
IsStartJarPackage=0

# CCBPM 运行模型：0=单组织，1=集团版，2=SAAS 他们的不同请参考组织结构集成部分.
CCBPMRunModel=1

# 集团岗位模型：0=每个组织一套，1=整个集团一套，2=每个部门一套
GroupStationModel=1

# Token验证模式：0=宽松，1=唯一设备登录
TokenModel=0

# 工作ID生成模型  0=按照顺序生成， 1=随机生成.
GenerWorkIDModel=1

# 组织结构来源：0=数据库，1=WebServices，2=AD
OSDBSrc=0


# =================== 用户与认证相关 ===================
# 用户默认密码（仅用于测试环境）
UserDefaultPass=123

# 用户登录密码保存到数据库时的加密方式 0:无    1:md5   2：BCrypt
IsPasswordEncryptionType=0

#用户登录密码修改时的校验类型   0:无    1: 8-20位字符,必须包含大小写字母、数字。在密码中不得包含用户名
PassWordComposeType=0

# 用户第一次登录是否强制修改密码：0=否，1=是
IsPassWordChangeBYFirstLogin=0

#用户登录密码强制修改频率（天）  0:无
PassWordChangeCycle=0

# AES加密key(登录时密码传输加密key)
IsEncryptionKey=lCCqkL1BfSwt2M@5

# 是否启用用户名密码加密：0=否，1=是
IsEnablePasswordEncryption=0
# =================== Redis 缓存配置 ===================
# Redis 存储路径前缀
RedisCacheKeyPrefix=xzd:redisCache09:

# =================== 主机与服务地址 ===================
# 服务器 URL（用于流程服务）生成连接所用,比如：点击邮件的连接，可以打开待办工作....
HostURL=http://127.0.0.1:8089/jflow-web

# API 接口地址
APIHostURL=http://127.0.0.1:8089/jflow-web

# Vue3 访问地址（二维码扫描功能）
HostURLVue3=http://127.0.0.1:3000 


# 应用编号（JY统一身份认证）
AppID=c1b3708d853f4b7b

# =================== 文件与附件配置 ===================
# 附件保存位置
SavaPath=Temp/App/

# 富文本上传路径（注意跨平台兼容性） 
RichTextBoxAttached=~/DataUser/RichTextBoxAttached/

# 图片处理器配置
ChartImageHandler=storage=file;tiemout=20;dir=~/DataUser/TempImageFiles/  

# 附件上传是否加密：0=否，1=是
IsEnableAthEncrypt=0

# 是否上传文件到 FTP：0=否，1=是
IsUploadFileToFTP=0

# 可打开的文档类型（小写）
OpenTypes=doc,docx,pdf,xls,xlsx

# RTFT 打印从表是否每页显示表头：0=否，1=是
DtlPageIsShowHeader=0

# PDF 打印是否显示水印：0=否，1=是
IsShowShuiYin=0

# PDF 打印是否显示二维码：0=否，1=是
IsShowQrCode=0

# =================== 第三方服务配置(用于系统集成) ===================
# 邮件发送设置- 发送邮件信息.
SendEmailHost=smtp.126.com
SendEMailPort=25
SendEmailAddress=ccbpmtester@tom.com
SendEmailPass=#CC#feaf26bbb6a6a9289b919eaee9f601c4
SendEamilEnableSsl=1

# 微信企业号配置
CorpID=323232xxxxx
AppSecret=54545xxx

# 钉钉配置
Ding_AgentID=
Ding_AppKey=
Ding_AppSecret=123123
Ding_CorpID=
Ding_CorpSecret=434343

# OnlyOffice 配置
onlyoffice_ip=http://192.168.1.16:8019
onlyoffice_api=http://192.168.1.16:10086

# MinIO 配置（未启用可注释）
MinioHost=http://localhost:9000
MinioAccessKey=minioadmin123
MinioSecretKey=minioadmin123
MinioBucket=test001
MinioEnabledSSL=0

# OSS 配置（未启用可注释）
OSSEndpoint=https://oss-cn-hangzhou.aliyuncs.com
OSSAccessKeyId=***********
OSSAccessKeySecret=***********
OSSBucketName=examplebucket
BucketSubPath=/jflow

# =================== 系统行为控制 ===================
# 是否调试模式：0=否，1=是
IsDebug=0

# 是否禁用帮助信息：0=不禁用，1=禁用
IsDisHelp=1

# 流程结束后是否删除注册数据：0=否，1=是
IsDeleteGenerWorkFlow=0

# 是否启用消息机制：0=否，1=是 如果启用则发送消息.
IsEnableSysMessage=1

# 是否启用用户状态检查：0=否，1=是 , 存储在 Port_Emp 的EmpSta 表， 0=不启用，1=启用.
IsEnableCheckUseSta=0

# 是否启用共享任务池：0=否，1=是
IsEnableTaskPool=1

# 是否启用草稿：0=否，1=是
IsEnableDraft=1

# 是否启用优先级：0=否，1=是
IsEnablePRI=0

# 是否启用制度：0=否，1=是
IsEnableZhiDu=0

# 是否启用数值类型空值处理：0=否，1=是， 创建字段的时候是否启用空值?
IsEnableNull=1

# 分页大小（建议不低于5）
PageSize=15

# DDL最大显示行数，超过显示"..."
MaxDDLNum=12

# 默认语言：CH=简体中文
SysLanguage=CH

# 初始化连接池数量
InitConnNum=10

# 系统编号（不要修改）
SysNo=CCFlow
SysName=驰骋工作流程管理系统

# 客户编号与名称,  可以实现个性化的业务处理. 
CustomerNo=YNJTJflow
CustomerName=XXX集团公司

# 每次取最大数据行数（不要修改）
TopNum=999999

# 群集 IP 地址
CIP=127.0.0.1

# 服务信息（异常通知）
ServiceMail=ccflow@ccflow.org
ServiceTel=0531-82374939

# 公司标识
CompanyID=#CC#6d80f2dc15b2df8693a00168e7ed1d35

# 版权信息
About=济南驰骋信息技术公司研发@2003-2018

# 服务类型（tomcat/jetty）
Service=tomcat

# 是否在已完成与在途中显示抄送：0=否，1=是
IsAddCC=0

# 辅助管理员账号
adminers=admin,system,

# 用户信息显示格式 @0=UserID,UserName@1=UserNo,@2=UserName
UserInfoShowModel=2

# 是否启用流程设计师中的用户名显示：0=否，1=是
FlowDesignerIsShowUserNameIsNode=1

# 是否启用开始与结束虚拟节点：0=否，1=是
FlowDesignerIsEnableStartEndNode=1

# 是否启用树形表单空值检查（测试用）：0=否，1=是
IsEnableCheckFrmTreeIsNull=0

# 是否启用审核标签展示模式：0=单标签汇总，1=按配置展示
WorkCheckShow=1

# 消息接口地址
HandlerOfMessage=http://localhost:8085/ControllerOfMessage/SendMessage

# 顶级部门默认主键
DeptDefaultNo=100

# VSTO 插件版本
VstoExtensionVersion=1.1.0.87

# API 密钥（备用）
APIKey=
SecretKey=

#用户的操作日志是否记录数据库(访问，登录，退出以及其他操作）   0:否   1:是
IsEnableUserLog=0

```