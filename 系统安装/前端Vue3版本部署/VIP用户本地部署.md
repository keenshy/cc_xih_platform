### 该文档为驰骋的VIP客户准备
1. 我们为VIP客户提供前端100%源代码。
2. 非vip客户，前端为dist包, 该文件使用没有任何限制，它的安装与部署请参考以上章节。

#### 1. 准备工作
1.1 先根据分配的svn账号，把源码下载完。
1.2 安装以下插件：
 - nodejs:20版本及以上
 - vscode开发工具
 - pnpm(后面有介绍如何操作)

#### 2. 用vscode打开，修改配置文件

- env相关配置：
- 开发 => .env.development
- 生产 => .env.production
- 缺省值（默认值） => .env

- 修改配置文件：
- ![图片.png](https://foruda.gitee.com/images/1711703261348276695/6d120727_7353775.png)
- ![图片.png](https://foruda.gitee.com/images/1711703304118874722/1feaf5ba_7353775.png)
- ![输入图片说明](https://foruda.gitee.com/images/1727062838667076837/53cff1cd_5090226.png "屏幕截图")

- 新建终端，输入**node -v**查看node版本

![图片.png](https://foruda.gitee.com/images/1711703375029890204/d8669f33_7353775.png)

- 输入 npm install pnpm -g 或 pnpm install安装pnpm

![图片.png](https://foruda.gitee.com/images/1711703433038674929/70a26052_7353775.png)

#### 3. 输入**pnpm dev**启动项目
```
本地打dist文件包命令执行 pnpm build
```
- ![图片.png](https://foruda.gitee.com/images/1711703829423883921/ba3b0d77_7353775.png)

#### 4. 如果遇到不识别命令情况

- ![1711703511589.png](https://foruda.gitee.com/images/1711703530558651443/5872f3aa_7353775.png)

**解决办法如下：** 
1. 点击左下角开始，找到 Windows PowerShell，点击右键找到更多，找到以管理员身份运行
1. 输入命令：set-ExecutionPolicy RemoteSigned 然后回车
1. 选择：输入A选择全是，或者输入Y选择是
1. 回到VSCode中关闭当前终端，重新打开终端
![图片.png](https://foruda.gitee.com/images/1711703692703084757/7801c696_7353775.png)
1. 重新输入npm install pnpm -g 或 pnpm install安装pnpm
