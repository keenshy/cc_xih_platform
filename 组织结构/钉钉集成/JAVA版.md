### 钉钉集成说明JAVA版

### 一、创建应用

 **第一步，进入钉钉后台，点击工作台-->应用管理-->创建应用** 
![输入图片说明](https://foruda.gitee.com/images/1730859096611915209/886f616f_4929350.png "屏幕截图")
 **第二步，点击开始，进入钉钉开发平台** 
![输入图片说明](https://foruda.gitee.com/images/1730861832265555850/6e0e59a4_4929350.png "屏幕截图")
 **第三步，创建应用，并填写应用信息** 
![输入图片说明](https://foruda.gitee.com/images/1730862287319192948/b7a6f4ec_4929350.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1730862465898776842/6771c6c1_4929350.png "屏幕截图")
### 二、代码配置

 **第一步，配置钉应用ID、钉应用key、钉应用凭证** 
Ding_AgentID：钉应用ID
Ding_AppKey：钉应用key
Ding_AppSecret：钉应用凭证

创建完应用之后，进入创建的应用，在jflow.properties配置文件中，增加或修改以上三个值。以上三个值所在位置如下：
![输入图片说明](https://foruda.gitee.com/images/1730862975027668517/2d539097_4929350.png "屏幕截图")
 **第二步，配置钉企业ID、钉企业凭证** 

Ding_CorpID：钉企业ID
Ding_CorpSecret：钉企业凭证

在jflow.properties配置文件中，增加或修改以上两个值。以上两个值所在位置如下：
![输入图片说明](https://foruda.gitee.com/images/1695866162406976703/06df061a_790124.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1695866166974639873/9fd44a9d_790124.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1695866173267861917/31757809_790124.png "屏幕截图")

最终的配置文件如下图
![输入图片说明](https://foruda.gitee.com/images/1720496019670824298/2c832195_4929350.png "屏幕截图")

```
#-------钉钉相关配置 Start -------
#启用钉钉推送消息
MessageIsEnableDingDing=1
#打开消息的回调地址，地址格式： 项目地址 + /#/DingDing
messageOfDingDingPath=http://loaclhost:8085/#/DingDing
#钉应用ID
Ding_AgentID=XXXXX
#钉应用key
Ding_AppKey=XXXXX
#钉应用凭证
Ding_AppSecret=XXXXXX
#钉企业ID
Ding_CorpID=XXXXX
#开发者密码
Ding_CorpSecret=XXXXXX
#-------钉钉相关配置 End -------
```

 **第三步，代码发布，发布地址必须通过域名可以访问，端口号不限制** 
### 三、应用配置

 **第一步，白名单配置** 
将ip地址配置到服务器出口
![输入图片说明](https://foruda.gitee.com/images/1695866179954064137/fd456ee3_790124.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1695866184459840500/87286a20_790124.png "屏幕截图")
 **第二步，配置应用首页** 
![输入图片说明](https://foruda.gitee.com/images/1695866190498731609/5bba7652_790124.png "屏幕截图")
 **第三步，配置权限** 
前两步配置完成并保存后，开始权限配置，权限配置分为两个部分，一个是应用可见权限，另一个是接口权限，接口权限主要涉及到个人权限、通讯录管理、身份获取与获取凭证。
![输入图片说明](https://foruda.gitee.com/images/1695866196432444031/13724095_790124.png "屏幕截图")

接口权限除了身份获取与获取凭证必须获取权限之外，通讯录权限必须开放成员信息、部门信息，其他的权限以及个人信息权限，根据实际情况开放。
![输入图片说明](https://foruda.gitee.com/images/1695866203501618011/36b4e72f_790124.png "屏幕截图")
 **第四步，应用发布** 
![输入图片说明](https://foruda.gitee.com/images/1695866209368180242/90578197_790124.png "屏幕截图")
### 四、组织结构对应说明

 **1.只使用钉钉通讯录中的成员** 
需要设置ccbpm系统表port_emp（人员表）中UserID列与成员的帐号对应；
或设置通讯录中人员的手机号与人员表中的Tel列对应
![输入图片说明](https://foruda.gitee.com/images/1695866214412621727/d944c3fa_790124.png "屏幕截图")
 **2.如果部门、岗位、人员都使用** 
需要手动维护或通过接口导入到ccbpm中的port_emp、port_dept、port_station等表，具体可查看（百度也行）ccbpm组织结构表说明。