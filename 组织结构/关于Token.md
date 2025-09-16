#### 1.Token的定义
- 用于系统之间访问功能的凭证。
- 比如: 访问待办、发起、在途、抄送的API 的Json数据。
- CCbpm系统中token默认失效时间为300分钟。
![输入图片说明](https://foruda.gitee.com/images/1740732498285635583/14d98ccc_7353775.png "屏幕截图")

#### 2.访问CCbpm接口时，如何获得token
1. 在本地将用于访问接口的用户名以及密码生成一个秘钥，我们称为privateKey, 格式：
   秘钥格式：userNo+MD5(userNo + DateTime.Now.ToString("yyyy_MM_dd") + password)，MD5形式为32位大写
2. 调用ccbpm的API接口，返回token
 ![输入图片说明](https://foruda.gitee.com/images/1740732845883793315/3c026d8a_7353775.png "屏幕截图") 

- 访问ccbpm的api接口
 ![输入图片说明](https://foruda.gitee.com/images/1740732969750709304/f2790925_7353775.png "屏幕截图")

#### 3.Token的模式：TokenModel

##### 配置方式
- ForJava: 位于jflow.properties
![输入图片说明](https://foruda.gitee.com/images/1740733031241058351/c64f649c_7353775.png "屏幕截图")
- For.Net：位于app.config
![输入图片说明](https://foruda.gitee.com/images/1740731314629799757/ecd0a809_358162.png "屏幕截图")
##### 1.宽泛模式
- Token失效时间没有限制
##### 2.严谨模式
- Token失效时间按照默认设置的时间
- 注意：严谨模式下，测试过程中会出现Token失效时间短的情况。
  原因：两人或者多人同时登录admin，有人退出，消掉了admin的Token。
  解决办法：TokenModel设置为0，宽泛模式。
#### 4.数据库结构设计
- Port_Token
![输入图片说明](https://foruda.gitee.com/images/1740733610487382439/b7d07a7d_7353775.png "屏幕截图")
- WF_Emp
![输入图片说明](https://foruda.gitee.com/images/1740733597078676917/a1962408_7353775.png "屏幕截图")