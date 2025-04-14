# Lookingup data   
## The File link
https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/1%20-%20Excel%20Challenge%20-%20Looking%20Up%20Data.xlsx

Lookingup data task1:Use VLOOKUP() to populate the [City] column of the Static - Source Table
1.首先给要检索的地方进行命名 LookupData

![image](https://github.com/user-attachments/assets/1e16835b-7361-4a58-b7fb-9fa0f68ad60f)

2.用**vlookup**公式
### =VLOOKUP(category column，检索区域名称，检索列数字索引）

`=vlookup(C14,LookupData,2)`

![image](https://github.com/user-attachments/assets/19b1c564-0653-4153-af4a-027fd00ef7ce)

**然后顺着drag down**

![image](https://github.com/user-attachments/assets/476ad014-5038-44ff-a1d6-531dc78ed64b)

Lookingup data task 2：'Use INDEX() with MATCH() to populate the [ShipmentType] column of the Static - Source Table
### =INDEX(要检索区域的名字，第几行，第几列）
`=INDEX(LookupData,1,3)`

![image](https://github.com/user-attachments/assets/f94ae717-acbb-4320-8588-c84220e34ad7)

但是有一个问题：那就是向下拉的时候发现并没有全部都match

![image](https://github.com/user-attachments/assets/dfec1f09-3080-4e7b-a78c-2978edb7673b)

**所以我们要将这个公式变成动态的：** 所以就要用MATCH公式
### =MATCH(要匹配的单元格，搜索列，匹配类型）   0代表完全匹配

![image](https://github.com/user-attachments/assets/0b9a6858-6ccc-424e-b17b-cb0925f9c07b)

但是你发现返回的值是1

![image](https://github.com/user-attachments/assets/139bcec9-8324-42e5-af94-a925b2e0480a)

所以并不是我们想要的Air

所以我们要把里面的1换成动态的

### INDEX和MATCH结合使用

`=INDEX(LookupData,MATCH(C16,LookupCategories,0),3)`

![image](https://github.com/user-attachments/assets/ec54cc7c-07a9-4ab5-bcb7-5def64395f7c)

## Lookup data task 3：'Use VLOOKUP() with HLOOKUP() to populate the third column of the Dynamic - Source Table

1.命名索引部分

`=LookupIndex`

![image](https://github.com/user-attachments/assets/c450833a-b473-441c-847a-6f882c81f0cb)

2.命名整个table
`=LookupTable`

![image](https://github.com/user-attachments/assets/7d739e0e-2f45-4595-96f0-11d120e1d947)

### =HLOOKUP（找寻的目标cell，找寻区域，回溯的行数字,FALSE）

做的是horizontal lookup

![image](https://github.com/user-attachments/assets/48f64c0f-ba75-42f2-96c1-6170b2e621f3)

`=HLOOKUP($N3,LookupIndex,2,FALSE)`

### `=VLOOKUP(M14,LookupTable,HLOOKUP($N3,LookupIndex,2,FALSE),FALSE)`

![image](https://github.com/user-attachments/assets/1a042b69-1c5a-4205-8cda-389b06c305b2)

可以看到，当我改变下拉列表的时候，能够看到表格内的数据也根据选择的内容进行更新。

![image](https://github.com/user-attachments/assets/89e1fd64-1845-4c3c-8347-fbd831128c12)

### 'Use INDEX() with MATCH() to populate the fourth column of the Dynamic - Source Table
### INDEX和MATCH共同结合使用

`=INDEX(LookupData,MATCH(C14,LookupCategories,0),MATCH($O3,LookupColumns,0))`

![image](https://github.com/user-attachments/assets/052e7a3f-1a7b-4cd4-be66-343e26182444)

用这个的优势在于：

we can just update our exist index and match formula this time to make sure both the rows and the columns are dynamic and can respond to different values in our column header.简单说就是表头改变的时候，底下的内容也随之改变。

# Conditional formulas
## The file link:
https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/2%20-%20Excel%20Challenge%20-%20Conditional%20Formulas.xlsx

Task 1:首先给出通过的成绩，根据实际成绩得出是否通过考试
### IF的实例用法
`=IF(I14>=PassingGrade,"Passed","Did Not Pass")`
![image](https://github.com/user-attachments/assets/dbf4aa57-9f6e-4e3f-b09b-671a67078bb6)

### IF(OR）的用法
只需要满足其中一个条件就可以
`=IF(OR(J14="Passed",H14="Yes"),"Accept","No")`

![image](https://github.com/user-attachments/assets/c0a56663-bb61-4a71-aaf7-b655f67a273b)

Task 3： 根据选项得出不一样的价格
### SWITCH的用法
`=SWITCH(E14,"Economics",4000,"Finance",3000,"Banking",2500)`

![image](https://github.com/user-attachments/assets/702fe40d-099c-4478-8c21-3df0634e16a5)

### 在IF函数中使用SWITCH

`=IF(K14="Accept",SWITCH(D14,"Regular",F14*G14,"Scholarship",0,"Semi Scholarship",F14*G14*0.5,"Finance Support",F14*G14*0.9),0)`

![image](https://github.com/user-attachments/assets/36603265-a6dd-44e0-94eb-8c2d770ab598)

## File link:
https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/2%20-%20Excel%20Challenge%20-%20Conditional%20Formulas.xlsx
### 对表格里的特殊text改变font改变格式


![image](https://github.com/user-attachments/assets/eabe8e75-7dba-4f43-bd30-5b41155b8174)

![image](https://github.com/user-attachments/assets/7bf4ebb5-3e68-42dc-87fb-5dd6b20173c1)

### 根据表格内的数字大小改变颜色

![image](https://github.com/user-attachments/assets/8c4e986a-7b43-49b6-b703-be6194e851b0)

![image](https://github.com/user-attachments/assets/c01fb19b-a338-40a5-a2f3-f62f2978c2e5)

### 将表格一整行都加灰色背景，如果某一列的字段包含某个特殊text
注意：需要选中整个区域，不包含表头

![image](https://github.com/user-attachments/assets/6438a979-7d9f-4cb3-84bd-d28086990fd6)

注意要从这里点进去，然后选中
![image](https://github.com/user-attachments/assets/162f6c21-efb5-4a41-aee9-4ea972aecd76)

![image](https://github.com/user-attachments/assets/234f70ae-cc45-4092-9790-8d5e3ea3dad4)

注意：$E13代表标注一整行

![image](https://github.com/user-attachments/assets/e88e9022-9efa-42a4-818a-9d7b97feef0e)

![image](https://github.com/user-attachments/assets/fa692306-fc41-4e96-b10c-17deae88b326)


## File link:

https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/4%20-%20Excel%20Challenge%20-%20SumProduct.xlsx

### single SUMPRODUCT公式
其实就是选中两个字段，然后自动相乘，但是课程中的亮点就是将一整列的数字命名，然后再用公式相乘
`=SUMPRODUCT(TotalSpend,CashBackPct)`

![image](https://github.com/user-attachments/assets/ea3d822a-9dde-41dc-beb6-a3913fb738cb)

![image](https://github.com/user-attachments/assets/a8b9016b-b14a-4ac5-a325-729cdc4e2e5b)

![image](https://github.com/user-attachments/assets/f47466ce-518f-4340-9061-62dbd43b3c21)

### a conditional SUMPRODUCT公式
只根据选择的类型在一整列中进行计算

首先还是需要命名

![image](https://github.com/user-attachments/assets/a4a9379e-86ac-4974-b201-0e66639228ad)

`=SUMPRODUCT(CashBackPct,TotalSpend,--(M16=CardTypes))`

![image](https://github.com/user-attachments/assets/fc6cf62e-ff82-4ff3-ad11-4b15a22cc041)

![image](https://github.com/user-attachments/assets/65450c20-51b0-41d1-a4db-d1e61402b388)

**注意：如果SUMPRODUCT里面用了*乘法，相当于这一列里每个都要乘该数字，--在SUMPRODUCT中代表test判断。**

但是还是要对对应的cell进行命名

![image](https://github.com/user-attachments/assets/ce32f417-3df1-4a25-b32f-fec4ffccc0e1)

![image](https://github.com/user-attachments/assets/7420df75-7e93-4324-a5a0-4ed7d553e5cb)

### 判断不是空白的 --NOT(ISBLANK())

`=SUMPRODUCT(TotalSpend*SignUpBonus,--(SignUpDate<=CutOffDate),--NOT(ISBLANK(SignUpDate)))`

![image](https://github.com/user-attachments/assets/f8e0c496-a6e5-452a-a47d-fce424e97f57)

![image](https://github.com/user-attachments/assets/d92c453b-fbea-49e5-aa4c-9ce8aeb77aa7)

## File Link

https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/5%20-%20Excel%20Challenge%20-%20Excel%20Table.xlsx
### @作为引用


注意：我前面加了@和不加@的区别

![image](https://github.com/user-attachments/assets/77ac1f8e-3264-4700-84dd-a9cd897ff027)

`=[@DaysMissed]+[@DaysVacation]`

后面是计算假期pay

`=[@DaysVacation]*([@Salary]*0.05)`

### 在表格最下方增加total roll

![image](https://github.com/user-attachments/assets/1b2119eb-b1ef-4405-82e1-1befccd580d5)

### ROWS 公式 计算有多少行公式

`=ROWS(SourceTable[#Data])`
这个#号代表special identifier

![image](https://github.com/user-attachments/assets/f6869b2c-d2ec-4bfc-bba0-7a5cbde74e85)

### COLUMNS公式 计算带表头的列有多少

### =COLUMNS(SourceTable[#Headers])

![image](https://github.com/user-attachments/assets/6d3ab975-8f4b-413e-a811-f972febf4790)

### COUNTIF公式来计算高于某个条件，返回个数

`=COUNTIF(SourceTable[Non Work Days],">10")`

![image](https://github.com/user-attachments/assets/737d00c9-9555-42c6-a9fa-101bba68678d)

![image](https://github.com/user-attachments/assets/794f2e76-55a4-4632-b23b-e5d85e027da2)

## File link

https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/6%20-%20Excel%20Challenge%20-%20Dynamic%20Arrays.xlsx

自动填充 ### 动态列*某个具体的数

首先，可以发现让填的地方是这样标记出来的，其他的是自动填充（但是因为不知什么原因我的不能自动填充，所以只能在列上增加锚）

![image](https://github.com/user-attachments/assets/d80965ee-424e-44ae-beae-241b6c40f5ce)

`=$D5:$D4*Growth_Rate`

![image](https://github.com/user-attachments/assets/fd2577bc-f0ca-4ff9-a703-d99a25a2c910)

### Filter 公式来筛选满足条件然后返回对应的值

正常来说，根据这个公式可以自己pop up相应的满足条件的数列

![image](https://github.com/user-attachments/assets/475fec74-c4d6-4855-a0c4-20204b32f7f1)

`=FILTER(B15:D24,D15:D24<4000)`

![image](https://github.com/user-attachments/assets/b96a0b65-a2d6-4170-a7a4-a68680cff171)

### SEQUENCE公式
=SEQUENCE(想要定义的行数，想要多少列，起始值，增加值）

增加值指的是在前一个值的基础上。

`=SEQUENCE(1,4,Growth_Rate,Growth_Rate)`

![image](https://github.com/user-attachments/assets/ed357bdb-885d-474d-839c-5a983c9fe081)

可以看到自动填充

![image](https://github.com/user-attachments/assets/5f6ab0f4-c48e-4c17-88e9-6df55697cf54)

接下来公式：一列数字分别同另一行的数字相乘，有几列就乘几行

`=L16:L25*M15#`

![image](https://github.com/user-attachments/assets/b189a31c-d125-4e64-8408-86908d5becd7)

可以看到只用填1和2两个空格，就可以自动填充相应的数字

![image](https://github.com/user-attachments/assets/aa2cbc3e-2a3b-44fa-8faf-d84ccd847667)

## File Link
https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/7%20-%20Excel%20Challenge%20-%20Visualizing%20Data.xlsx

### 实线和虚线在同一个图

分别选中数据后再insert

![image](https://github.com/user-attachments/assets/f7af340f-4d25-42ad-96ec-09c5849758f6)

增加另外一条线

![image](https://github.com/user-attachments/assets/65bfa3ef-a137-4fe0-8928-e4787f350e5e)

增加移动平均线

![image](https://github.com/user-attachments/assets/27573437-85e1-468f-aef0-5beac585aff8)

下一步进行formating the chart
（1）标题
（2）legend

![image](https://github.com/user-attachments/assets/5390fb03-abde-45d4-8441-c59cee2470a9)

（3）将legend的名字更改一下

![image](https://github.com/user-attachments/assets/2bc4c5bd-fdb8-4423-a7d2-6600de93f14b)

（4）把线变成浅灰色

![image](https://github.com/user-attachments/assets/7b6bdab7-bc7e-461d-9def-e83f5b07a039)

![image](https://github.com/user-attachments/assets/1e98f1bb-2b8c-4193-b000-6bb73877eaf7)

### 散点图

注意：这里把表头也包含进去了

![image](https://github.com/user-attachments/assets/7fde763b-6b45-49d1-9cd8-b377bf72746a)

增加trend line

![image](https://github.com/user-attachments/assets/2f6a5b59-9ff6-4a37-aba0-0daf1f25b706)

增加纵坐标表头和改变标题

![image](https://github.com/user-attachments/assets/785d6eb8-e1df-4fb1-9079-d9c807930582)

### 用IF（LEFT）公式来判断并返回值

(1)判断是周末还是工作日
`=IF(LEFT(C17,1)="S","WEEKEND","WEEK")`

![image](https://github.com/user-attachments/assets/7e025c66-da77-4bd5-ac88-a791859e5ab0)

### NA 公式

（2）根据上一步的判断进行下一步，并且注意**锁定第17行**以及如果遇到不满足条件的值，需要**返回为N/A**

`=IF($P17="WEEK",D17,NA())`

横向锁定就在字母前anchor

![image](https://github.com/user-attachments/assets/a2ff2469-ef29-4b5d-b59f-7ffa9bc8eb2e)

![image](https://github.com/user-attachments/assets/2846e9f8-5fe8-4ad6-97fc-adc21a07dfd1)

后面的也同样：

`=IF($P17="WEEKEND",D17,NA())`

![image](https://github.com/user-attachments/assets/d8a41896-4dc8-4c5d-8408-be8841aef075)

### 2组数据散点图

（1）新建空白散点图并删除默认的series-选择数据

![image](https://github.com/user-attachments/assets/250e343b-1b1d-4479-8d19-c88ffb3665be)

（2）分别选择数据

![image](https://github.com/user-attachments/assets/742d56fd-d2d3-4195-a58b-d8419e12d247)

![image](https://github.com/user-attachments/assets/6c0568b7-efb8-4f22-80f3-c2821ddec56f)

（3）增加图表元素

![image](https://github.com/user-attachments/assets/5c26c361-50d3-44c0-94fc-b4c868f5a9d3)

（4）改变点的颜色

![image](https://github.com/user-attachments/assets/7a4d57ea-b50c-4197-b364-5fa3e2d39e91)

![image](https://github.com/user-attachments/assets/76a144ef-0fe0-4f18-916d-f6b2925190d5)



