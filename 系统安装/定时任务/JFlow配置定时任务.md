### JFlow 定时任务在 Linux 中运行的文档

#### 概述

本文档旨在详细介绍如何在Linux系统中配置和运行`JFlow`的定时任务。通过遵循本文档中的步骤，用户可以确保`JFlow`的定时任务能够按照预期在Linux环境下执行。

#### 使用方法

##### 步骤一：准备脚本文件

1. **定位脚本文件**：首先，找到`JFlow`项目中的脚本文件`ccbpmServices.sh`。该文件通常位于`项目目录\jflow-web\src\main\webapp\DataUser\AppCoder\JFlow`路径下。

2. **复制脚本文件**：将`ccbpmServices.sh`脚本文件复制到`JFlow`的jar包部署目录中。这个目录通常是您运行`JFlow`应用程序的根目录，其中包含了`JFlow`的jar包文件和其他必要的配置文件。

3. **修改脚本文件**：
   - 编辑脚本文件
![输入图片说明](https://foruda.gitee.com/images/1734143539204570749/57292384_4929350.png "屏幕截图")
   - 修改访问地址
![输入图片说明](https://foruda.gitee.com/images/1734143669981447481/f973117a_4929350.png "屏幕截图")
 _按您的需要也可以修改保存日志文件的路径_

4. **增加可执行权限**：确保`ccbpmServices.sh`脚本文件具有可执行权限。您可以使用如下命令来设置权限。 
   ```bash
   chmod +x ccbpmServices.sh
   ```

##### 步骤二：配置定时任务

1. **打开crontab编辑器**：在Linux终端中，输入`crontab -e`命令以打开当前用户的crontab编辑器。

2. **添加定时任务**：在crontab编辑器中，按照cron作业的格式添加一个新的定时任务。例如，如果您希望每天凌晨1点运行`ccbpmServices.sh`脚本，可以添加如下行：

   ```bash
   0 1 * * * /path/to/your/deployment/directory/ccbpmServices.sh
   ```

   请确保将`/path/to/your/deployment/directory/`替换为实际的部署目录路径。

3. **保存并退出**：完成编辑后，按照编辑器的提示保存更改并退出。

##### 步骤三：验证定时任务

1. **检查crontab列表**：通过运行`crontab -l`命令，您可以查看当前用户的所有cron作业，以确保新添加的定时任务已正确配置。

2. **查看日志**：`ccbpmServices.sh`脚本执行后，通常会生成一些日志信息。您可以查看这些日志以确认脚本是否按预期运行。
举例，根据下图查看日志文件：
![日志文件路径](https://foruda.gitee.com/images/1730718108754641410/8ae0db7f_4929350.png "日志文件路径")

