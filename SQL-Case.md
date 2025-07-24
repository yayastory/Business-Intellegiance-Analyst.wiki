Using SQL to answer specific business questions. Help th emarketing team make decisions for a new Haloooween social media campaign. Help the delivery team to make decision for a delivery efficency trial and help onboard a new member of the finance team by analyzing metrics over time. 

![image](https://github.com/user-attachments/assets/e44c8bf3-65eb-455b-9f36-7121c8244e90)

![image](https://github.com/user-attachments/assets/e7e99925-10e4-4faf-9270-c4087c5539b6)

## 学习文件链接
https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/Learner%20Files%20-%20SQL%20Case%20Study%20-%20WOWI%20Sales%20Analysis.zip

https://github.com/yayastory/Business-Intellegiance-Analyst/blob/main/SQL%20case.txt

### 用count(*)看总的有多少条数据

<img width="286" height="289" alt="image" src="https://github.com/user-attachments/assets/d6339f55-918f-4c2b-ade8-9883a41dd143" />

### 看是否是敏感数据

<img width="603" height="311" alt="image" src="https://github.com/user-attachments/assets/7268cc01-ca3b-4d13-b0a5-d7d0facfc22f" />

### Lineage key代表数据上一次是什么时候更新的

<img width="1652" height="728" alt="image" src="https://github.com/user-attachments/assets/845315ac-20f2-4fe2-b1dc-84d48f7c7b42" />

### Customer Data
In the customer dimension, the category column tells us that each of our customers is a novelty shop.

### 数总的数据行有几个用count(*)

<img width="383" height="366" alt="image" src="https://github.com/user-attachments/assets/91510c9a-f33c-4a20-8a52-f128fd745ac2" />

数总的数据行有几个用count(*)
 
### 把unknown的数据筛除
 
<img width="392" height="402" alt="image" src="https://github.com/user-attachments/assets/c12f4a95-b064-400f-b207-534127be4a51" />

## Product Data
 
<img width="865" height="315" alt="image" src="https://github.com/user-attachments/assets/4d009a71-46c8-4fb7-b5fa-2a5caf6b94c5" />

根据自己要的条件进行查询和查找
（1）	首先，根据观察，可以看到Stock Item Key,Stock Item,
 
<img width="542" height="229" alt="image" src="https://github.com/user-attachments/assets/fba3ee43-a745-4fd7-bf99-6fc616aa8444" />

* •	Count后面直接放列名称
* •	Where后面中括号住列名称
* •	=连接
* •	具体的字用单引号连接
 
<img width="654" height="341" alt="image" src="https://github.com/user-attachments/assets/86ec84e0-9c10-48df-905a-8d5700d3c7b1" />

<img width="760" height="514" alt="image" src="https://github.com/user-attachments/assets/6b079e22-263f-496b-b4d9-e488ea1479f9" />


 
## Marketing data可能会遇到的场景
 
<img width="677" height="270" alt="image" src="https://github.com/user-attachments/assets/208f1c5e-7c64-4123-b2ae-43c9d6845e29" />

### 针对第一个问题可以用min function和sub query来解决：

<img width="445" height="256" alt="image" src="https://github.com/user-attachments/assets/611c52f2-9ebb-45cd-913b-668ca87f0c75" />

首先回答 what is the unit price of the cheapest products that we currently sell, excluding unknown item.
 
•	* MIN[(Unit Price)]
* •	WHERE[Stock Item Key]!=0

### 第一步：目的：首先获得目标列：
 
<img width="439" height="292" alt="image" src="https://github.com/user-attachments/assets/6fd6434d-83b4-46fd-a84e-f06566ecbc9c" />


### 第二步，目的：过滤已经得到的结果:要筛选出单价最便宜的
 
<img width="643" height="392" alt="image" src="https://github.com/user-attachments/assets/93d6b704-cc97-4f14-b047-b1482553dbf4" />


目的：返回值不包含某些字眼并进行排序。然后在过滤语句里继续增加条件，使其不包含一些特殊字眼 AND语句和进行排序
•	* AND [Stock Item] NOT LIKE ‘%bag%’

 
<img width="635" height="251" alt="image" src="https://github.com/user-attachments/assets/079471f6-92d5-4f45-b396-9a2acb3e3a8c" />



## Marketing 场景：
 
<img width="781" height="346" alt="image" src="https://github.com/user-attachments/assets/05db019c-ca9f-49ac-abc3-acd8571581ba" />

解析：
### 第一步目的：找出名字里含有Mug或shirt的商品
方法：选择库存类目，单价，用Like语句筛选条件
 
<img width="555" height="441" alt="image" src="https://github.com/user-attachments/assets/4299616d-ff35-4dcb-98d9-43837b89ec8d" />


### 第二种方法也可以用count（*）

 
<img width="598" height="370" alt="image" src="https://github.com/user-attachments/assets/c28effd6-7d86-4b42-8a3a-1c6daaf39919" />


### 第三步目的：增加条件是black，但是要注意括号，这里指的是可以是mug也可以是shirt，但必须是黑色的
 
<img width="574" height="429" alt="image" src="https://github.com/user-attachments/assets/d6acd143-0026-4a5e-a673-5d33e5dec4c5" />

### 第四步目的：找到最便宜的那个的库存商品的ID，这个ID满足以上所有条件
方法：在原有的基础上增加item ID，并且将价格采用升序来排列
<img width="642" height="500" alt="image" src="https://github.com/user-attachments/assets/6701a3a4-d1c2-47a3-ade2-71456ecea3a7" />

 

### 最后一个问题：目的：找出编码为29的商品，计算markup
思路：
列出需要的列，计算公式
 
<img width="552" height="299" alt="image" src="https://github.com/user-attachments/assets/69e64801-2763-41ce-9edd-bf636a80615d" />


### 目的:将计算得到的结果整理小数点位
### 方法：用cast语句
 
<img width="590" height="418" alt="image" src="https://github.com/user-attachments/assets/b2a3cca3-0943-405e-bdf1-2029630704b0" />

## Delivery Efficiency
## 场景
 
<img width="780" height="317" alt="image" src="https://github.com/user-attachments/assets/e5603603-e03c-48c0-b243-43810b47c931" />

第一个问题：
 
<img width="620" height="409" alt="image" src="https://github.com/user-attachments/assets/e5d66bc6-29cb-4583-ae7e-bbc332fdad81" />

第二个问题：
Postcode,wings tip toy,超过3个
思路：
### 首先找到满足条件的post code ，返回值是90683,
### 条件是什么：wingtip toys 大于3个顾客的邮编是什么
 
<img width="452" height="417" alt="image" src="https://github.com/user-attachments/assets/a24fa1e0-babb-415b-8920-ec13331d6cd0" />

第二步，根据找到的**邮编，列举出customer，然后发现多了一个不是wingtip的顾客，但是这个Tailspin也满足是该邮编的，所以相当于，拿着得到的90683的结果重新去返回值。**
 
<img width="691" height="591" alt="image" src="https://github.com/user-attachments/assets/a1df1917-ccd1-42ae-ac48-54ae833c47d7" />

第三步：所以意味着要增加筛选条件，不仅需要90683，还得需要AND [Buying Group]是Wingtip Toys
<img width="865" height="589" alt="image" src="https://github.com/user-attachments/assets/fd288cf6-37cd-4199-893b-ba8c4c71d731" />

 
## 其他可能会遇到的情况
 
<img width="837" height="349" alt="image" src="https://github.com/user-attachments/assets/0fbf8f4f-4011-40fd-bf69-1f9f89f4d114" />



### 关于Decimal的用法：
 
<img width="788" height="315" alt="image" src="https://github.com/user-attachments/assets/5c5cec50-eb39-4b6b-a0e8-77c0b4cefdac" />

### Decimal(8,2)就代表最多8位数，2个小数，小数点前最多6位数。
<img width="865" height="479" alt="image" src="https://github.com/user-attachments/assets/c91ba5ba-39f4-49d8-9a59-34e607cf884e" />

 第二个问题：
### 把不同销售地区城市的总人数汇总合计：
 
<img width="623" height="527" alt="image" src="https://github.com/user-attachments/assets/765ae0d5-99fc-498c-98b5-57c4f487f9da" />

第二步：计算每一个Sales Territory组里的城市总数是多少
•	### 城市总数可以用ID进行计算，用的是COUNT([WWI City ID])。
 
<img width="737" height="505" alt="image" src="https://github.com/user-attachments/assets/a80eaa0c-46d6-4d9a-9f1a-5b948d242f9f" />


第三个问题是：
在该区域最大的城市的预计人口是多少？
因此首先要找到对应区域组[Sales Territory]最大的城市，### 用MAX（）公式来实现：
 
<img width="737" height="464" alt="image" src="https://github.com/user-attachments/assets/74d13dfc-6edb-4a7a-a7e9-8fdb014a684e" />

### 用ROLLUP()给出总的人数是多少
 
<img width="698" height="441" alt="image" src="https://github.com/user-attachments/assets/d867efed-63e1-494e-af18-90596f471c30" />


### 把NULL换一个名字，在最开头的时候用ISNULL公式替换
 
<img width="774" height="484" alt="image" src="https://github.com/user-attachments/assets/8867ad14-c08e-4bb3-984e-2b0ae0c93bba" />


## Advanced queries
第一个问题：
 
<img width="788" height="304" alt="image" src="https://github.com/user-attachments/assets/95bec201-4fd9-4ab8-b21d-fba3d38bd5e6" />


第一步：要知道when we are working with the fact table, we need to know what the type of data that are in it and whether null values can exist or not. 
 
<img width="692" height="392" alt="image" src="https://github.com/user-attachments/assets/850c27b3-0dbb-41a8-9a06-6def3b63c251" />

从表中观察可以看到只有Delivery Date Key can be NULL value, all the other columns must be populated. 所以我们并不需要太担心在WHERE 语句中。 因为nulls get dropped when working with equality operators. 
Reminder: from the ERD, we know that all the relationships to the fact table are either one to many or one to many or zero. And so this means we shouldn’t see any duplication in our facts.

观察：可以发现同样的发票，有不一样的salesperson，city也不一样
 
<img width="800" height="430" alt="image" src="https://github.com/user-attachments/assets/b0927b6b-70d2-42b3-9420-43820b9c881b" />

第二个问题：从ERD中可以看到是一对多的关系
第三个问题：最大化财务年度用MAX
 
<img width="688" height="382" alt="image" src="https://github.com/user-attachments/assets/427e6031-6686-49ea-bf0f-89154d7593e8" />

第三个问题：有哪些财务年度有销售收入?
### 用dimDate 的date来匹配factSale里有销售收入的date
 
<img width="714" height="531" alt="image" src="https://github.com/user-attachments/assets/708738f7-5a5a-4da9-90e7-36b2f3526228" />


为什么要用factSale？是因为如果只用dimDate，会发现实际上有没有销售收入的年份
 
<img width="786" height="465" alt="image" src="https://github.com/user-attachments/assets/7c693583-208b-4836-8fe4-5830e8d861df" />


因为通过观察，发现Invoice Date Key 可能会有null value。
### Sales by fiscal period
 
<img width="798" height="324" alt="image" src="https://github.com/user-attachments/assets/b3a11834-c121-4cc2-9b49-00d5ca9ef669" />

第一个问题分析：
定位出才财务年度，合计出总的收入；
思路：### 列出总的不含税销售收入，销售数量，利润，按照年度进行分组group by
 
<img width="744" height="498" alt="image" src="https://github.com/user-attachments/assets/f527beed-392e-4e26-b3d8-9dc5e2822c63" />


第二个问题：为什么16年的利润比15年高？
### 把年份改成月份。
 
<img width="822" height="482" alt="image" src="https://github.com/user-attachments/assets/c06ba287-4748-4617-abf8-35cabcbcec9b" />


但是可以发现，虽然改成月份，但是顺序并不一致，因此要### 对月份进行排序：
 
<img width="800" height="501" alt="image" src="https://github.com/user-attachments/assets/8a8dc005-b658-4431-a6cf-d3629be8a99a" />

返回结果:
 
<img width="799" height="333" alt="image" src="https://github.com/user-attachments/assets/47ddd5c4-d285-4cce-a812-5d06a44ee36c" />


继续调整：### 进行两次排序
<img width="801" height="529" alt="image" src="https://github.com/user-attachments/assets/ec1fd57f-9ba0-4a9b-a19c-801067831d7c" />

 
返回的结果：
 
<img width="812" height="320" alt="image" src="https://github.com/user-attachments/assets/f6b1ee01-eba9-483f-be05-b7ada4931562" />


通过排序后，可以看到2015年有12个财务月，但是2016年只有7个财务月.
另外，值得注意的一点是，该公司的第一个月是11月，而不是12月，因此第12个月是10月份。另外，在比较月的时候，有的是31天，有的是30天，也应该要考虑到这部分的情况。也就是具不具备可比性。


 

第一个问题：
思路：### 先得到总计收入
 
<img width="1044" height="420" alt="image" src="https://github.com/user-attachments/assets/ffa65b56-3610-4234-a35d-80bcae1ded28" />

<img width="974" height="441" alt="image" src="https://github.com/user-attachments/assets/2231c9e3-75ec-4f3b-bcb3-36c36dced539" />

问题问的是### 哪各产品销量最好在2016年？
 
<img width="864" height="462" alt="image" src="https://github.com/user-attachments/assets/c2312086-293f-4144-a821-bdd2c31e6c3b" />

可以看到返回的：
 
<img width="800" height="540" alt="image" src="https://github.com/user-attachments/assets/94c4035e-4672-49d1-851c-84b5ff5fa8ba" />

增加销售人员：
<img width="663" height="400" alt="image" src="https://github.com/user-attachments/assets/13d4eca1-51ec-4afd-bc4b-bc1e5daa2f44" />

 
可以看到返回值中，### 按照销售人员，销售产品进行分类并列出相应的：
 
<img width="927" height="489" alt="image" src="https://github.com/user-attachments/assets/73ac21db-1510-4edd-910e-5fd8985e4da8" />

## 下一个问题：
### 占的销售比
 
<img width="731" height="433" alt="image" src="https://github.com/user-attachments/assets/e455f955-39ca-44fd-9d3e-cb9840a92b5b" />


再下一步，将某个特殊的年份变成可以变动的，而不仅仅是2016：继续用sub query

### 先来找到最近的年份：
 
<img width="742" height="443" alt="image" src="https://github.com/user-attachments/assets/2e649908-1e1f-4a37-958c-964bb9d3e22b" />

接下来，把下面代码中出现‘2016’的地方全换成这一句（记得带括号）：
 
 
<img width="714" height="331" alt="image" src="https://github.com/user-attachments/assets/188c7acf-001f-4a55-b963-b8fbfb2d4cfe" />
<img width="716" height="314" alt="image" src="https://github.com/user-attachments/assets/e483a432-9777-4fd5-93d0-229b04e22573" />

## Top Selling Chilled Products
<img width="864" height="263" alt="image" src="https://github.com/user-attachments/assets/90fd6516-e647-402a-bf0c-6535676bf866" />

 
<img width="664" height="455" alt="image" src="https://github.com/user-attachments/assets/77a2481b-4529-45c0-8a0a-c7721e971556" />


 

但是要注意的是，查询结果中出现null，是因为用的是### Right Join，意味着give me all of the data that you find in the dimStockItem table that meets these conditions, even if there are no matching rows from factSale.
但是如果用的是left join，这样就不会出现同样的结果。
 
<img width="580" height="522" alt="image" src="https://github.com/user-attachments/assets/d820361a-481a-441a-9b7d-c5d8d98c2f4f" />







