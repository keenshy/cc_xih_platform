#### 说明
- 部署ccflow到IIS的过程.
- 补充常见的问题.
#### 步骤
1. 开始->> 运行->> 输入 inetmgr 打开IIS管理器.
1. 确认您的机器已经安装上了.net4.5.2, 并且，启用了它
   - For Win7用户: 把鼠标点在Internet信息服务(IIS)管理器的根节点，找到 IIS 分组中的 [IASPI 和CGI的限制] 图标，确认ASP.NET v4.0 相关的dll是否被允许.
   - For Win2003用户: Internet 信息服务树上找到 Web服务扩展. 确认 ASP.NET v4.0.*** 是存在或者被允许? 如果没有找到 ASP.NET v4.0 则是您没有安装.net4.0 Framework, 请下载安装解决.
1. 建立网站, 网站名称为CCFlow6  主目录为: D:\ccflow\CCFlow , 应用程序池为 ASP.NET v4.0 Classic. (建议单独建立一个应用程序池.)
1. 启动流程设计器 
1. 流程设计器进入地址:` http://localhost:5853/Default.htm`
1. 超级用户:admin  密码: 123
 
#### 说明
- 第一次进入后，会提示您安装与初始化ccflow数据.
- 注意选择是否是要安装demo .
- 安装成功会ccflow 会自动转入设计器.
- 如果中途安装失败，您需要删除数据库重新建立，重新安装.   
#### 常见问题
1. 在internet 信息服务(iis) 中， web 服务扩展 asp.net v4.xxxxxx 的dll 没有被允许.
   - 如果找不到，就是没有安装iis的程序扩展功能。
   - 控制面板-> 程序和功能-> 在左边有打开或者关闭windows功能. 把 Internet information services. 与 Internet 信息服务 全部选择上.
2. 没有注册 asp.net 到iis 上. 需要执行如下命令.

         cd C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319   (32位)
         cd C:\WINDOWS\Microsoft.NET\Framework64\v4.0.30319 (64位)
         aspnet_regiis.exe -ua
         aspnet_regiis.exe -i	  

3. 出现用户名及密码错误，请在web.config 文件中.
   - <identity impersonate="true" userName="administrator" password="jiaozi"/> 中的 impersonate="true" 修改成 impersonate="false" 或者填写正确的密码，也可以把  impersonate="false" 	 

4. 造成流程设计器不能正常打开的原因:有可能是c:\windows\temp 目录访问权限有限制, 修改一下该目录的访问权限，比如everyone都可以读写试一下.(不建议这样)

5. 在按下安装一步时，遇到创建表或者数据库的错误.
   - 指定连接里面数据库用户没有权限，导致错误。
   - web.config 中的数据库类型设置错误。解决方法：<add key="AppCenterDBType" value="MSSQL" />
6. 用户权限问题.
   - 如果出现:C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files”的写访问权限的错误提示. 解决办法:把“IIS_IUSERS”和你自己的系统用户赋予它操作C：\WINDOWS\TEMP文件夹的权利，重新启动IIS，并尝试再次运行Web应用程序。

7. 如果以上方式都不奏效.

        cd C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319
        aspnet_regiis.exe -ua
        aspnet_regiis.exe -i

   - 重新安装，就有可能解决，此时可以寻求你的同事解决。

8. VS2010+IE8 调试提示 “找不到元素”.
   - Open RegEdit //打开注册表编辑器
   - Browse to HKEY_LOCALMACHINE -> SOFTWARE -> Microsoft -> Internet Explorer -> Main
   - Set TabProcGrowth to 0 //设置 TabProcGrowth 的值为 0

9. 当前ccflow的工作模式为集成模式，您没有安装或者成功配置CCGPM,ccflow的BPM工作模式，必须依赖CCGPM才能运行.

   - 如果需要集成模式，请先安装CCGPM，然后安装ccflow;
   - 或者改为简单模式：请在web.config 文件中把OSModel 改为0.

10. 在  oracle 的安装的时候会越到大小写敏感问题,我们需要被安装的mysql数据库不要区分大小写.

11. Visual Studio 2019无法启动IIS Express的解决办法：以管理员身份打开Visual Studio 2019，然后从文件菜单打开ccflow.sln

12. 流程页面图标显示有问题，如下图
![如图](https://images.gitee.com/uploads/images/2021/1120/114802_d4a8c2f9_5090226.png "微信图片_20211120113547.png")

   - 解决方式：在web.config里的<system.webServer>中添加如下内容就可以正常显示。
```
   <staticContent>
      <remove fileExtension=".woff2" />
      <mimeMap fileExtension=".woff2" mimeType="font/woff2" />
   </staticContent>
```
