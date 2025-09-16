#### 配置附件保存至 MinIO 的操作指南
- 了解MinIO，基础知识.
- 请按照如下步骤操作.

##### 1.配置步骤
1. **后端配置**：
    - 在后端代码中，完成 MinIO 的相关参数配置，具体参数如下：
      - `MinioHost`：MinIO 服务的主机地址
      - `MinioAccessKey`：访问 MinIO 的密钥
      - `MinioSecretKey`：访问 MinIO 的密钥对应的私钥
      - `MinioBucket`：用于存储附件的存储桶名称
      - `MinioEnabledSSL`：是否启用 SSL 加密（布尔值），默认不启用（0=不启用，1=启用）
    - 配置完成后，重启后端服务，使配置生效。
2. 打开文件: D:\JFlow2024\jflow-web\src\main\resources\jflow.properties
- 找到如下章节，没有找到就把如下内容复制到里面,如下图.
```properties
MinioHost=http://www.yoursystem.com:9000 或者 https://www.yoursystem.com:9000
MinioAccessKey=xxx
MinioSecretKey=xxx
MinioBucket=bpm
MinioEnabledSSL=0
```
##### 2.后端配置图

![输入图片说明](https://foruda.gitee.com/images/1751271722925086167/8d14c4ab_4929350.png "屏幕截图")

##### 3.前端设置：
1. 使用浏览器登录系统。
1. 进入表单页面，找到需要配置附件保存方式的表单项。
1. 点击该表单项旁边的小齿轮图标，打开附件属性设置页面。
1. 在属性设置页面中，找到“保存方式”选项。
1. 从下拉菜单中选择“保存到MiNiO分布式存储”。
1. 如下图:
![输入图片说明](https://foruda.gitee.com/images/1751271784584342259/eaccc8d9_4929350.png "屏幕截图")

1. 完成上述步骤后，附件将自动保存至 MinIO 分布式存储系统。