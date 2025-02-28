### Learning objectives
* Apply Excel tools and formulas to transform and structure your data |  
* Create pivot tables to slice and dice your data |  
* Visualize data with pivot charts and Excel Charts |  
* Explore the landscape of data analysis and visualization
## Analyze Data
### Chapter Introduction - Analyze Data in Excel
![image](https://github.com/user-attachments/assets/a9bfec7e-e53b-4a91-8fa1-09e7849fc6bf)

sorting and filtering
if we want to maintain the sort order or have multiple levels of sorting, we can use a **custom sort.**

![image](https://github.com/user-attachments/assets/86873091-0028-4b96-a1f9-2abe10b0facb)

This is about manage rules:
![image](https://github.com/user-attachments/assets/71d3e37f-28c0-46f5-8738-8a563b2ef386)
 from here, we can see the all rules we have in the worksheet, so we can edit or delete conditional formatting rules. We have great flexibility to cntrol and determine exactly what we want our conditional logic to be and how the formatting of this logic should appear.
![image](https://github.com/user-attachments/assets/b739a35f-9fe0-41c7-b84b-997ef51474af)

### conditional logic- if()&switch()
![image](https://github.com/user-attachments/assets/d899eaa8-fbc7-4a18-92ba-73706d60db53)

![image](https://github.com/user-attachments/assets/b9b92df7-352a-4f9b-8e53-3bdff9a933b5)

### Conditional Logic - IF() & IFS()
![image](https://github.com/user-attachments/assets/a8b84921-d97f-4492-a5b4-5dcb67de37e4)

![image](https://github.com/user-attachments/assets/4e409577-2b4e-4c51-a6cb-cb3165249843)

but, the above is messy, difficult to read and maintain. So another function we can use to replace a nested if statement like this:
the ifs function allows us to define multiple criteria and results.
=IFS(F2>20,"Large",F2>5,"Medium",F2>0,"Small",F2<=0,:Error")
![image](https://github.com/user-attachments/assets/eacf9770-fcd8-4252-9820-0ffc5ae97169)

### SUMPRODUCT() Function
=SUMPRODUCT(D2:D11,E2:E11)
![image](https://github.com/user-attachments/assets/6f117783-6ce8-469f-aa1f-9c041c0fb933)
NOTE:we need to ensure that our input ranges have the same number of calues, so that volume and our price column have

The 2 way:
![image](https://github.com/user-attachments/assets/2d7b68cf-8619-491c-8a36-88f2f527ee5d)

Then we can get another sum:
![image](https://github.com/user-attachments/assets/545d6cd1-ce59-4271-bae1-b6422e2e4193)

If we change it into B, then we can see it also updates too:
![image](https://github.com/user-attachments/assets/1f8048a4-2e66-41d1-84ad-07e2ded6ccc9)

3. =SUMPRODUCT((C2:C11=J14),D2:D11,E2:E11) ----> =SUMPRODUCT(--(C2:C11=J14),D2:D11,E2:E11)
![image](https://github.com/user-attachments/assets/f458d79b-b538-49bc-912c-d2b6679df3ea)
![image](https://github.com/user-attachments/assets/31583f38-401c-4e15-b566-44b9d2811a14)
![image](https://github.com/user-attachments/assets/7b7625d9-d0fc-4cfe-b654-cd3981cf67a8)
![image](https://github.com/user-attachments/assets/067c0d8f-8cba-4cde-bb49-ca095adf5a61)

Explation: why we need to put "--"
(1)first, we test to see if a store is equal to the input store. 
=C2=$J$14
![image](https://github.com/user-attachments/assets/6c05a6b5-613e-4f93-b4aa-fe9d12fbdba9)

(2)then we add one minus sign in front of the value,
=C2=-M2
![image](https://github.com/user-attachments/assets/f8500fcb-b3cd-4cfd-8d53-3184b26b67e2)

(3)when we add the second minus sign, we are flipping the sign again, SO THE NEGATIVE ONES BECOME ONE AND ZEROS REMAIN A ZERO.
=-N2
![image](https://github.com/user-attachments/assets/c5a48960-7e1f-454e-ad21-828231747b85)

The double negative effectively converts the Boolean values of true and faluse into binary values of one and zero.
The SUMPRODUCT function will then multiply these ones and zeros.
=O2*E2*D2
![image](https://github.com/user-attachments/assets/63a0edf3-1f99-4bdd-9c8d-e96dfa1d8615)

(4) Then we sum the values
=SUM(P2:P11)
![image](https://github.com/user-attachments/assets/c875f000-64cd-46b7-8772-8f305de452d1)
So the gross profit for rows where the condition did not match will essentially be multiplied by 0. So we only return values where the condition is true, as it is multiplied by one and therefore not impacted.

So if we change the store to B.C or D, we can see this logic is relfected in our reculation.  This is a great to analyze our data. They allow us to take ranges of data as input to quickly and effectly analyze our data.
![image](https://github.com/user-attachments/assets/273f95f0-3a46-4694-a723-6d10f6d0c38c)

### Defining Variables- LET()
=if(D2*E2-D2*F2>0,D2*E2-D2*F2,"nOT Profitable")
但是缺点在于：如果想更改某一个税率，就不得不得记得更新这两个地方。最好的办法就是： only update it once
![image](https://github.com/user-attachments/assets/6b18a681-f34c-4e1f-ae47-56c2c9b5f11d)

Let公式的好处就是，可以define a 变量 叫called profit，然后refer to到这个变量twice
=LET(Profit,D2*E2-D2*F2, IF(Profit>0,Profit,"Not profitable"))
![image](https://github.com/user-attachments/assets/9b7277a1-2daa-44f5-a695-a549bc95461b)

### Defining Names -Name Manager
we can use names for things like a constant in a cell, a range of cells, or even a function and a table
![image](https://github.com/user-attachments/assets/6522993f-e15b-48c3-830e-29c072ca8780)

用一种更简单的方法就是：直接命名这个单元格
![image](https://github.com/user-attachments/assets/2f3bc231-0112-4e09-8ead-3a10b55348b0)
然后退回到公式，直接输入进去 =E2*(1+Frowth_Rate)
![image](https://github.com/user-attachments/assets/976de4e5-7357-434b-ba29-7155a2dcbb4c)

第二种是直接将这一列进行命名
![image](https://github.com/user-attachments/assets/0b633983-869c-4ea1-a980-857d9681729f)
举个例子：=SUM(Profitability)
![image](https://github.com/user-attachments/assets/0aec948f-ae57-4b9b-b321-b968429f2a69)

不管是点哪里，只要在name box那里点击，都能导航到对应的单元格
![image](https://github.com/user-attachments/assets/946d4acf-a56f-4eef-89e6-5f2df8744f3b)

在这里可以看到所有的name：
![image](https://github.com/user-attachments/assets/1f00cd06-87bb-46c0-a024-199d7119268f)


### Defining Functions - LAMBDA()
=S2*E2-D2*F2
![image](https://github.com/user-attachments/assets/08eb91f3-a0e2-48ab-9479-a5187eef0ef3)

关于这个function的用法路逻辑：
=LAMBDA(Volume,Price,Cost,Volume*Price-Volume*Cost)(D3,E3,F3)
![image](https://github.com/user-attachments/assets/43ac0d3e-6495-4c2d-b357-ba1ed1074c23)

改进：
1.复制这部分：
![image](https://github.com/user-attachments/assets/adf6d07f-f3fa-40b6-9f28-d19e2a2e15ab)
2.打开ribbon
![image](https://github.com/user-attachments/assets/d5f4a4b2-56c7-41d6-a7fd-d8b82e5be37f)
3.命名-粘贴之前的公式
![image](https://github.com/user-attachments/assets/4268b865-9c38-49bd-9789-355d2b7610c8)
4. =CalcProfit(D4,E4,F4)
![image](https://github.com/user-attachments/assets/5d123646-d495-485c-bd28-25c0cf004e18)

## Transform Data
### Text to Columns
1.选中
![image](https://github.com/user-attachments/assets/2819c3c6-806a-4cc7-87bd-ffd5bbe6b0f3)

2.选delimited
![image](https://github.com/user-attachments/assets/1aaee9a9-fc01-42b5-bc4f-9f7f56b1437e)

3.进行切割预览
![image](https://github.com/user-attachments/assets/01903c7a-5d5f-4474-a0c2-3a348e012b5c)

4.这里可以对切割后的内容进行format的改变
![image](https://github.com/user-attachments/assets/3ccba90b-de15-4714-bc9f-d288907d52be)

5.这是切割后的：
![image](https://github.com/user-attachments/assets/d6d6edd0-1a68-4c46-aafd-5271bb012132)

### Removing Duplicate Values
将重复的去除，有两种选项，第一种：
![image](https://github.com/user-attachments/assets/06181f5c-648b-48d7-9395-74b621b05f23)
步骤：
![image](https://github.com/user-attachments/assets/5798a720-4f0d-43f4-bc90-bc5a0d0b0d32)
![image](https://github.com/user-attachments/assets/d20ebcff-2b94-4147-ac15-713f04981930)

第二种：选中全部
![image](https://github.com/user-attachments/assets/a0b9e97d-95dc-46f1-bb7c-652ae73d195b)

### String Functions for Text Values
（1）在单元格中加元素
![image](https://github.com/user-attachments/assets/85916e8e-9fce-448d-96e0-9045955fd42b)
=CONCAT(F2,"-",G2)
![image](https://github.com/user-attachments/assets/11e56ed1-6c89-49f2-9f4a-3e24dacfd3e7)
![image](https://github.com/user-attachments/assets/2758873a-2ace-468f-b4e4-ca2194d89718)
同样也可以自己选：
![image](https://github.com/user-attachments/assets/6202474a-74e2-4415-8785-beece2214e41)

（2）去除white space用Trim function
=TRIM(E2)
![image](https://github.com/user-attachments/assets/7cf89e90-8f36-4d24-829d-d5b3b83d9547)

(3)替换公式 SUBSTITUTE
=SUBSTITUTE(K2,"-",":")
![image](https://github.com/user-attachments/assets/0ffb91c8-f410-46dd-bd36-9c5165d336aa)
![image](https://github.com/user-attachments/assets/c97f0168-aa26-41e2-b5c8-23074c8e1d75)

也可以直接替换里面的文字：
=SUBSTITUTE(B2,"Nail","Box of Nails")
![image](https://github.com/user-attachments/assets/bf33afbf-12e9-4926-bf62-afae50fed259)

(4)Len function主要用于看有多少个字符
=LEN(B2)
![Uploading image.png…](）
另外就是看left，然后返回值
![image](https://github.com/user-attachments/assets/1e467127-fef7-48bc-8e03-5781934e995e)

（5）如果只需要取中间的部分，就用Mid function
=Mid(K2,3,2)
![image](https://github.com/user-attachments/assets/230cb841-f56c-435a-a347-4f74c9d5f174)

### Working with Date Values
代表2个日期之间相隔多少天“d“，如果改成m就是月
=DATEIF(D2,D3,"d")
![image](https://github.com/user-attachments/assets/7088599e-c808-43da-8d44-8a8710dec452)
””
另一个相同功能的是YEARFRAC function，这个可以看中间的天数的比例
=YEARFRAC(D2,D3)
![image](https://github.com/user-attachments/assets/7575a3ba-43b6-4b9f-89c9-5d67208f617e)

从日期中单纯选取年份,也可以换成=Month（D3）
=year（D3）
![image](https://github.com/user-attachments/assets/89b8aac6-4508-4976-a1be-ab66a0335c77)

从日期中选取某个月里的最后一天
=EOMONTH(D2,0）
![image](https://github.com/user-attachments/assets/447c3cce-9caa-44c4-8aeb-d597ba7f02d8)

换成-1后，代表前一个月
=EOMONTH(D2,-1）
![image](https://github.com/user-attachments/assets/d1db0988-c6d6-43d3-9bb8-949d2b0e6e94)

这个表示the day of the week that this date is
![image](https://github.com/user-attachments/assets/10603c8e-fb59-416d-bb7a-7380fe06efd9)

### Looking Up Data - VLOOKUP()
=VLOOKUP(C2,$I$3:$K$7,2,False)
* $I:$K:这里指的是范围，而且被锁定
* 2：代表范围内的第2列（注意是列）
![image](https://github.com/user-attachments/assets/abcdcede-653b-4780-83b3-7e62c218588e)

关于处理NA：
![image](https://github.com/user-attachments/assets/8267d873-54b8-404c-90ec-45d504c7916d)

继续锁定region，但是当拖动公式是，需要注意的是需要将引用锁定在这一列上，所以需要将前面的C列固定住：
=VLOOKUP($C2,$I$3:$K$7,2,False)
![image](https://github.com/user-attachments/assets/570db253-8116-4d75-af7d-d7e5f9ba6d0b)

然后向右边拖动公式：
=VLOOKUP($C2,$I$3:$K$7,3,False)
![image](https://github.com/user-attachments/assets/5aeeccf3-d0b6-41a2-acab-d6109d640370)

### Using HLOOKUP() with VLOOKUP()
注意要把寻找的区域的表头也包含进去
**=HLOOKUP(F15,$J:$L,2,FALSE)**
* $J:$L 要注意把区域anchor住
* 2代表第2行
![image](https://github.com/user-attachments/assets/2f2d1c70-46a8-4b0c-9e5a-935a23380602)

做完后也可以drag the value down
![image](https://github.com/user-attachments/assets/e87c1eee-680e-421d-bcfd-9514f64d1a21)

但如果放其他的value，然后drag就会发现不起作用
![image](https://github.com/user-attachments/assets/c5407b21-0d83-40a0-874d-20b0fe4462fe)

所以为了让这个表格更为danamic：
（1）增加一个input cell在表格中 Row 2
![image](https://github.com/user-attachments/assets/c3c8a1c1-9dc6-48f5-bbfc-8acff878ee7e)
（2）将公式里的hard code对应的，并anchor住
=HLOOKUP(F15,$J$2:$L$8,2,FALSE)换成=HLOOKUP(F15,$J$2:$L$8,$H$13,FALSE)
![image](https://github.com/user-attachments/assets/6aaf2e1e-4eb5-4c15-82e4-0bfb8b048130)
这样在变动任何一个数字的时候，就都能自动更新了
![image](https://github.com/user-attachments/assets/a4332754-748c-496f-8694-83da19363a16)

但是如果只用变动Row 2或者Row 3，依然还是不够变动得更动态，所以继续：
（1）新建一个region，并且copy左边的一列：
![image](https://github.com/user-attachments/assets/1917d8aa-b4f6-450c-863d-50888b6e664d)

（2）单元格H2里，第3列=VLOOKUP($C2,$J$3:$L$7,3,False)的3换成HLOOKUP(H1,$J$2:$L$8,7,FALSE)
H1代表搜索表头H1 Region
$J$2:$L$8代表想在整个Lookup Table里搜寻
7代表the row that we want to retrieve is row 7我们要检索的行是第 7 行,到目前为止，我们一直忽略了这一底层数据
False代表我们想要其match
就变成=VLOOKUP($C2,$J$3:$L$7,HLOOKUP(H1, $J$2:$L$8,7,FALSE),False)
但是要注意的是记得把表头也anchor住：
就变成**=VLOOKUP($C2,$J:$L,HLOOKUP($H, $J:$L,7,FALSE),False)**

![image](https://github.com/user-attachments/assets/3f3ecff5-d9e4-45d2-9b21-191289d45ddb)

最后一步就是也往下drag

![image](https://github.com/user-attachments/assets/fce6ec02-52f2-4f49-9f89-602e56434b80)

这样做的好处是：
（1）即使现在变动表头，依然还是能动态变化：

![image](https://github.com/user-attachments/assets/70512f05-8072-4046-9dc6-010e3ee7b935)

（2）在搜索表里增加1列，依然还是不影响数据的变动，这是因为一起使用VLOOKUP和Hlookup公式可以帮助搭建一个强大的动态方案（在rource table增加额外的信息）

注意：在搜索表里增加列之后，要注意更新最下面一行的数据

![image](https://github.com/user-attachments/assets/0952cade-ea8a-46f3-ab62-7dde44b8dada)

### Looking Up Data - INDEX() & MATCH()

**=INDEX(数据范围，row index,column index)**

=INDEX(L3:N8,1,1)

![image](https://github.com/user-attachments/assets/e91a0c5c-2187-4cfa-be9a-bfe7c4437310)

然后分别建立索引：因此通过搜寻lookup 表，with a row and a column index,  we can retrieve all of the different values of our lookup table.

=INDEX($L$3:$N$8,$K13,L$12)

注意：

* 固定住范围
* 列固定，航固定

![image](https://github.com/user-attachments/assets/6883d6d8-0d58-449b-9112-71df4ec5b7e6)

**Match function的用法**

The MATCH function returns the relative position of a value in a range of data MATCH 函数返回一个值在数据范围中的相对位置

这里return 的结果是目标cell 在lookup table当中的相对位置。

**=MATCH(C2,$L:$L,0)**

注意：

* 这里只固定住了1列
* 0代表准确对应

![image](https://github.com/user-attachments/assets/5e0b4586-a859-4479-bf12-b19519d7d97d)

最后的输出结果：

![image](https://github.com/user-attachments/assets/d6063309-d7e4-43f6-9479-f0c684b31f37)

现在讲index和MATCH 两个结合在一起用：

=INDEX($L$3:$N$7,MATCH(C2,$L$3:$L$7,0),MATCH($J$1,$L$2:$N$2,0))

解释：

* $L:$N 代表查询队列，lookup array
* 第二个变量是行索引，用MATCH，而我们想
* > match的value是store，也就是单元格C2作为第一个变量，而第二个变量where we want to look for the store is the first column of our lookup table L3:L7.，第3个变量是0代表return an exact match
* 而第三个变量，我们用column index，也是用MATCH
> MATCH(锁定$J$1是表头,寻找的锁定范围是$L$2:$N$2,0)

![image](https://github.com/user-attachments/assets/b6db01a3-16c8-46f3-9fa3-cd3e7e4b7214)

这是最后的输出结果：

![image](https://github.com/user-attachments/assets/786f1ea6-a3b7-4ce3-b2e7-10a3f2b5eeb0)

运用这个方法，我们也可以变动表头，比如变为District，所有的value都会改变

![image](https://github.com/user-attachments/assets/994d8cbb-a867-4367-944e-a7524c4df02a)

### Dealing with Errors - IFNA() & IFERROR()

we can wrap the Vlookup function with IFNA.

=IFNA(VLOOKUP($C10,$L$3:$N$7,2,FALSE),"UNKNOWN DISTRICT")

![image](https://github.com/user-attachments/assets/6a53b377-5a8f-47ea-9cd8-44c841e0a4ba)

新建一列，然后使用iferror

如果不是NA，可以用IFERROR

=IFERROR(E5/D5,"Incorrect Volume")

![image](https://github.com/user-attachments/assets/3993014e-6721-45e7-914d-437a18adb183)

### Chapter Review

![image](https://github.com/user-attachments/assets/d05ffa51-72ba-447d-8878-2be8e127175c)

## Excel Tables

### Excel Tables

(1) use contrl+T 来建一个表
![image](https://github.com/user-attachments/assets/6afc836e-fca3-4386-bfd9-2f9e231208a6)

通过建这个表，新增加的行和列都可以自动format

### Calculated Columns in Excel Tables

![image](https://github.com/user-attachments/assets/cd3638b0-8406-4028-af7f-f2e192b9c0ac)

这节lesson主要讲的都是基础的东西

通过用图表进行自动填充格式后，这里的@ 代表 only referrencing this single line

![image](https://github.com/user-attachments/assets/d639fb87-2ce9-45a0-8713-202b718e000b)

这里要学的主要是将右边的表格内容匹配自动填进去

![image](https://github.com/user-attachments/assets/90b965a4-999a-41b2-96a8-ec1d1bbe2271)

所以这里用的是VLOOKUP

=VLOOKUP(找到要匹配的值，检索范围，检索范围中第几列，要exact匹配FALSE)


![image](https://github.com/user-attachments/assets/f84528b4-55c1-4c14-bc9e-e86468f0c183)

但是出现问题，会有一些NA，如何解决呢？因为没有固定区域，所以导致范围区间按顺序在变动中：

![image](https://github.com/user-attachments/assets/9398263f-a95a-4243-a6cc-4890fa50efb8)

像这样，区域就固定了

> =VLOOKUP([@Faculty],$P:$Q,2,FALSE)

![image](https://github.com/user-attachments/assets/56cc9e01-49e3-481a-8f46-7a1f47a7963f)

给右边的小表格命名

![image](https://github.com/user-attachments/assets/31acbe92-288f-414c-97ce-cf5786df0275)

这样就可以给自己的公式直接换成表格的名字了，会发现换掉的时候，自动就框选了范围

> =VLOOKUP([@Faculty],Department_lookup,2,FALSE)

![image](https://github.com/user-attachments/assets/d5a1c8a5-585a-4d94-8cac-c6b85551bb25)

### Special Item Specifiers in Excel Tables

在表格里直接算：

> =ROWS(Student_Grades[#Data])

> =COLUMNS(Student_Grades[#Headers])

如果像将某一列的所有array放下来，就用（但是我的并没有所有都列出来）：
> =Student_Grades[StudentID]

如果只针对该cell对应的studentID
> =Student_Grades[@StudentID]

![image](https://github.com/user-attachments/assets/d6ddea02-4844-4e3b-85e9-c281afae608b)

### Power Query - Introduction

选中表格中的任意一处，然后打开power query

![image](https://github.com/user-attachments/assets/e9135feb-5080-4789-90ae-46939f9841d1)

这个界面是打开setting的

![image](https://github.com/user-attachments/assets/3c2f9493-d0b5-475a-9e3e-5c2820ca5430)


这里可以对table进行命名

![image](https://github.com/user-attachments/assets/0b5abf30-8712-440d-bd0a-5fa80d79a43c)

完成这一步，需要将其load back 回去

![image](https://github.com/user-attachments/assets/12001b62-cc41-4a35-9eaa-35a15fcdec2f)

![image](https://github.com/user-attachments/assets/ea8a5b0b-4dfa-4033-b1e5-02b3cc6a024b)

![image](https://github.com/user-attachments/assets/7ef005fa-aa08-43d6-9dd3-bec1c7222daf)

### Power Query - Group & Aggregate Data

1.新的导入来源

![image](https://github.com/user-attachments/assets/0ed9debb-cc73-4cb2-ae04-6df9452a70ad)

2.重新命名

![image](https://github.com/user-attachments/assets/def391f5-df01-4d29-b337-e2c04d6b06e4)

3.移除第二列（右键点选删除后，可以在右边的bar看到操作过的步骤）

![image](https://github.com/user-attachments/assets/1d48a37b-764b-4086-b78e-f53cbbf199e9)

4.选中后开始分组

![image](https://github.com/user-attachments/assets/ea8c6e18-ee95-412f-8be6-08d9e37162ce)

![image](https://github.com/user-attachments/assets/bb8c646e-6e98-40df-90f3-d89694543c1b)

![image](https://github.com/user-attachments/assets/071ed123-17b2-4891-8612-742205b55edb)

5.排个序后导出到table中

![image](https://github.com/user-attachments/assets/27cb0098-5556-4304-9b83-c08394457e5c)

![image](https://github.com/user-attachments/assets/e10e3392-ba44-45b0-b0c6-206d851e8273)

从这里可以看到过程：

![image](https://github.com/user-attachments/assets/04c483f1-5bdb-48c6-96ce-4e0adc4fe442)

从这里可以直接打开：

![image](https://github.com/user-attachments/assets/1639b8b7-8af4-4262-b4bf-fddf489158e8)

### Linked Data Types

You can dynamically create information that is related to these data types and is refreshable as this information changes and updates. 

Two ex of linked data types in excel are stocks and geography.

1.将地名链接到地图（我自己的excel不起作用）

（1）首先将这部分高亮，然后data-地理
![image](https://github.com/user-attachments/assets/4de31dcf-5279-4de4-931b-892e2becebc8)

（2）在右边新增加一列population

![image](https://github.com/user-attachments/assets/5dd0b101-c1d7-44ec-a741-94584d22f0fc)

![image](https://github.com/user-attachments/assets/e93effe8-9f5d-471d-be2e-daa9be56e004)

第二种方式是直接就能直接插入：

![image](https://github.com/user-attachments/assets/66072935-e74b-4cdf-afbb-a3c05898411b)

### Expand Power Query Data with Linked Data Types

1.先链接上外部股票市场的数据

![image](https://github.com/user-attachments/assets/0860faa9-33dc-4ac8-950b-28cc01b5616b)

2.输入网址 https://ca.finance.yahoo.com/world-indices

![image](https://github.com/user-attachments/assets/2c8d9a9d-7a0a-41df-870b-ead4e6411662)

3.选择transform data 并rename our query to stocks

![image](https://github.com/user-attachments/assets/01ba3259-3200-4a72-9681-8e3e4b76bd8c)

![image](https://github.com/user-attachments/assets/5456b393-dc75-4f07-b29e-73deed158350)

4.rename

![image](https://github.com/user-attachments/assets/8382c25f-e218-4a77-a6b3-26a4b3ba1e88)

5.移除多于的

6.text after delimiter

![image](https://github.com/user-attachments/assets/365d8ce5-fda6-41df-bcc1-cf36b243bebe)

![image](https://github.com/user-attachments/assets/a70e7f22-51f6-4c9d-b358-16eff4586fbf)

7.进行fliter，移除blank及增加筛选条件

![image](https://github.com/user-attachments/assets/f0515132-60b0-4807-a1fa-727eef0e301b)

![image](https://github.com/user-attachments/assets/bea75b53-5d90-4630-ab13-d02c1e6fed9c)

![image](https://github.com/user-attachments/assets/46a97d0f-98ea-4e0d-ae02-8dc97f526c0e)

8.开始filter第2列的条件

选中

![image](https://github.com/user-attachments/assets/1d99e271-cb18-431c-a4cd-e04dec3f25b8)

打开条件：

![image](https://github.com/user-attachments/assets/4949b972-0b53-4f41-8b4e-7ea61b1bc34e)

keep top 5 rows：

选中后：

![image](https://github.com/user-attachments/assets/eea57976-0051-4676-af3f-f60f1985c9c5)

![image](https://github.com/user-attachments/assets/6236341b-69d3-4286-aa7b-f3feacb24f1c)

reorder：

![image](https://github.com/user-attachments/assets/c81e8f89-47f3-4ad7-b173-6b5ab10f519c)

导出

![image](https://github.com/user-attachments/assets/735c40e4-499b-41bf-aa00-f08e33221c82)

![image](https://github.com/user-attachments/assets/97357dd4-0664-4c2d-a4bc-cde3720d89b2)

9.选中后选择stock的类型

![image](https://github.com/user-attachments/assets/cc59f015-2659-4e24-8146-5accb879d406)

但是发现里面有一个并没有被识别出来的，因此需要采取以下步骤:

![image](https://github.com/user-attachments/assets/68aa6b3c-ac67-4cf8-ac47-fc10a4ad1858)

link上之后可以增加相应的想加的东西：

![image](https://github.com/user-attachments/assets/0cd13b8a-9b6a-42cc-8376-80ed3c21cb7f)

### Linked Data Types as a Power Query Source

This is a great option if we want to quickly generate some additional information for a dimension table in our workbook data model. Instead of sourcing this information from somewhere else, we can quickly generate this information from inside of excel. so we will use this data table as a data source for a new query.

![image](https://github.com/user-attachments/assets/2507ad9f-6933-4e7b-a4e2-dabbc04086b9)

但是当选完之后发现是error

![image](https://github.com/user-attachments/assets/1829257a-3402-43aa-9f88-d7f37a0654ea)

出现这样的原因是： we can see the first column is what contains the linked data type of geography. One drawback of pairing power query with linked data types is that power query cannot interpret columns that have  been set as linked data types. 

所以我们可以新建一个与第一列相同的列

![image](https://github.com/user-attachments/assets/a192212f-c733-4f08-a617-89ad7aa8b2e5)

然后再进行链接：移除第一列，并将name那一列移到前面

![image](https://github.com/user-attachments/assets/aab0ccea-10a3-4ccc-92ae-d33b4a997421)

并重新rname

![image](https://github.com/user-attachments/assets/d3556512-32ad-44bd-ba77-d36b6358b4be)

By this way, we are able to load this query to a table, to the workbook data model, where we could join it to information from other sources, or we could continue with our analysis.

### Chapter Review - Excel Tables

![image](https://github.com/user-attachments/assets/bff16a2b-95d5-43c3-9baf-2ec329797074)

## Dynamic Arrays
### Chapter Introduction - Dynamic Arrays
![image](https://github.com/user-attachments/assets/adefe19e-fc8a-4b2f-bb0f-08ee6f6c98d9)

（1）可以用一整列来减

> =C3:C12-E3:E12

![image](https://github.com/user-attachments/assets/6fa08ae0-6df8-401f-b1db-2a183c7ada9b)

(2)也可以直接乘

> =H4:H8*I3:K3

![image](https://github.com/user-attachments/assets/90f1e14c-a98b-4de1-845b-8ccc483e2548)


(3)SEQUENCE function

> =SEQUENCE(变量1 number of row we want,column，the number of what we start, how much we want to increase from this starting number in each row)
> =SEQUENCE(5,1,5000,1000)

![image](https://github.com/user-attachments/assets/1cb7dd4c-7d92-4d87-af2d-35732246a5db)

同样，对税率也进行
> =SEQUENCE(1,3,0.05,0.05)
![image](https://github.com/user-attachments/assets/107993cb-de91-4984-a7e4-69d07ca0ce5b)

对空着的cell 进行填充

> =H14#*I13#

![image](https://github.com/user-attachments/assets/fa909a24-3a56-412f-920f-0850083820f3)

![image](https://github.com/user-attachments/assets/2dd6ebb3-fd02-4035-9339-a38b84029d01)

### Dynamic Array Functions
(1)FILTER(总的范围，要筛选的范围)
> =FILTER(总的范围，要筛选的范围)

![image](https://github.com/user-attachments/assets/442b73a0-87c6-4964-ab98-5a7e99668490)

![image](https://github.com/user-attachments/assets/b772f691-9d81-467e-83e3-b383e68d983f)

（2）UNIQUE function
> =UNIQUE()

![image](https://github.com/user-attachments/assets/93d917b6-d3db-4e23-b1f2-ae8e967654cf)

紧接着对这列数据进行排序

> =SORT(UNIQUE(进行排序的范围))

（3）AVERAGEIFS(
=AVERAGEIFS(范围，)
![image](https://github.com/user-attachments/assets/a8c496d0-8da9-4434-954f-7e34bd1c4b4e)

![image](https://github.com/user-attachments/assets/bb32d984-56be-4abd-a760-099c20b1ec48)

![image](https://github.com/user-attachments/assets/099ce21a-1456-4801-bf22-60ea10c19fcd)

但是如果在源数据行新增加1行时，发现在avergae并没有更新，因为hard code I3:I11并没有更新

> 因此决定要把这部分变成动态的把I3:I11改成I3#

![image](https://github.com/user-attachments/assets/88db00ba-a360-41c0-92ab-3a9c365cb2eb)

### XLOOKUP()

Xlookup is a flexible function, as it allows us to look up and return values from both a vertical and horizontal array, while using the same function.

> =unique(来源）【可恶，我的excel没有这个】
![image](https://github.com/user-attachments/assets/fcc926f6-59be-40ca-87f9-9bf2d906c983)

![image](https://github.com/user-attachments/assets/33f4002a-a76e-4094-a613-5c27206720ce)

> =RANDARRAY(COUNT(Source_Data_GL3[GL Account]),1,0.1,0.9)

![image](https://github.com/user-attachments/assets/305ca04f-9210-4c2d-ad64-cee7ac53e99e)

![image](https://github.com/user-attachments/assets/e0bcd4b1-c9ef-4e3d-afc6-e52deca08282)

![image](https://github.com/user-attachments/assets/b1244952-1315-4a33-bddc-215474e8552f)

![image](https://github.com/user-attachments/assets/90202491-3340-43ba-ac94-5578a6fe7084)

![image](https://github.com/user-attachments/assets/da53a4b0-ce76-444e-a827-cf1d088ed825)

用XLOOKUP可以将另一个表里的内容更新到对应的表里：

注意：一开始要用@进行框架化，其次是固定住F2和G2列，这样当G列的rate变动时，D列也自动变动

![image](https://github.com/user-attachments/assets/d053f4f7-36bb-4720-aeec-1c74c844b922)

![image](https://github.com/user-attachments/assets/f9b6c800-729b-49b0-917c-a97e0e77fa91)

检查：可以看到当自己随机在最后面加一列的时候，序号2的地方自动更新且增加一个random数字，同时又更新到序号4

![image](https://github.com/user-attachments/assets/93f9a08f-31d1-41ae-adf2-edff224ffbb1)

### Chapter Review - Dynamic Arrays

![image](https://github.com/user-attachments/assets/1b2270aa-deff-4c8c-b832-c3c3c59837be)

## Pivot Tables

### Chapter Introduction - Pivot Tables

![image](https://github.com/user-attachments/assets/7d4325cb-b16a-4103-959a-ba94b4393aad)

### Summarize Data with a PivotTable

![image](https://github.com/user-attachments/assets/a2dc1d10-9d45-4114-ad60-37b471ff942f)

### Update & Sort a PivotTable

![image](https://github.com/user-attachments/assets/d91e6426-4f50-4b1a-9c77-96d59a987812)

### PivotTable Analyze Options

1.name

![image](https://github.com/user-attachments/assets/e33b13f5-16f4-4deb-94a2-c4b6b7c5ea77)

![image](https://github.com/user-attachments/assets/431d7ee6-9988-452b-b0fc-568f23da4dab)

![image](https://github.com/user-attachments/assets/29977ef6-4c62-4b2d-8ade-cdf95d7e630d)

2.format

![image](https://github.com/user-attachments/assets/02da78e9-1fb9-4a16-8cb2-9b759600a024)

3.group

把需要group的全选中后点group

![image](https://github.com/user-attachments/assets/7dcf0212-31d4-4173-bba1-e1f6dc62579b)

4.change the data source

1.首先会发现当新加入某一行的时候，pivot table并没有更新，因此需要refresh

![image](https://github.com/user-attachments/assets/abd965bc-d2c1-497a-8a3e-92eca1566c21)

刷新后就能看到自己刚刚加进去的了

2.如果一开始并不知道要用什么pivot table，可以查看recommendation

![image](https://github.com/user-attachments/assets/09b56bfa-f1d1-4b03-9d77-f43de4b7874e)

3.对这个面板的介绍

![image](https://github.com/user-attachments/assets/eeb74098-953c-421e-aa7e-15f5d63161a7)

### PivotTable Design Options

![image](https://github.com/user-attachments/assets/50f3f024-0220-4448-b913-60f5d3c33acc)

### Filtering with Slicers & Timelines

![image](https://github.com/user-attachments/assets/5ba21b02-99bd-4aa7-a8a4-8dc954cba37b)

![image](https://github.com/user-attachments/assets/ba9a4c8f-24ac-4c5b-8359-0ae7eaf46bd7)

![image](https://github.com/user-attachments/assets/d19f4fbb-f6b5-4ba2-9e17-03f5071cbc2a)

通过选择slicer，pivot table就可以进行自动筛选，就不用在最上面自己点选了

![image](https://github.com/user-attachments/assets/c65a49b9-f6c1-49c6-acbc-aa8b28138a78)

2.Timeline can only take a date field as input. As opposed to buttons, we cn drag a slider across the time period of our data and drill up or down to different granularity of date data, from years all the way down to days.

![image](https://github.com/user-attachments/assets/7368ba74-14d0-4ba5-a5e3-e66c1bcbfeab)

可以看到，如果只是drag year，就可以根据时间点进行筛选
![image](https://github.com/user-attachments/assets/976c25c9-3ddb-4cfa-b48f-8a0bbf4d0699)

### Pivot Charts
先改变pivote table里的内容
![image](https://github.com/user-attachments/assets/7402f108-5938-417c-a9d3-d7e5f95c63e0)

然后我们可以看到，旁边的label就变了：

![image](https://github.com/user-attachments/assets/2c4f5ab5-fd84-4619-a0c4-f113da80c02f)

可以看到，也可以进行改变：

![image](https://github.com/user-attachments/assets/dd7c2791-fbe6-435d-9b73-587d43026795)

### Analyze Data - Ideas in Excel

![image](https://github.com/user-attachments/assets/a3c31002-0265-4d38-a956-62f10889ce4c)

### Power Pivot
在case里会做

## Visualize data
### Chapter Introduction - Visualize Data in Excel
### Excel Visuals

![image](https://github.com/user-attachments/assets/75fa282a-ffe5-442f-8a06-af0f28f4510d)

### Dashboard Preview

![image](https://github.com/user-attachments/assets/13572bd8-1296-4063-a67e-5094e27c41f7)

### Net Earnings Waterfall

![image](https://github.com/user-attachments/assets/2c70f227-06eb-4689-bb3d-335a499425df)

下一步需要右键单击挨个设置成 set as total

![image](https://github.com/user-attachments/assets/37b5002e-1751-4811-9bf6-503475157b17)

![image](https://github.com/user-attachments/assets/db2cc0c1-ca8a-4753-b072-404f1d13a820)

These totals are not being added or taken away from the waterfall effect, they are just their own total here.

**其实从图里可以看出来先由revenue被cogs减，然后得到Gross profit,然后再继续呗后面的费用剪，最后得到Net Earnings**
**we deduct all of our expenses, and we arrive at our Net Earnings**.

下一步就是编辑format：

![image](https://github.com/user-attachments/assets/b05fd71b-7a6c-441f-b1c9-9dd4733495f0)

改变后还有记得标注变成thousands

![image](https://github.com/user-attachments/assets/aea19b28-602e-4ae4-8c4c-fc5d7a8949a0)

### Combo Chart - Cash Flow & Cash Balance

![image](https://github.com/user-attachments/assets/87ea5dd8-f128-4118-ab83-071fe5133357)

可以得到这样的图：

we are stacking the 3 components of the cash flow statement. Operations, investing and financing, and our overall cash balance is a line.

![image](https://github.com/user-attachments/assets/75fac08f-36d9-4287-8017-cb8a51040ae3)

下一步是formate：

（1）把角标放在最底下：

![image](https://github.com/user-attachments/assets/d04b5960-a895-4a24-9ff9-dd507679c92f)

![image](https://github.com/user-attachments/assets/6e92ce5d-6ef2-4857-9324-ae94b3a1e28b)

（2）把数值改成thousands

![image](https://github.com/user-attachments/assets/08fa9ab3-b7e9-46d3-93f6-e1fa303b5148)

然后把多出来的delete，反正也不需要，最后记得在header上把000标注上

（3）最后把series的名称也标注好：

![image](https://github.com/user-attachments/assets/8fd0f471-c2fb-418d-b1ee-8af4c2d964c5)

![image](https://github.com/user-attachments/assets/fc0b1e90-8d8f-4169-a75b-3b44d1e18bf0)

（4）把里面元素的颜色改变一下

![image](https://github.com/user-attachments/assets/ee1f5995-50ff-4b10-86fe-9eba7ec3984e)

（5）最后就是把line和header的chart title删掉

![image](https://github.com/user-attachments/assets/43a7fd6f-fe52-4e01-a3ae-9a2a93952f5c)

（6）把bar靠近一点，就把数值改小一点

![image](https://github.com/user-attachments/assets/ca457e67-8400-4367-b19e-fb7783cd38f8)

（7）把整张图标的border改成no line

![image](https://github.com/user-attachments/assets/621a54af-cfee-4a58-8f75-391d9cb9f8a1)

### Bullet Chart - Introduction
### Creating Bullet Chart

（1）先坐business 1 的

![image](https://github.com/user-attachments/assets/aac9f682-54c4-4220-af32-e920102116d9)

（2）选择switch column

![image](https://github.com/user-attachments/assets/11413ac1-d5cd-497f-b791-e6474605a0ba)

![image](https://github.com/user-attachments/assets/4601a1f7-7cbd-4217-a9e1-5e9e94055055)

(3)对里面的bar更改颜色：分别给这三个level上色，最后再把最后一个变成蓝色

![image](https://github.com/user-attachments/assets/a0459743-6204-4668-8b18-d96e3918c225)

（4）删掉grid并且把间距改成0

![image](https://github.com/user-attachments/assets/14286c72-61a8-4063-ba9e-9dfb122b820b)

（5）resize整理往上drag，删除tittle和legendandvalues

![image](https://github.com/user-attachments/assets/e103831c-f776-4798-9f7d-a2ee9636e5f7)

（6）更改百分比，改成1.0

![image](https://github.com/user-attachments/assets/05c31a32-17ef-4cc2-ab5f-05ceb2275c5e)

（7）增加data label并改颜色及inside end

![image](https://github.com/user-attachments/assets/8a8f3c42-e5e2-4a62-b248-2097804b39f4)

![image](https://github.com/user-attachments/assets/fa8fb508-f9f5-4baa-a97f-14e190c46b93)

（8）最后把border 变成no并resize

### Formatting Bullet Chart

（1）可以按住ctrl D进行duplicate，而无需重新继续做

![image](https://github.com/user-attachments/assets/d080e09d-6521-4a4b-a2cf-f8b2249ea76b)

（2）选中第二个，然后再把范围直接拖曳

![image](https://github.com/user-attachments/assets/dd14e2e9-4be5-4461-8d7b-dac95ebd1198)

但是发现， we lose the formating,但实际上就是挨个选择渐近色，第三个也是同样的做法

![image](https://github.com/user-attachments/assets/96c99d9e-5528-431a-ad81-df5035f49220)

（3）然后自己手动加label并手动对齐

![image](https://github.com/user-attachments/assets/7d8c3f01-55db-4594-8372-11a59cb34cba)

### Setting up Data Table for Bullet Chart

（1）This 3 thresholds that we want to appear in our bullet charts.

![image](https://github.com/user-attachments/assets/ea9fa599-5d31-4c4f-92cb-11a1714b97b1)

(2)第3列就是根据左边第1列来的

![image](https://github.com/user-attachments/assets/ce28b343-2105-480f-b385-881621cfb41a)

（3）要确保这些所有的数字的总的是100%

![image](https://github.com/user-attachments/assets/8c5eaed2-e6ee-490e-828b-9992d27ae250)

（4）这个数字是可变的

![image](https://github.com/user-attachments/assets/7a6888cf-5c88-4f7d-9195-58530f16a26b)

其实可以发现，如果变成65%，这里的空格就会变成15%

![image](https://github.com/user-attachments/assets/2495203c-865e-4f7d-8c94-8271bd1fff5a)

但是有一个问题，那就是如果数字超过80%，就会变成negative，我们不需要，因此需要进行处理，变成0，如果是负数的话

因此就用MAX function公式进行处理

![image](https://github.com/user-attachments/assets/7c9bac58-8b25-481a-a905-0952dee5601d)

继续新增两列：

![image](https://github.com/user-attachments/assets/80b52dc0-ccf6-49be-a8e7-0bb6bf63f0fa)

![image](https://github.com/user-attachments/assets/7492e6d4-dcfc-442f-b226-61baf2e60f68)

![image](https://github.com/user-attachments/assets/c0063095-3e49-4b0b-b710-5e7f9cb2b7a7)

![image](https://github.com/user-attachments/assets/3c6d2078-92fd-42a1-a674-fe6b9508732f)
（哈哈，感觉不是特别搞得懂这里的逻辑，回头再思考思考）

### Excel vs Dashboard Tools

power BI

### Chapter Review - Visualize Data in Excel

![image](https://github.com/user-attachments/assets/28d019f5-4ede-43a4-b3da-60898141f654)

## Course Summary

In this modle, including analyzing, transforming, and visualizing data. I am confident working with data that comes in different forms and structures, and be familiar with some different methods and techniques available in Excel to analyze my data, produce insights, and support better decision making. I understand the fundamental parts that make up data analysis in general.


add:

### Excel Visuals Continued

