### 说明

PDF打印时，驰骋bpm系统默认显示水印。如何去掉水印或者对水印进行内容更改，可参照如下流程进行配置。

### 操作

#### .net版本

1. web.config打开配置开关
    
```
    <!--PDF打印时是否添加水印。显示水印：1； 不显示水印：0  -->
    <add key="IsPrintBackgroundWord" value="1" />
    <!--打印水印:用于表单生成PDF文件时，水印中的显示内容-->
    <add key="PrintBackgroundWord" value="驰骋CCBPM" />
```
2. 在【节点属性-按钮权限】配置“PDF水印内容”

3. 如果在【节点属性-按钮权限】没有配置水印内容，那么在打印时会显示web.config中的`<add key="PrintBackgroundWord" value="驰骋CCBPM" />`的内容

#### java版本

1. jflow.properties打开配置开关

```
#PDF打印是否显示水印
IsShowShuiYin=0
#PDF打印是否显示二维码
IsShowQrCode=1
```
2. 可以修改main\webapp\DataUser\InstancePacketOfData\Template目录的模板文件进行自定义设置
![输入图片说明](https://images.gitee.com/uploads/images/2021/0525/155802_72697b89_8949271.png "屏幕截图.png")