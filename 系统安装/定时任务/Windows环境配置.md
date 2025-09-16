#### 1.定时任务的作用

- 通过创建定时任务来执行ccbpmServices脚本，进而实现系统中配置的各种规则。
- 比如：流程-自动发起；节点-自动任务、机器执行、考核规则、处理逾期（超时）；同步待办时间戳。
- 如下，执行内容ccbpmServices.bat
```

@echo off 
echo 正在关闭未关闭的IE进程，请稍等...... 
taskkill /f /im iexplore.exe 

echo -------------开始运行指定的网页页面---------- 
::echo.&pause 

start "" "C:\Program Files\Internet Explorer\iexplore.exe" "http://localhost:2296/DataUser/AppCoder/Default.htm"

echo IE打开完成！ 
::echo.&pause 

ping 127.0.0.1 -n 2 

---taskkill /f /im iexplore.exe

```

#### 2.任务内容

- 在 \DataUser\AppCoder下面有如下两个文件

![输入图片说明](https://foruda.gitee.com/images/1747641684051608721/f8e816bf_5090226.png "屏幕截图")

要查看代码才知道里面的内容，如果您的系统也要定期执行，也可以把内容写入到这里来。

#### 3.在linux环境下配置步骤
- 参考下一篇“JFlow配置定时任务”文章

#### 4.在window环境下配置步骤
- 我们使用windows提供的任务计划功能来配置。

##### 第一步：首先启动任务计划
- ![输入图片说明](https://foruda.gitee.com/images/1747641826894243494/c0243a7b_5090226.png "屏幕截图")
- ![输入图片说明](https://foruda.gitee.com/images/1747641982477109189/650202e4_5090226.png "屏幕截图")
- ![输入图片说明](https://foruda.gitee.com/images/1747642005841723327/b4e80719_5090226.png "屏幕截图")
- ![输入图片说明](https://foruda.gitee.com/images/1747642099778885867/ac2f968b_5090226.png "屏幕截图")
-  ![输入图片说明](https://foruda.gitee.com/images/1747642124323130737/a0113beb_5090226.png "屏幕截图")

##### 第二步：导入CCBPM已经做好的配置文件
- ![输入图片说明](https://foruda.gitee.com/images/1747642505282215280/33027cd1_5090226.png "屏幕截图")
- ![输入图片说明](https://foruda.gitee.com/images/1747642571563164621/a5c4a939_5090226.png "屏幕截图")

##### 第三步：修改配置信息
![输入图片说明](https://foruda.gitee.com/images/1747643135117076482/b9e343ce_5090226.png "屏幕截图")

