### 准备工作

1. **下载源码**：
   - 通过下载链接获取源码：[JFlow(开源)](https://gitee.com/opencc/JFlow)。 https://gitee.com/opencc/JFlow
   - 如需要获取内网版本请[联系我们](https://gitee.com/opencc/JFlow/wikis/pages)

2. **创建数据库**：
   - 创建一个新的空白数据库。
   - 支持的数据库类型包括：`MySQL`, `Oracle`, `SQLServer`, `DB2`, `达梦`, `Informix`, `PostgreSQL`, `UX`, `KingBaseR3`, `KingBaseR6`。

3. **依赖环境**：
   - 部署及本地运行依赖：`jdk1.8`。
   - Maven版本要求：`3.5+`。

### 1. 修改配置文件

- **修改系统运行模式**：
  ![屏幕截图](https://foruda.gitee.com/images/1734309703818908670/70824c38_4929350.png "输入图片说明")

- **修改数据库连接文件**（MySQL数据库不区分大小写）：
  ![数据库连接](https://foruda.gitee.com/images/1709519827246841001/86efb0cf_5090226.png "输入图片说明")

- **修改项目端口号**：
  ![屏幕截图](https://foruda.gitee.com/images/1709520257860167226/33a5b56e_5090226.png "输入图片说明")

### 2. IDEA运行配置项

- 配置项应与截图一致，配置完成后点击运行。
  ![屏幕截图](https://foruda.gitee.com/images/1709521783637877295/2103e1ea_5090226.png "输入图片说明")

### 3. 文件部署

- **修改`jflow.properties`文件**：
  - `jflow-web/src/resources/jflow.properties`中的`IsStartJarPackage=1`（`0`表示本地运行，`1`表示发布jar包）。

- **本地生成jar包**：
  ![屏幕截图](https://foruda.gitee.com/images/1709524811650846923/55caf19e_5090226.png "输入图片说明")

#### 3.1 Linux系统启动命令

```sh
nohup java -jar xxx.jar &
```

#### 3.2 Windows下通过脚本启动jar包

- 创建一个以`.bat`为后缀的文件，并写入以下代码：

```batch
@echo off
start javaw -jar xxx.jar
exit
```

### 4. 执行安装系统

- 项目运行后，进入安装界面。安装执行后，系统会自动写入系统表，可能需要一些时间。
  ![屏幕截图](https://foruda.gitee.com/images/1709519987098798679/5394a549_5090226.png "输入图片说明")
