### OSS部署
 #### 第1步：下载
- 已有dist文件包的跳过本步骤
- for java: https://gitee.com/opencc/JFlow
- for .net: https://gitee.com/opencc/ccflow

 #### 第2步：将dist文件包复制到OSS创建的Bucket中

![输入图片说明](https://foruda.gitee.com/images/1709518805465428485/4f3d43d0_5090226.png "屏幕截图")

    注意：如果有要修改配置项，操作如下图：
    后台地址：VITE_GLOB_API_URL = localhost:2296 (例：本地地址，使用时需改为使用的域名跟端口号)
    如使用的后台是ccflow：VITE_GLOB_APP_SHORT_NAME: 'ccflow',VITE_GLOB_PLATFORM :'CCFLOW'
    如使用的后台是jflow：VITE_GLOB_APP_SHORT_NAME :'jflow',VITE_GLOB_PLATFORM :'JFLOW'

![输入图片说明](https://foruda.gitee.com/images/1709518878501886052/3bc4c4b2_5090226.png "屏幕截图")

 #### 第3步：部署完成需要到阿里云控制台–>CDN–>进行刷新预热即
![输入图片说明](https://foruda.gitee.com/images/1709519112032353561/4cc2052a_5090226.png "屏幕截图")
![输入图片说明](https://foruda.gitee.com/images/1709519119686483504/26553224_5090226.png "屏幕截图")