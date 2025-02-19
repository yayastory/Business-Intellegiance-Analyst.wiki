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








