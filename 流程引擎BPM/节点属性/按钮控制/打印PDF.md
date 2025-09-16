**配置说明**

- [插件官网](https://wkhtmltopdf.org/)
- [下载地址](https://wkhtmltopdf.org/downloads.html)

在节点属性 -> 打印中启用 `打印pdf` 功能，具体步骤如下图所示：

![屏幕截图](https://foruda.gitee.com/images/1736321761790684552/ed020ce0_4929350.png)

**Windows 中安装 wkhtmltopdf 插件**

  将源码中的 `jflow-web\src\main\webapp\DataUser\ThirdpartySoftware\wkhtmltox` 目录下的 exe 文件放入服务器的相应位置。具体操作如下图所示：

![屏幕截图](https://images.gitee.com/uploads/images/2021/0519/170935_80f19c13_8949271.png)

**Linux - ContOS 中安装 wkhtmltopdf 插件**

```bash
# 安装依赖
yum install -y xorg-x11-fonts-75dpi xorg-x11-fonts-Type1 libjpeg libXrender libXext

# 下载 rpm 包
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox-0.12.6-1.centos7.x86_64.rpm

# 安装 rpm 包
rpm -ivh wkhtmltox-0.12.6-1.centos7.x86_64.rpm
```
**Linux - Ubuntu 中安装 wkhtmltopdf 插件**
```bash
# 安装依赖
sudo apt-get install libxfont1 xfonts-encodings xfonts-utils xfonts-base xfonts-75dpi

# 下载 deb 包
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6-1/wkhtmltox_0.12.6-1.bionic_amd64.deb

# 安装 deb 包
dpkg -i wkhtmltox_0.12.6-1.bionic_amd64.deb
```

**运行效果**

![屏幕截图](https://images.gitee.com/uploads/images/2021/0519/171950_c878177b_8949271.png)

**中文乱码或者空白解决方法**
- 如果wkhtmltopdf中文显示空白或者乱码方框
- 打开windows c:\Windows\fonts\simsun.ttc拷贝到linux服务器/usr/share/fonts/目录下,再次生成pdf中文显示正常
