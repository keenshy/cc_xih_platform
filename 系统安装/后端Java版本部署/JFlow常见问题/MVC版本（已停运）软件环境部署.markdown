###  程序下载  
开发环境均可在百度云盘下载
**eclipse 下载：** 
链接：https://pan.baidu.com/s/16Z9TFqFKZaHYkWXf5ydeRw
**maven下载：** 
链接：https://pan.baidu.com/s/1OdXfrezFNF247eEulNmZmg
**tomcat下载：** 
链接：https://pan.baidu.com/s/1YTjX9ZY2cPC7mkuqELUWKA

**tcnative-1.dll下载，tomcat启动错误时【预防】** 
  https://pan.baidu.com/s/1grfikZyvBXedS1IflavW_w


### 代码目录

![输入图片说明](https://images.gitee.com/uploads/images/2018/0723/154350_2f809493_106651.png "屏幕截图.png") 

### 环境搭建
**Eclipse** 双击运行即可。

1.新建JAVA_HOME  路径按自己的实际安装路径

2.新建CLASSPATH  输入`.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar`

3.找到Path追加`;%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;`

测试是否安装成功 win+R cmd 输入 `java -version` ，如果控制台显示jdk版本信息，则表示安装成功，否则检测上述三步。

**Maven** 

下载Maven压缩包，解压到JFLOW目录中，配置环境变量。

1. 新建MAVEN_HOME输入解压后的路径。

2. 找到Path 追加`;%MAVEN_HOME%\bin;`

测试是否安装成功 win+R cmd 输入mvn -v/mvn -version ，如果控制台显示maven版本信息,则表示安装成功，否则检测上述两步。

【提示不成功，可将path中的路径修改为实际盘符路径】

**Tomcat** 

下载Tomcat文件，解压到JFLOW路径中，配置环境变量。

1.新建CATALINA_HOME  输入解压后的路径

2.找到Path追加`;%CATALINA_HOME%\lib;%CATALINA_HOME%\bin;`

测试win+R cmd 输入 CATALINA RUN/START,打开浏览器输入http://localhost:8080/，

看到页面显示`If you're seeing this, you've successfully installed Tomcat. Congratulations!`，则表示安装成功，停止服务CATALINA STOP 即可。

【提示不成功，可将path中的路径修改为实际盘符路径】

**tcnative-1.dll** 
 在tomcat启动过程中，容易出现本地库加载不了的警告信息，将tcnative-1.dll文件，要放到对应的JDK文件bin路径下。

### 代码关联
**Eclipse打开程序** 

Eclipse软件打开后，直接导入现有maven项目，定位JFLOW文件夹勾选所有即可。

![输入图片说明](https://gitee.com/uploads/images/2018/0327/144327_f4483c17_772988.png "333.png")

**Maven配置程序** 

窗口-首选项中，找到maven配置，选择使用已有用户配置文件，在第一个配置文件中找到解压的maven配置setting.Xml文件即可。

(其他默认)
![输入图片说明](https://gitee.com/uploads/images/2018/0327/144615_861e399f_772988.png "4444.png")
 
**Tomcat关联程序** 

在JFLOW项目上，右键选择“Maven”，选择“Update Maven Project”项目，勾选列表中的所有项目即可。
![输入图片说明](https://gitee.com/uploads/images/2018/0327/144821_29984057_772988.png "5555.png")

**对于弹出的Tomcat端口被占用，有两种修改方式：** 

1. 在对应的server.xml文件中修改 所有的port=“”后面的值即可。

![输入图片说明](https://gitee.com/uploads/images/2018/0327/145231_c9c2bdd8_772988.png "66666.png")

2. 在服务器界面中，双击localhost在弹出的界面上修改。

![输入图片说明](https://gitee.com/uploads/images/2018/0327/145300_61a6a564_772988.png "77777.png")

### 数据库配置
![输入图片说明](https://gitee.com/uploads/images/2018/0327/150736_7a7c6606_772988.png "888.png")

**特别说明:** 
1. 数据库用户对该数据库有完全的操作权限.
2. 该数据库要设置不区分大小写.

**数据库安装**
1. 运行 http://localhost:8089/jflow-web/index.htm
2. 接受开源协议并安装.
3. 安装成功后系统自动进入后台设计器页面.
4. 恭喜您安装成功，您可以看我们的视频教程 http://ccflow.org/ke.htm
 




