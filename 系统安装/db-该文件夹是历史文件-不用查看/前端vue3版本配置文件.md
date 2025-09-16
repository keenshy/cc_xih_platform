## 概述

1. 全局配置文件包含两部分 js文件配置与 应用后台全局配置.
2. js的全局配置文件位于  **/DataUser/JSLibData/CommonShowConfig.js**   如下图. java/.net 内容一样.
![输入图片说明](https://images.gitee.com/uploads/images/2021/0217/201721_eb2ed26c_980781.png "屏幕截图.png")
3. 应用的全局配置文件for:.net 是web.config 文件, for:java的是. 
4. 这两个全局配置文件内容都是相同的.

## 前端全局文件配置内容.

```
/*
1. 该页面旨在解决各个项目所需功能显示问题，定义各个‘是否显示’变量.
2. 为了不与其他字段冲突,命名加前缀'Hide_'
3. 根据项目差异，自行定义，自行调用. 
*/
var CommonConfig = {

   Hide_IsRead:true, //轨迹中是否显示已阅读: true 显示
   Hide_IsOpenFrm:true, //时间轴中是否显示查看表单:true 显示
   Hide_HastenWork:true, //在途是否显示催办按钮:true 显示
   Hide_IsTodoList:true, //待办列表中是否显示查看授权:true 显示
   UserICon:"@basePath/DataUser/Siganture/", //默认的用户签名地址
   UserIConExt:".jpg",
   ReturnWin_IsBackTracking_Selected: false,  //是否强制设置退回并原路返回?
   ReturnWin_IsKillEtcThread_Show:false, //是否显示:全部子线程退回.

   //是否记录用户登陆，发送日志
   IsRecordUserLog:false,

   //审核组件是否显示常用短语
   IsShowWorkCheckUsefulExpres:true,

   //附件信息配置
   IsOnlinePreviewOfAth:true, //是否在线预览
   PreviewPathOfAth: "http://doc.ccbpm.cn",//附件预览服务器地址，在上传附件后预览时可配置此处的预览服务器地址
   IsHideMobileBack:false,//是否隐藏移动端返回标签
    RichTextType:'tinymce'


}




