#### 概述
- 请按照如下步骤安装vue3版本的驰骋低代码BPM
- nginx部署
#### 第1步: 下载
- 已有dist文件包的跳过本步骤      
- for java: https://gitee.com/opencc/JFlow
- for .net: https://gitee.com/opencc/ccflow

#### 第2步: nginx部署

- 找到nginx安装目录下的html目录，将dist文件包中的所有文件复制到html目录下（或其他目录也可以）。

#### 第3步: 修改**nginx.conf** 
- ![输入图片说明](https://foruda.gitee.com/images/1741341359681944997/e6a1c294_7353775.png "屏幕截图")
#### nginx.config内容如下：
```
    user  nobody;
    worker_processes 1;
    
    #error_log  logs/error.log;
    #error_log  logs/error.log  notice;
    #error_log  logs/error.log  info;
    
    #pid        logs/nginx.pid;
    events {
        worker_connections 1024;
    }


    http {
        include mime.types;
        default_type application/octet-stream;
        server {
        listen 80;

        gzip on;
        gzip_min_length 1k;
        gzip_buffers 4 16k;
        gzip_http_version 1.0;
        gzip_comp_level 2;
        gzip_types text/plain application/javascript application/x-javascript text/css application/xml;
        gzip_vary on;
        gzip_disable "MSIE [1-6]\.";
        
        location / {
            root ./html;
            index index.html;
            try_files $uri $uri/ /index.html;
            # 如果是html文件，禁用缓存
            if ($request_filename ~* .*\.(htm|html)$) {
                add_header Cache-Control "no-store";
            }
        }

        location /api/ {
            add_header Access-Control-Allow-Origin *; 
            proxy_pass http://localhost:8009/;  # 代理到后端服务
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            client_max_body_size  10m;
            proxy_buffer_size 128k;
            proxy_buffers  32 32k;
            proxy_busy_buffers_size 128k;
        }
    }
}
```
#### 第4步: 修改dist包中_app.config.js中的VITE_GLOB_API_URL，如果是源代码中则修改.env.production文件中VITE_GLOB_API_URL：
![输入图片说明](https://foruda.gitee.com/images/1742268773452905317/55e09761_7353775.png "屏幕截图")

#### 第5步:重启 nginx
- 重启nginx
- 访问前端：地址+端口
#### 第6步:nginx 相关配置的说明

- 通过对nginx.conf文件的配置，部署vue3项目来说，只需要在server添加以下配置就可以
- ![输入图片说明](https://foruda.gitee.com/images/1709527619520484117/2c45aacf_5090226.png "屏幕截图")

- root对应的是前台编译后的文件根路径（如上面的dist文件）。
- index对应的是浏览器访问的导航页面。
- try_files 作用是让 nginx 按照指定的顺序尝试访问多个文件或路径，直到找到可用的文件为止。
- 如上面的配置意味着 nginx 将按顺序尝试访问当前请求的 URI、当前请求的 URI 后加上斜杠、以及  /index.html  这三个路径，如果前两个路径不存在，则返回  /index.html 。