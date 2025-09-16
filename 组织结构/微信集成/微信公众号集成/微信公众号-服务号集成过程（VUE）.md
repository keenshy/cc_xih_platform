### 微信公众号集成配置指南

#### 一、公众号基础权限要求

1. **公众号类型**：
   - 必须为服务号，因为服务号提供了更丰富的接口权限和功能，适合用于企业服务和业务推广。
   - [注册服务号](https://kf.qq.com/faq/120911VrYVrA130619v6zaAn.html) 请参考微信公众平台指引

2. **接口权限**：
   - 发送消息接口：用于向用户发送消息，如文本、图片、语音等。
   - 用户管理接口：包括获取用户基本信息、关注/取消关注列表等，特别指出需要获取用户基金信息（注意：此权限可能需特别申请或不属于标准接口权限，需确认）。
   - 网页授权接口：用于获取用户的OpenID（用户的唯一标识）及用户基本信息（需用户授权）。

#### 二、域名要求

- 域名必须通过ICP备案验证，确保域名的合法性和安全性。
- 域名映射的IP地址端口号必须为80端口，这是为了确保服务能够正常访问和通信。

#### 三、集成配置步骤

1. **配置公众号开发信息**：
   - [登录微信公众平台](https://mp.weixin.qq.com/)，获取公众号的AppID和AppSecret。
![输入图片说明](https://foruda.gitee.com/images/1733741855338348041/b3b2a4a4_4929350.png "屏幕截图")
   - 将这两个值配置到项目的配置文件:
     - Java版配置文件`jflow.properties`，参数名分别为`GZHAppID`和`GZHAppSecret`。
     ```properties
     GZHAppID=wxf***********
     GZHAppSecret=***********
     ```
     - .NetCore版配置文件`app.config`，参数名分别为`GZHAppID`和`GZHAppSecret`。
     ```xml
     <!-- 公众号AppID -->
     <add key="GZHAppID" value="wxf***********"/>
     <!-- 公众号AppSecret -->
     <add key="GZHAppSecret" value="***********"/>
     ```

2. **配置IP白名单**：
   - 在微信公众平台的“设置与开发-开发接口管理-账号开发信息-IP白名单”中，设置服务器的出口IP地址。
   - 如果有多个出口IP，需要逐一添加，每行一个IP地址。
![输入图片说明](https://foruda.gitee.com/images/1733751892561039330/65ca7d92_4929350.png "屏幕截图")

3. **设置授权回调域名**：
   - 在微信公众平台的“设置与开发-账号设置-功能设置-网页授权域名”中，设置授权回调域名。
   - 注意，回调域名不能包含http或https前缀，只需填写域名本身。
![输入图片说明](https://foruda.gitee.com/images/1733752137061949487/7dcb7328_4929350.png "屏幕截图")

4. **配置公众号菜单**：
   - 有两种方式配置菜单：直接在微信公众平台自定义菜单中配置，或通过代码配置。
   - 若选择代码配置，需先启用服务器配置，并验证URL。验证通过后，可通过代码动态配置菜单。
   - 微信公众平台中配置自定义菜单：
   ![输入图片说明](https://foruda.gitee.com/images/1733752306248676393/965685de_4929350.png "屏幕截图")
   ```http
   https://open.weixin.qq.com/connect/oauth2/authorize?appid=wxf481e08a54e706c2&redirect_uri=http%3a%2f%2fwww.aaa.com%2f%23%2fWeChatService&response_type=code&scope=snsapi_userinfo&state=Home#wechat_redirect
   ```   
   - vue的回调链接地址：`http://www.aaa.com/#/WeChatService` 请对此链接进行urlEncode处理（使用下面的在线工具）
   - 以下是菜单URL的参数说明：

   | 参数             | 是否必须 | 说明                                                         |
   | ---------------- | -------- | ---------------------------------------------------- |
   | appid            | 是       | 公众号的唯一标识                                             |
   | redirect_uri     | 是       | 授权后重定向的回调链接地址， 请使用 urlEncode 对链接进行处理，[在线URL编码工具](https://www.toolhelper.cn/EncodeDecode/Url?type=2) |
   | response_type    | 是       | 返回类型，请填写code                                         |
   | scope            | 是       | 应用授权作用域，snsapi_base （不弹出授权页面，直接跳转，只能获取用户openid），snsapi_userinfo （弹出授权页面，可通过openid拿到昵称、性别、所在地。并且， 即使在未关注的情况下，只要用户授权，也能获取其信息 ） |
   | state            | 否       | 重定向后会带上state参数，开发者可以填写a-zA-Z0-9的参数值，最多128字节 |
   | #wechat_redirect | 是       | 无论直接打开还是做页面302重定向时候，必须带此参数            |
   | forcePopup       | 否       | 强制此次授权需要用户弹窗确认；默认为false；需要注意的是，若用户命中了特殊场景下的静默授权逻辑，则此参数不生效 |

   - URL详细说明请参考[公众号文档](https://developers.weixin.qq.com/doc/offiaccount/OA_Web_Apps/Wechat_webpage_authorization.html#0)

5. **注册与登录**：
   - 用户首次登录时，需进行微信授权，并注册手机号。手机号需存在于组织的用户信息中。
   - 注册过程实际上是将用户的OpenID与手机号进行关联，以便后续实现免登录功能。
   - 用户完成授权和手机号注册后，即可登录系统并享受相关服务。