### 概述
标题：表单字段输入验证。
关键字: 表单设计器, 字段验证. workflow,ccform, ccBPM。
说明：对控件的用户输入采取输入控制，与输入后的校验。比如校验是否是e-mail, 是否是手机号，身份证号等等。

### 设置步骤

函数库分为：系统函数库、自定义的函数库。
系统函数库是ccBPM系统自带的函数库，它包括一些基本的，通用类型的验证，比如：电话、邮件、邮政编码。
如果验证需要特殊的验证，那就需要自定义函数库了，如何定义个性化的函数请参考下一章节。
点保存按钮就可以了，系统将会自动返回字段列表。
这样的一个脚本验证就完成了，把它非常方便了为用户的输入完成了验证设置。

### 如何设置自定义验证函数?

按照如下步骤设置：
第1：建立一个js脚本文件。
第2：根据此脚本文件的事件，D:\ccflow\trunk\DataUser\JSLib对应的文件目录里。
比如：onblur事件函数放在onblur目录里，onkeypress事件函数放在onkeypress目录里。
函数名必须为小写,事例如下：
`
function isMobil(ctrl) {
    var patrn = /^[+]{0,1}(\d){1,3}[ ]?([-]?((\d)|[ ]){1,12})+$/;
    if (!patrn.exec(ctrl.value)) 
    {
       alert('非法的手机号码.');
       return false;
    }
    return true
}
`

### 脚本验证的工作原理

系统函数的目录为：
D:\ccflow\trunk\Data\JSLib

用户自定义的函数目录为：
D:\ccflow\trunk\DataUser\JSLib

表单设计器自动产生的脚本文件位与
D:\ccflow\trunk\DataUser\JSLibData

在你执行保存时，表单设计器就把所有的函数调取出来，生成一个脚本验证文件，此文件命名的格式为。表单编号+”.js”。并存放在：D:\ccflow\trunk\DataUser\JSLibData 目录下面。

表单载入时，就把此脚本文件自动的调入到界面上。

### 如何通过获取表单控件值(使用ccform内置函数)？
   我们知道在ccform表单设计器中有4种控件分别是dropdownlistbox, textbox,checkbox,ridionbutton. 
系统内置了三个函数，分别是获取相应对象的值，请参考以上图片。
ReqTB 获取TextBox类型字段的输入值。
ReqDDL 获取DropDownListbox的选择值。
ReqCB 获取CheckBox的值。


### 如何在提交前做一个完整的表单输入验证?
 **关键字:**  ccform 字段验证工作流程引擎提交前输入完整性验证
 **设置步骤：** 
1. 建立一个自定义的js文件，放在D:\ccflow\trunk\DataUser\JSLibData\下面。
命名格式为表单ID+”_Self.js”。比如:ND1701_Self.js
2. 在自定义js文件(ND1701_Self.js)中创建一个一个校验函数。
![输入图片说明](https://images.gitee.com/uploads/images/2021/0424/170215_4609cacc_980781.png "屏幕截图.png")

3. 打开该节点属性=》找到功能按钮标签与状态=》发送按钮标签=》按钮js函数文本框中填写:   return IsSubmit();

![输入图片说明](https://images.gitee.com/uploads/images/2021/0424/170230_39ab5610_980781.png "屏幕截图.png")





