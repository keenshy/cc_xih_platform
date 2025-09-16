### 前言
 - 如果您是saas模式要与ccbpm集成，就需要考虑多一个字段 OrgNo 防止数据重复。
 - 集成与导入一样。
 - 如果您的系统中的部门编号，岗位编号是GUID，则不需要在编号前增加OrgNo。 如果是一个手工编号的比如001，002则需要增加一个OrgNo+"_001"。
 

### 导入内容
1. 部门，对应表：Port_Dept。 重要列: No,Name,ParentNo,OrgNo
2. 人员， 对应表：Port_Emp。 重要列: No,Name,FK_Dept,UserID,OrgNo
3. 岗位， 对应表：Port_Station。 重要列：No,Name,OrgNo
4. 部门与人员的对应关系：Port_DeptEmp。 重要列：MyPK,FK_Emp,FK_Dept,OrgNo
5. 部门人员岗位的对应关系：Port_DeptEmpStation。 重要列: MyPK,FK_Emp,FK_Dept,FK_Station,OrgNo

etc:
1. 如果对以上字段意思不明确，请参考组织结构字段说明。
2. 本文以OrgNo =abcd 为例来说明。

### 导入部门要注意事项

1. 该组织的根目录编号必须是组织编号，比如：abcd，他的ParentNo必须是0。
2. 导入需要多次执行的，要准备的导入数据必须有有自己的编码结构。

| 编号 | 名称 | 父节点编号 |
|-----|---------|--------|
| 001 | 驰骋公司 | 0      | 
| 002 | 财务部   | 001    |
| 003 | 市场部   | 001    |
| 004 | 大客户部 | 003    |
| 005 | 小客户部 | 003    |

3. 导入后的格式要求

| No | Name | ParentNo | OrgNo |
|-----|---------|--------|--------|
| abcd | 驰骋公司 | 0      | abcd |    
| abcd_002 | 财务部  | abcd     | abcd |  
| abcd_003 | 市场部  | abcd     | abcd |  
| abcd_004 | 大客户部 | abcd_003 | abcd |  
| abcd_005 | 小客户部 | abcd_003 | abcd |  

### 导入人员要注意事项
1. 人员表存储在 Port_Emp表里，FK_Dept的字段必须是 ccbpm的编码格式。
2. 您准备的人员数据大概如下。

| 工号 | 姓名 | 部门编号 |
|-------|-------|-------|
| HF01 | 张三    | 001  |
| HF02 | 李四    | 002  |
| HF03 | 王五    | 003  |

3. 导入后的格式要求

| No | Name | FK_Dept | UserID | OrgNo |
|------|-----|---|----|---|
| abcd_HF01 | 张三      | abcd  |HF01| abcd |  
| abcd_HF02 | 李四      | abcd_002  |HF02|abcd |  
| abcd_HF03 | 王五      | abcd_003  |HF03|abcd |  

注意: 
1. 张三是根目录下的人员节点，部门编号001是根目录节点，所以是组织编号。
2. UserID 就是您的工号，不要变化。
3. 要在工号前增加 OrgNo+"_" 前缀作为No，避免重复。

### 导入一人多部门注意事项
1. 数据表：Port_DeptEmp，字段: MyPK,FK_Dept,FK_Emp, OrgNo
2. 您的原始数据

| 工号 | 姓名 | 部门编号 |
|----|----|----|
| HF01 | 张三      | 001  |
| HF02 | 李四      | 002  |
| HF03 | 王五      | 003  |

3. 导入后的数据要求

|  MyPK  | FK_Emp | Dept | OrgNo | EmpNo |
|--------|----|-----|------|------|
| abcd_HF01_001 | HF01   | abcd |  abcd |  abcd_HF01|
| abcd_HF02_002 | HF02   | abcd_002| abcd |  abcd_HF02| 
| abcd_HF03_003 | HF03   | abcd_003| abcd |  abcd_HF03| 

4. 说明
- 这里仅仅要求MyPK不能重复，没有强制的限制。我们一般用 OrgNo+“_”+人员编号+“_”+部门编号，组合为MyPK。
- FK_Emp就是实际的短号，就是工号。EmpNo 就是 OrgNo+"_"+工号。

### 导入岗位要注意事项
1. 岗位表：Port_Station，字段:No,Name,OrgNo, FK_StationType (岗位类型字段，可以忽略)。
2. 您的原始数据大概如下。

| 编号 | 名称 |
|-----|---------| 
| 01 | 总经理     | 
| 02 | 财务经理    | 
| 03 | 人力资源经理  | 

3. 导入后的格式要求 Port_Station

|   No    |   Name     | OrgNo|  
|---------|------------|------|
| abcd_01 | 总经理      | abcd  | 
| abcd_02 | 财务经理    | abcd  |
| abcd_03 | 人力资源经理      | abcd  | 


### 导入一人多部门多岗位注意事项
1. 数据表：Port_DeptEmpStation，字段: MyPK,FK_Dept,FK_Emp,FK_Station,OrgNo
2. 您的原始数据大概如下。

| 工号 | 姓名 | 部门编号 | 岗位编号 |
|-----|-----|------|-----|
| HF01 | 张三      | 001  |01 |
| HF02 | 李四      | 002  |02 |
| HF03 | 王五      | 003  |03 |

3. 导入后的数据要求

| MyP | FK_Emp | FK_Dept | FK_Station | OrgNo |
|-----|----|-----|-----|-----|
| abcd_HF01_001_01 | HF01 |     abcd    |abcd_01     | abcd  |  
| abcd_HF01_002_02 | HF02 | abcd_002  |abcd_02     | abcd  |
| abcd_HF01_003_03 | HF03 | abcd_003  |abcd_03     | abcd  |  

4. 说明
- 这里仅仅要求MyPK不能重复，没有强制的限制。 我们一般用  OrgNo+"_"+人员编号+“_”+部门编号+“_”+岗位编号，组合为MyPK。
- FK_Emp 是一个短号，就是工号。