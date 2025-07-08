## 学习目标

![image](https://github.com/user-attachments/assets/9bd8362d-fbc6-4af0-afb3-aab888d4379c)

![image](https://github.com/user-attachments/assets/b6189562-9f24-4536-90be-66081ea59908)

### 安装
![image](https://github.com/user-attachments/assets/e5dbd074-8816-45b9-aaf1-cfb2ab86d3f5)

![image](https://github.com/user-attachments/assets/6a63bd43-5ced-4646-a0ab-5686f92768b5)

_证书_

### 新建
右键单击新建query

![image](https://github.com/user-attachments/assets/5b97020e-e0af-4ccc-a679-d60145fa681c)

然后输入：

`SELECT CustomerKey as CustomerID, SUM(SalesAmount) as SalesAmount`

`FROM FactInternetSales`

`WHERE year(OrderDate) > 2010`

`GROUP BY CustomerKey`

`HAVING SUM(SalesAmount) >10000`

`ORDER BY SalesAmount DESC`

![image](https://github.com/user-attachments/assets/bcd9e4e5-22c4-49ff-9e8a-91a82527a99a)

然后点击 RUN

![image](https://github.com/user-attachments/assets/f30bf440-a285-41c0-a490-8e7ac1235e99)

注意：
**Windows 用Notepad++, Mac, use BBEdit**

### 设置在notepad中

1.新建

![image](https://github.com/user-attachments/assets/b005b6b3-4b8e-4c24-9db9-57fb2eeebb3a)

2.语言

![image](https://github.com/user-attachments/assets/ca444c90-e211-468f-97e9-7f52c38d73d9)

![image](https://github.com/user-attachments/assets/77469719-2d31-4781-88b2-722b60474726)

one of the most advantages of saving your queries in SQL format is that they are saved as SQL files, and this means that when you drag one into Azure Data Studio, it opens as a new tab already formatted as SQL.

### SELECT

**SELECT** allows you to decide what columns you want to return from the database. If you want to check whether this column are available, you can right click and check:eg. 

![image](https://github.com/user-attachments/assets/af3db8ad-3769-4dd6-a1ea-a6eda9075555)

### *的使用
`SELECT *` is a quick and easy way to return everything from a given table.

### FROM 
FROM statement tells us which table we want to get that data.

点击运行后，可以看到：

![image](https://github.com/user-attachments/assets/28e16ba3-cb32-4eba-b0b7-ea0b31abcc33)

继续添加，但是要注意的是一定**要在后面加逗号**，要不然will be missing or the query will break.但是记得**把前面的*号删了**，然后**最后一行是没有“，"号的**

用SELECT*是为了explore the query,但是在final query一定要放上具体的。

![image](https://github.com/user-attachments/assets/121e5eb9-2172-4bb7-a9fe-048f486c25b4)

### HAVING 可以进行条件筛选

从选中的表格中，根据特定的条件，进行分类以及筛选。可以发现条件不能用后面命名的，要用一开始的column aliases 在条件中。

the Aliases are only created after the HAVING statement.
![image](https://github.com/user-attachments/assets/d7557099-0cb0-4643-9ed0-280b06b1ee06)

`SELECT`
`SalesOrderNumber AS InvoiceNumber,`
`OrderDate,`
`SUM(SalesAmount) AS InvoiceSubTotal,`
`SUM(TaxAmt) AS TaxAmount,`
`SUM(OrderQuantity) AS TotalQuantity`

`FROM FactInternetSales`
`WHERE SalesTerritoryKey = 6`
`--WHERE SalesOrderNumber = 'SO51182'`

`GROUP BY SalesOrderNumber,OrderDate`
`Having SUM(SalesAmount) > 1000`

![image](https://github.com/user-attachments/assets/3470d6ed-589c-45f3-b9c6-9f2ac9cfa247)

The ORDER BY clause that we'll be looking at is used to change the order of the output rows of our query. It is sorting the finished product, and there fore the ORDER BY clause happens after the SELECT clause. Order of operations are one of the most important concepts.
In summary, the order in which we write up code is not the same as the order in which it is executed. The SELECT statement is executed much later, which is why we can't use those column aliases in the HAVING statement and above.
我们要看的 ORDER BY 子句用于改变查询输出行的顺序。它是对成品进行排序，因此 ORDER BY 子句发生在 SELECT 子句之后。操作顺序是最重要的概念之一。
总之，我们编写代码的顺序与代码执行的顺序并不相同。SELECT 语句的执行时间要晚得多，这就是为什么我们不能在 HAVING 语句及以上的语句中使用列别名的原因。

### ORDER BY to Sort Query Rows

`ORDER BY InvoiceSubTotal ASC`

但是注意前面要加上InvoiceTotal

`SELECT`
`SalesOrderNumber AS InvoiceNumber,`
`OrderDate,`
`SUM(SalesAmount) AS InvoiceSubTotal,`
`SUM(TaxAmt) AS TaxAmount,`
`SUM(OrderQuantity) AS TotalQuantity,`
`SUM(SalesAmount) + SUM(TaxAmt) AS InvoiceTotal`

`FROM FactInternetSales`
`WHERE SalesTerritoryKey = 6`
`--WHERE SalesOrderNumber = 'SO51182'`

`GROUP BY SalesOrderNumber,OrderDate`
`Having SUM(SalesAmount) > 1000`

`ORDER BY InvoiceSubTotal ASC`

![image](https://github.com/user-attachments/assets/bdaecc43-08be-4b7f-83dc-e9d8bdb5ccb2)

### Filtering Rows TOP N

这里要注意如果要用这个公式，后面不能用升序ASN 而是要用DESC

### Filtering Rows TOP N percent

这里要注意如果要用这个公式，后面不能用升序ASN 而是要用DESC

`SELECT TOP(10) PERCENT`
`SalesOrderNumber AS InvoiceNumber,`
`OrderDate,`
`SUM(SalesAmount) AS InvoiceSubTotal,`
`SUM(TaxAmt) AS TaxAmount,`
`SUM(OrderQuantity) AS TotalQuantity,`
`SUM(SalesAmount) + SUM(TaxAmt) AS InvoiceTotal`

`FROM FactInternetSales`
`WHERE SalesTerritoryKey = 6`
`--WHERE SalesOrderNumber = 'SO51182'`

`GROUP BY SalesOrderNumber,OrderDate`
`Having SUM(SalesAmount) > 1000`

`ORDER BY InvoiceSubTotal DESC`

![image](https://github.com/user-attachments/assets/e5b3b2b6-903b-4bf1-ac7e-b82d851c0997)

### 粘贴在note pad中并更改语言

### 用offset 和FETCH来筛选

![image](https://github.com/user-attachments/assets/9ffb5842-ff53-432e-b4cb-4732a7d8b821)
`SELECT `
`SalesOrderNumber AS InvoiceNumber,`
`OrderDate,`
`SUM(SalesAmount) AS InvoiceSubTotal,`
`SUM(TaxAmt) AS TaxAmount,`
`SUM(OrderQuantity) AS TotalQuantity,`
`SUM(SalesAmount) + SUM(TaxAmt) AS InvoiceTotal`

`FROM FactInternetSales`
`WHERE SalesTerritoryKey = 6`


`GROUP BY SalesOrderNumber,OrderDate`
`Having SUM(SalesAmount) > 1000`

`ORDER BY InvoiceSubTotal DESC`

`OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY`

### 用Rows DISTINCT来筛选

`SELECT DINSTINCTCustomerKey`

`From FactInternetSales`

`ORDER BY CustomerKey`

![image](https://github.com/user-attachments/assets/5d29c064-d85c-407c-bfc4-e2bf0801c3c2)

### 使用distinct的时候必须要将特征保持一致

![image](https://github.com/user-attachments/assets/db6b8ad9-5a54-4506-80e1-1e31b81ec8d7)

### 如果不用distinct，就可以用其他没有list的进行排序

![image](https://github.com/user-attachments/assets/d93aaa13-87ad-4fbc-a49f-9be9712d7c8e)

练习：

![image](https://github.com/user-attachments/assets/667ce8b2-16aa-489e-9737-ab0b830363f1)

题目2：
![image](https://github.com/user-attachments/assets/6971e2e5-c32c-44f4-904e-049dbdb4a791)

![image](https://github.com/user-attachments/assets/9bba40ef-ab11-4b86-b09a-2f0db0232f71)

题目3：

![image](https://github.com/user-attachments/assets/e78220ba-88dd-4b51-a813-e4085282012f)

![image](https://github.com/user-attachments/assets/8fd478f5-4e0c-4b04-8a46-a56f774d8b5d)

## Manipulating Values with Functions

![image](https://github.com/user-attachments/assets/4264e15c-c9ba-4dc4-a4a4-9ba187b98033)

### Counting Rows with COUNT() Aggregation
 
注意，aggrefated 型的公式 can't match with non aggregated attributes.

![image](https://github.com/user-attachments/assets/0ffc2b82-cc28-4eef-babb-2b4033efd1f1)

### 忽略NULL Value的值

SELECT * FROM DimCustomer

SELECT COUNT(*) AS TotalCustomers FROM DimCustomer

SELECT COUNT(MiddleName) AS MiddleNameCount FROM DimCustomer --- 这一句会直接忽略NULL 的部分

![image](https://github.com/user-attachments/assets/c39c1fef-f6cb-4b17-a335-5dc101745f39)

### 数据类型

Numeric,Date&Time, String, Other

![image](https://github.com/user-attachments/assets/885f7263-8d2e-46cd-869d-dfb5cb9c92e2)

在下图中，可以看到所需要的储存空间大小：

![image](https://github.com/user-attachments/assets/329821f4-66b9-4b56-abed-036b9bcf2382)

![image](https://github.com/user-attachments/assets/7741d8bd-12de-47f5-b08d-be15f00721fe)

### 用ROUND做四舍五入，用FLOOR 抹除为0

`ROUND(SUM(SaleAmount),1) AS InvoiceSubtotalRounded`

`FLOOR(SUM(TaxAmt)) AS TaxAmountFloor,`

建议：复制出另一列，这样可以方便对照检查。

![image](https://github.com/user-attachments/assets/1b45c2ab-308c-4458-bac5-882d0d7c3ebb)

### Boolean Data Type

![image](https://github.com/user-attachments/assets/965b46e5-56a8-4ec5-96d4-affa85b6e7ab)

## Date and Time Data Types

![image](https://github.com/user-attachments/assets/e716a13c-f1d7-4df9-a444-045eb250217c)

### Datepart Values

![image](https://github.com/user-attachments/assets/f81e2bf8-6134-4cb2-a078-9bc55c274426)

### Date and Time Functions

![image](https://github.com/user-attachments/assets/570703bd-d311-47f0-a34c-f3d630fce50d)

### 用GETDATE()来获取当前日期

![image](https://github.com/user-attachments/assets/79cd3b22-8d19-4fa5-8f5a-6ef58a76a495)

增加两条语句后可以看到直接摘出了日期

![image](https://github.com/user-attachments/assets/84909bbd-0d5f-45aa-a4f8-6672d2d322e8)

### 用DATEDIFF(day,xxx,xxx)来获得天数差或小时差

![image](https://github.com/user-attachments/assets/bb1bd09e-7318-40f5-bccb-d745c4daefc4)

![image](https://github.com/user-attachments/assets/e917040f-311f-497d-adb4-0baa06e81df2)

### 用DATEADD来增加天数

![image](https://github.com/user-attachments/assets/3875957e-d8c4-4daa-99f1-6c3a68abd5ce)

SELECT

GETDATE() AS DateTimeStamp,
DueDate,
ShipDate,
DATEDIFF(day,ShipDate,DueDate) AS DayBetweenShipDateAndDueDate,
DATEDIFF(hour,ShipDate,DueDate) AS HoursBetweenShipDateAndDueDate,
DATEADD(day,10,DueDate) AS DueDatePlusTenDays

FROM FactInternetSales

**这个公式的好处就是可以计算天数**for the end of a 30 day credit term, or try to calculate AR aging on a weekly basis, and you can also use negative numbers in this date add function. so when we run that, we can get the date before the due date.

### 用month()公式来获得月份

![image](https://github.com/user-attachments/assets/11ca5ca4-708b-43f3-8494-e6f0118caec2)

`SELECT`

`MONTH('20201011') AS MonthNumberical`

### 设置英国或美国日期返回不一样的值

默认是美国的：

![image](https://github.com/user-attachments/assets/2041b111-b3a4-4a06-8b23-df8bb2c55895)

`SELECT`

`DATENAME(month,'02/12/2020') as MonthName`

设置英国：

![image](https://github.com/user-attachments/assets/dfc1e60e-618c-4a6a-b57d-ccf39d15b1ff)

`SET LANGUAGE British`
`SELECT`

`DATENAME(month,'02/12/2020') as MonthName`

这样做的好处是可以降低不必要的风险。

### Server Property Collation

`SELECT CONVERT(varchar(256),SERVERPROPERTY('collation'))`

![image](https://github.com/user-attachments/assets/43e130f7-2b1a-4ba4-9f73-d27453444cd5)

CP1 : our database supports English and German characters;
CI: data is case insensitive. 也就是说大小写写的时候没有多少影响，返回的值都是一样的。
AS： means accent sensitive. 比如e上法语和英语上有区别，sensitive的话就需要非常准确。

### Text or String Data Types

![image](https://github.com/user-attachments/assets/2b11f1c6-cc4e-4213-8958-0eb4a2e13202)

![image](https://github.com/user-attachments/assets/e9e2ce8a-195d-473a-93ba-ef6f20c41c87)

### String Functions

![image](https://github.com/user-attachments/assets/4258b932-034e-4478-af64-c20d82c9f343)

### 把两个区域的值结合起来用CONTACT String Function

`SELECT `
`EnglishProductName as ProductName,`
`EnglishDescription as ProductDescription,`
`CONTACT(EnglishProductName,'-',EnglishDescription) as ProductNameAndDescription`

`FROM DimProduct`

![image](https://github.com/user-attachments/assets/cd32a93d-2991-47ed-a908-daf03b759efa)

![image](https://github.com/user-attachments/assets/f34528a7-8dcd-48ba-affe-2c05386ea3bc)


`SELECT `
`EnglishProductName as ProductName,`
`EnglishDescription as ProductDescription,`
`CONTACT(EnglishProductName,'-',EnglishDescription) as ProductNameAndDescription`

`FROM DimProduct`
`WHERE ProductKey = 555`

![image](https://github.com/user-attachments/assets/9c64104b-6245-4f7f-a597-aaa61aa0bd6a)

### LEN UPPER LOWER REPLACE String functions
用len（）公式来确定长度，UPPER 和LOWER公式，REPLACCE公式
![image](https://github.com/user-attachments/assets/b6a6447f-0b8a-4f7d-a3f3-4955ddf1c708)

`SELECT `
`EnglishProductName as ProductName,`
`EnglishDescription as ProductDescription,`
`CONCAT(EnglishProductName,'-',EnglishDescription) as ProductNameAndDescription,`
`Len(EnglishDescription) as Descriptionlength,`
`Upper(EnglishProductName) as UpperProductName,`
`Lower(EnglishProductName) as LowerProductName`

`From DimProduct`
`WHERE ProductKey = 555`

![image](https://github.com/user-attachments/assets/51366321-248c-401a-8d1c-1f849906a581)

`REPLACE(EnglishProductName,'Front','Ultra Durable Front') as EnglishProductNameReplaced`

![image](https://github.com/user-attachments/assets/0b269e94-fe23-4a76-80c1-acf8ef7b1ec1)

`SELECT `
`ProductKey,`
`ProductAlternateKey,`
`EnglishProductName as ProductName,`
`EnglishDescription as ProductDescription,`
`CONCAT(EnglishProductName,'-',EnglishDescription) as ProductNameAndDescription,`
`Len(EnglishDescription) as Descriptionlength,`
`Upper(EnglishProductName) as UpperProductName,`
`Lower(EnglishProductName) as LowerProductName,`
`REPLACE(EnglishProductName,'Front','Ultra Durable Front') as EnglishProductNameReplaced,`
`LEFT(ProductAlternateKey,2) as ProductShort`

`From DimProduct`
`WHERE ProductKey = 555`

下一个去掉前3个，然后再截取

![image](https://github.com/user-attachments/assets/ff480efc-07e7-48d5-ac32-4c6d5888e975)

`SELECT `
`ProductKey,`
`ProductAlternateKey,`
`EnglishProductName as ProductName,`
`EnglishDescription as ProductDescription,`
`CONCAT(EnglishProductName,'-',EnglishDescription) as ProductNameAndDescription,`
`Len(EnglishDescription) as Descriptionlength,`
`Upper(EnglishProductName) as UpperProductName,`
`Lower(EnglishProductName) as LowerProductName,`
`REPLACE(EnglishProductName,'Front','Ultra Durable Front') as EnglishProductNameReplaced,`
`LEFT(ProductAlternateKey,2) as ProductShort,`
`RIGHT(ProductAlternateKey,len(ProductAlternateKey)-3) as ProductAlternateKey2`

`From DimProduct`
`WHERE ProductKey = 555`

### Comparison Operators

![image](https://github.com/user-attachments/assets/5f8f1bbe-56a2-409f-aef1-1f4c2092322d)

### NULL

We can not compare anyting to it. But we can use IS keyword.

![image](https://github.com/user-attachments/assets/19211d92-1e61-4e5b-a4f1-5ff64564eaf8)

![image](https://github.com/user-attachments/assets/bcc2e1f0-b2a5-44b8-a911-290393ff837d)

`SELECT *`

`From DimProduct`
`Where Class IS NULL`

But if we put "NOT NULL", we have to write that with these keywords instead of the "Not equal to".

Remark: check the column definition to see exactly what you're dealing with before you write those conditions. so we can wirte it like below:

![image](https://github.com/user-attachments/assets/143110e0-8bcf-40b5-8edb-625ec53da761)

`SELECT *`

`From DimProduct`
`Where Class <> 'H' OR CLASS IS NULL`

### Logical Operator

![image](https://github.com/user-attachments/assets/39f8816b-889b-48ca-8186-89259c4cc4c1)

注意：这里加了*号，后面就return不出来

![image](https://github.com/user-attachments/assets/2c5b12d0-293b-4016-b89a-9b4f1025f125)

删掉*号后，就可以了

![image](https://github.com/user-attachments/assets/7378d098-74da-441a-87bc-4e60656d1251)

### Logical Operator-Common Reeors

![image](https://github.com/user-attachments/assets/651a984d-d6d2-44f0-85d6-c2efa2e4a660)

`SELECT `

`EnglishProductName,`
`EnglishDescription,`
`Color,`
`[Status]`

`From DimProduct`

`Where Class <> 'H' OR CLASS IS NULL`

### 增加 AND 条件语句，但是要注意加括号，作为顺序

1.不加括号的返回值

![image](https://github.com/user-attachments/assets/5f630401-8f09-4462-afed-769199d8e6bf)

2.增加括号

![image](https://github.com/user-attachments/assets/beeace49-f136-4fd4-8e51-439013af0045)

### Advanced Logical Operators - IN and BETWEEN

![image](https://github.com/user-attachments/assets/390de8b3-8cb2-4556-999d-59096ac0ebaf)

### IN function的好处是可以直接在句子后面加条件

![image](https://github.com/user-attachments/assets/bcb9aba0-0b62-443d-abcb-571b72ff7f7e)

`SELECT `


`EnglishProductName,`
`EnglishDescription,`
`Color,`
`[Status],`
`Class`

`From DimProduct`

`Where Color IN ('Black','Silver','White','Yellow')`

### 用该条件语句来查找处于某个特殊区间的值

![image](https://github.com/user-attachments/assets/935fb145-5233-4acf-9e67-76062de9e609)

### 用BETWEEN语句来返回特定的值

![image](https://github.com/user-attachments/assets/b1ea9c98-53c7-4f8a-b504-a02f0bb72331)

`SELECT `

`EnglishProductName,`
`EnglishDescription,`
`Color,`
`[Status],`
`Class,`
`SafetyStockLevel`

`From DimProduct`

`Where (SafetyStockLevel BETWEEN 500 AND 1000) AND [Status] IS NOT NULL`
`--Where (SafetyStockLevel >=500 and SafetyStockLevel <=1000) AND [Status] IS NOT NULL`
`--Where Color IN ('Black','Silver','White','Yellow')`

### Advanced Logical Operators - LIKE

![image](https://github.com/user-attachments/assets/a12df764-0d78-4fbb-93cd-3d3676444027)

### 用IIF来创建conditional column

![image](https://github.com/user-attachments/assets/afce5fa5-210e-4543-81c4-4da1a26999e9)

在where那里再写一次

### 用TAB可以format

### Replacing NULL Using IIF, ISNULL and COALESCE

![image](https://github.com/user-attachments/assets/e30d9b67-2dc2-405c-8cce-e952a1781548)

### Using CAST to Change the Data Type

![image](https://github.com/user-attachments/assets/d0fdd856-e86e-4bfa-8809-0702bfe87ad5)

![image](https://github.com/user-attachments/assets/f77d1a24-d3e5-43a8-aa17-9ca9080a8083)

### Using a NATIONAL for UNICODE Best Practice

在前面加N 可以告诉SQL也需要查询unicode

## Theory

![image](https://github.com/user-attachments/assets/3983ddbd-1608-489e-9e70-9ac90f4f64a0)

![image](https://github.com/user-attachments/assets/26d72712-77a3-499d-afc7-c2b5980a61f5)

![image](https://github.com/user-attachments/assets/e877d183-2e70-4b65-93fe-7ffa549d3014)

![image](https://github.com/user-attachments/assets/1f9b1a60-31ef-4ef9-b855-9270d38551a6)

![image](https://github.com/user-attachments/assets/84d3f04a-9138-4a72-999d-5974e54ca3c1)

![image](https://github.com/user-attachments/assets/a181b369-d0fc-45aa-9ad4-11edb3d81f16)

![image](https://github.com/user-attachments/assets/9d317334-59d3-49fd-864f-9dbdae9bee6d)

![image](https://github.com/user-attachments/assets/11f90a9d-8bcf-415e-8620-c4e9707baa24)

![image](https://github.com/user-attachments/assets/540b259b-2d8c-41c9-9d24-7f1e2556791f)

![image](https://github.com/user-attachments/assets/0077545f-c258-4694-aa39-736324444819)

![image](https://github.com/user-attachments/assets/45ebac52-abca-49a3-92e2-3784c4806a2f)

![image](https://github.com/user-attachments/assets/051c0f9c-5f55-4779-b3e3-e6b07c2e0bbf)

## working with multiple tables

![image](https://github.com/user-attachments/assets/a3e0cf66-787d-492a-b086-4a8e00ceaeb4)

![image](https://github.com/user-attachments/assets/2e0ddeaf-5320-4b2f-af04-75f57bad78b4)

![image](https://github.com/user-attachments/assets/56543595-e131-4dfe-8b94-98fb19e31656)


### JOIN

![image](https://github.com/user-attachments/assets/83c93257-02c2-41b5-a25a-fa272dcd2b1b)

![image](https://github.com/user-attachments/assets/311482d0-6bb3-4c4a-96bf-73de544f50fa)

![image](https://github.com/user-attachments/assets/3ac45b68-f829-4bc4-877e-a755cd719e35)

![image](https://github.com/user-attachments/assets/cc4f6763-80f7-4ea6-803a-09baaf166fa4)

![image](https://github.com/user-attachments/assets/c288fe31-baf8-49e6-855c-f0990cc7f8b6)

### A Basic INNER JOIN Using Sales and Customers

![image](https://github.com/user-attachments/assets/361d4982-c804-4cad-b97d-4638cf4e63eb)

改了下名，显得更为简洁

![image](https://github.com/user-attachments/assets/d98dc2b6-b396-4c5b-97b9-f365d3bc5fec)

注意：后面几排都没有，号，以及第一排要删除*号

`SELECT *`
`FROM FactInternetSales AS fs`
    `INNER JOIN DimCustomer AS dc`
     `ON fs.CustomerKey = dc.CustomerKey`

### 用CONCAT()来提取想要的内容并合并

注意单引号里的有一个空格

![image](https://github.com/user-attachments/assets/195c9853-b4ce-410c-b05e-3076d37da651)

### 用GROUP BY()对筛选出的内容进行分组，并且用SUM进行合计

注意：我这里没写SUM的时候，只用group by然后什么都没有写出来，但是用了SUM才显示

![image](https://github.com/user-attachments/assets/02645407-8854-41fe-a7b9-c8f50801d2ab)

![image](https://github.com/user-attachments/assets/44d6fe9f-d5e4-42a8-978c-e367223afd9e)

### 用TOP（100）来选出最高的100个，用ORDER BY（）DESC 根据花费的钱排序之前

![image](https://github.com/user-attachments/assets/99c84b26-0760-492f-bc80-262b090b9bfe)

### 回顾operations的顺序
![image](https://github.com/user-attachments/assets/83d0df07-0f73-42e5-b4b4-0201920569c0)

所有的上述操作主要是给市场部一个名单进行针对性的指示。

### 用INNER JOIN来提出对应的货币名称

![image](https://github.com/user-attachments/assets/6c72fe22-645c-4195-b117-257ed31941a3)

### 用HAVING 语句 然后继续筛选 出对应的（因为之前提取的还包含其他的货币）

用=‘’号

![image](https://github.com/user-attachments/assets/063a6a2d-8a39-40b3-87d0-6b70847de5b5)

`SELECT TOP(100)`

`CONCAT(dc.FirstName,' ',dc.LastName) AS CustomerName,`
`dc.EmailAddress AS EmailAddress,`
`SUM(fs.SalesAmount) AS AmountSpent,`
`dcy.CurrencyName AS CurrencyName`

`FROM FactInternetSales AS fs`
    `INNER JOIN DimCustomer AS dc`
    `ON fs.CustomerKey = dc.CustomerKey`
    `INNER JOIN DimCUrrency as dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`

`GROUP BY dc.FirstName,dc.LastName,dc.EmailAddress,dcy.CurrencyName`

`HAVING dcy.CurrencyName = N'US Dollar'`
`ORDER BY AmountSpent DESC`

由于有uni code，所以需要在最前面加N

![image](https://github.com/user-attachments/assets/f3bdf02d-b396-443a-9b0a-155e20a8b913)

### 也可以用WHERE 语句来筛选，达到同样的目的

![image](https://github.com/user-attachments/assets/50e83198-f7a1-4555-9073-37613fef1a47)

二者的区别：
In the first scenario, we were pulling all the rows from FactInternetSales regardsless of their currency, and we are grouping those transactions by currency. For the SQL,engine to go through and group all matching rows takes a lot of processing power. 
So if we can limit the amount of rows that we are passing into that GROUP function, that's generally going to be better. 

So in the second option, we have limited the number of rows being taken from the FactInternetSales table, meaning that we are only passing US dollar rows to this GROUP BY faction. And that actually means that we can get rid of this currency name grouping all together. And we don't need to select 

![image](https://github.com/user-attachments/assets/a42163f7-3e29-4b56-b164-bd773f93063d)

**Remember that that WHERE Clause comes after the FROM, because it filters the original rows in the table. That means that the rest of our query is dealing with less data, which is going to make it faster. **

**The HAVING clause comes after the GROUP BY because it is used to filter the grouped rows, but putting the currency filter therte would make our query slower**. 

### INNER JOIN  不起作用的时候

![image](https://github.com/user-attachments/assets/2bd04e21-4780-4a43-8240-95e66691a8ee)

`SELECT  `

    `dp.EnglishProductName AS ProductName,`
    `dp.Color AS ProductColor,`
    `dp.Size AS ProductSize,`
    `SUM(fs.SalesAmount) AS SalesAmount`


`FROM FactInternetSales AS fs`
   `INNER JOIN  DimProduct AS dp`
   `ON fs.ProductKey = dp.ProductKey`

`WHERE dp.Status = N'Current'`

`GROUP BY dp.EnglishProductName,dp.Color,dp.Size`

`ORDER BY SalesAmount DESC`

![image](https://github.com/user-attachments/assets/2944533f-764f-4ed5-9e6d-d51f379c5b5b)

### RIGHT JOIN
把所有是NULL的变成0.

![image](https://github.com/user-attachments/assets/722371c1-9e4a-408c-a690-993c8c8d480a)

### LEFT JOIN

![image](https://github.com/user-attachments/assets/73afb52b-31a2-4c0e-a8f3-86b0d1516a84)

![image](https://github.com/user-attachments/assets/0be3b843-7ff0-4e3d-9192-12a36e9e71da)

### Bridge Tables for Many-to-many Relationships

![image](https://github.com/user-attachments/assets/dd861b18-7d15-4a2b-a5f1-dcd522928d83)

![image](https://github.com/user-attachments/assets/e6c74d76-71cb-4461-8ab7-de8bb6442f9e)

`SELECT `
    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `dsr.SalesReasonReasonType AS SalesReason,`
    `fs.SalesAmount AS SalesAmount`


`FROM FactInternetSales AS fs`
    `INNER JOIN FactInternetSalesReason AS fsr `
    `ON fs.SalesOrderNumber = fsr.SalesOrderNumber AND fs.SalesOrderLineNumber = fsr.SalesOrderLineNumber`
    `INNER JOIN DimSalesReason AS dsr `
    `ON fsr.SalesReasonKey = dsr.SalesReasonKey`
`WHERE fs.SalesOrderNumber = N'SO51178'`

**注意重复数据**

![image](https://github.com/user-attachments/assets/62d953de-e36d-41ea-b170-e96758663f4f)

From the above pic, we have some overlap between sales reasons, so our advice would be document this and call it out when you havd over the results.
It is really helpful to understand the structure of the data and to use the diagram to help you to do that. And most importantly, bu understanding your data you will be able to more clearly communicate what it means and any complexities associated with it.  

`SELECT `
    `--fs.SalesOrderNumber AS InvoiceNumber,`
    `--fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `dsr.SalesReasonReasonType AS SalesReason,`
    `SUM(fs.SalesAmount) AS SalesAmount`


`FROM FactInternetSales AS fs`
    `INNER JOIN FactInternetSalesReason AS fsr `
    `ON fs.SalesOrderNumber = fsr.SalesOrderNumber AND fs.SalesOrderLineNumber = fsr.SalesOrderLineNumber`
    `INNER JOIN DimSalesReason AS dsr `
    `ON fsr.SalesReasonKey = dsr.SalesReasonKey`
`--WHERE fs.SalesOrderNumber = N'SO51178'`
`GROUP BY dsr.SalesReasonReasonType`

![image](https://github.com/user-attachments/assets/af34d162-bf6f-4b81-8a3a-9b4f2cb7f568)

## Appending Data with a UNION

### union
![image](https://github.com/user-attachments/assets/77cd25ef-2b3f-4b03-9e95-bea06ab7de95)

### UNION ALL
![image](https://github.com/user-attachments/assets/818c7773-b5cc-41d8-828b-bbad8327f1ff)

### Creating A UNION between Internet and Reseller Sales

![image](https://github.com/user-attachments/assets/e12136a5-6561-4a40-b45f-c2f67c8a5d28)

### Identifying the Source of Each UNION Row

### Creating a UNION between Internet and Reseller Sales

`SELECT *`


`FROM FactInternetSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs,`

![image](https://github.com/user-attachments/assets/c64ea315-f744-4d15-93f8-ba4a078f0b2d)

`SELECT `

    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `fs.OrderDate AS OrderDate,`
    `fs.SalesAmount AS SalesAmount,`
    `fs.TaxAmt AS TaxAmount,`
    `fs.Freight AS FreightAmount,`
    `fs.OrderQuantity AS Quantity,`

    `dp.EnglishProductName AS ProductName,`

    `dpsc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dpc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dst.SalesTerritoryCountry AS Country,`
    `dst.SalesTerritoryRegion AS Region,`

    `dpr.EnglishPromotionName AS PromotionName,`
    `dpr.EnglishPromotionType AS PromotionType,`
    `dpr.EnglishPromotionCategory AS PromotionCategory,`

    `dcy.CurrencyName AS Currency`


`FROM FactInternetSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs.SalesTerritoryKey = dst.SalesTerritoryKey`
    `INNER JOIN DimPromotion AS dpr `
    `ON fs.PromotionKey = dpr.PromotionKey`
    `INNER JOIN DimCurrency AS dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`

`WHERE YEAR(OrderDate) IN (2012,2013)`

下一步要做的是建立另一个完全一样的查询，但是来源又是另一个地方。

上下两个表一模一样，只是中间加了个UNION，以及来源不一样

![image](https://github.com/user-attachments/assets/b1c44851-1b98-40bc-a401-0b63704134c5)

需要的查询的内容不一样，那么就在原先的表上自己加一个，另一个相匹配在来源2里增加

![image](https://github.com/user-attachments/assets/33c7fb3a-4887-4ef0-8d84-b221b59a6c4f)

`SELECT `
    `-- sALES AND PROMO SUMMARY FROM INTERNET SALES`
    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `fs.OrderDate AS OrderDate,`
    `fs.SalesAmount AS SalesAmount,`
    `fs.TaxAmt AS TaxAmount,`
    `fs.Freight AS FreightAmount,`
    `fs.OrderQuantity AS Quantity,`

    `dp.EnglishProductName AS ProductName,`

    `dpsc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dpc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dst.SalesTerritoryCountry AS Country,`
    `dst.SalesTerritoryRegion AS Region,`

    `dpr.EnglishPromotionName AS PromotionName,`
    `dpr.EnglishPromotionType AS PromotionType,`
    `dpr.EnglishPromotionCategory AS PromotionCategory,`

    `dcy.CurrencyName AS Currency,`

    `'web' AS Source`


`FROM FactInternetSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs.SalesTerritoryKey = dst.SalesTerritoryKey`
    `INNER JOIN DimPromotion AS dpr `
    `ON fs.PromotionKey = dpr.PromotionKey`
    `INNER JOIN DimCurrency AS dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`

`WHERE YEAR(OrderDate) IN (2012,2013)`




`UNION`



`SELECT `
`-- SALES AND PROMO SUMMARY FROM RESELLER SALES`
    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `fs.OrderDate AS OrderDate,`
    `fs.SalesAmount AS SalesAmount,`
    `fs.TaxAmt AS TaxAmount,`
    `fs.Freight AS FreightAmount,`
    `fs.OrderQuantity AS Quantity,`

    `dp.EnglishProductName AS ProductName,`

    `dpsc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dpc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dst.SalesTerritoryCountry AS Country,`
    `dst.SalesTerritoryRegion AS Region,`

    `dpr.EnglishPromotionName AS PromotionName,`
    `dpr.EnglishPromotionType AS PromotionType,`
    `dpr.EnglishPromotionCategory AS PromotionCategory,`

    `dcy.CurrencyName AS Currency,`

    `dr.ResellerName AS Source`
`--from above, we can see we have more column than we did in the first, and we said in order to use the UNION we need the same number, so what we need to do is to make the first query also has a column named Source`


`FROM FactResellerSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs.SalesTerritoryKey = dst.SalesTerritoryKey`
    `INNER JOIN DimPromotion AS dpr `
    `ON fs.PromotionKey = dpr.PromotionKey`
    `INNER JOIN DimCurrency AS dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`
    `INNER JOIN DimReseller AS dr `
    `ON fs.ResellerKey = dr.ResellerKey`

`WHERE YEAR(OrderDate) IN (2012,2013)`

### Using ORDER BY with a UNION

ORDER BY只在放在最后的final table后面

![image](https://github.com/user-attachments/assets/80e9150d-7df3-48f1-ada9-74df8673e810)

## Other Types of JOIN

### SELF JOIN

![image](https://github.com/user-attachments/assets/b6c1e15d-3e01-429c-9ed6-d60f04aede81)

### CROSS JOIN

![image](https://github.com/user-attachments/assets/a09fe18d-9b5d-4a93-b0e0-48db0342a434)

### 创建view
开头：
![image](https://github.com/user-attachments/assets/a1619689-266f-4d10-aa4e-56cbd20a098d)
结尾：
![image](https://github.com/user-attachments/assets/07d96b41-c1a4-4dfa-8c1f-776efee35571)

这里写上解释，可以告诉别人这个查询是干什么的。

**但是如果creat 了view，就不能再用order by语句了，需要删除**。

![image](https://github.com/user-attachments/assets/c2ecf0b7-5a91-438f-a8bc-297a0625c55d)

`CREATE VIEW vwOrderALL`
`AS`
`--Combined summary of sales and promo from both Internet Sales and Reseller Sales in 2012 and 2013.`

`SELECT `
    `-- sALES AND PROMO SUMMARY FROM INTERNET SALES`
    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `fs.OrderDate AS OrderDate,`
    `fs.SalesAmount AS SalesAmount,`
    `fs.TaxAmt AS TaxAmount,`
    `fs.Freight AS FreightAmount,`
    `fs.OrderQuantity AS Quantity,`

    `dp.EnglishProductName AS ProductName,`
    `dp.Status AS [Status],`

    `dpsc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dpc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dst.SalesTerritoryCountry AS Country,`
    `dst.SalesTerritoryRegion AS Region,`

    `dpr.EnglishPromotionName AS PromotionName,`
    `dpr.EnglishPromotionType AS PromotionType,`
    `dpr.EnglishPromotionCategory AS PromotionCategory,`

    `dcy.CurrencyName AS Currency,`

    `'web' AS Source`


`FROM FactInternetSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs.SalesTerritoryKey = dst.SalesTerritoryKey`
    `INNER JOIN DimPromotion AS dpr `
    `ON fs.PromotionKey = dpr.PromotionKey`
    `INNER JOIN DimCurrency AS dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`

`WHERE YEAR(OrderDate) IN (2012,2013)`




`UNION`



`SELECT `
`-- SALES AND PROMO SUMMARY FROM RESELLER SALES`
    `fs.SalesOrderNumber AS InvoiceNumber,`
    `fs.SalesOrderLineNumber AS InvoiceLineNumber,`
    `fs.OrderDate AS OrderDate,`
    `fs.SalesAmount AS SalesAmount,`
    `fs.TaxAmt AS TaxAmount,`
    `fs.Freight AS FreightAmount,`
    `fs.OrderQuantity AS Quantity,`

    `dp.EnglishProductName AS ProductName,`
    `dp.Status AS [Status],`
    `dpsc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dpc.EnglishProductSubcategoryName AS ProductSubCategory,`

    `dst.SalesTerritoryCountry AS Country,`
    `dst.SalesTerritoryRegion AS Region,`

    `dpr.EnglishPromotionName AS PromotionName,`
    `dpr.EnglishPromotionType AS PromotionType,`
    `dpr.EnglishPromotionCategory AS PromotionCategory,`

    `dcy.CurrencyName AS Currency,`

    `dr.ResellerName AS Source`
`--from above, we can see we have more column than we did in the first, and we said in order to use the UNION we need the same number, so what we need to do is to make the first query also has a column named Source`


`FROM FactResellerSales AS fs`
    `INNER JOIN DimProduct AS dp `
    `ON fs.ProductKey = dp.ProductKey`
    `INNER JOIN DimProductSubcategory AS dpsc `
    `ON dp.ProductSubcategoryKey = dpsc.ProductSubcategoryKey`
    `INNER JOIN DimProductSubcategory AS dpc `
    `ON dpsc.ProductCategoryKey= dpc.ProductCategoryKey`
    `INNER JOIN DimSalesTerritory AS dst `
    `ON fs.SalesTerritoryKey = dst.SalesTerritoryKey`
    `INNER JOIN DimPromotion AS dpr `
    `ON fs.PromotionKey = dpr.PromotionKey`
    `INNER JOIN DimCurrency AS dcy`
    `ON fs.CurrencyKey = dcy.CurrencyKey`
    `INNER JOIN DimReseller AS dr `
    `ON fs.ResellerKey = dr.ResellerKey`

`WHERE YEAR(OrderDate) IN (2012,2013)`

`--need to delete the below if you create view:`
`--ORDER BY OrderDate DESC`

`GO`

创建view的好处是，可以在新的query里查询已经创建好的内容，直接进行查询：

![image](https://github.com/user-attachments/assets/6bfb39a2-59e6-4a17-a997-e19666f6152f)

总结：views allow us to save important queries directly in the database.Bear in mind that you shouldn't be trying to create a new view for every piece of analysis that you are doing. It is important that we aim for one version of the truth, and so having a small number of centralized views that help feed all of our analysis is going to help us do that. 

## Creating Dynamic Results Using Subqueries

例子:choose the data from the most recent date in the database,

![image](https://github.com/user-attachments/assets/08e773d9-2705-4cb6-a30f-395c4be1646e)

`SELECT`
  `InvoiceNumber,`
  `InvoiceLineNumber,`
  `OrderDate,`
  `SalesAmount,`
  `ProductName,`
  `ProductSubCategory`

`FROM vwOrdersAll`

`WHERE OrderDate = (SELECT MAX(OrderDate) FROM vwOrdersAll)`

![image](https://github.com/user-attachments/assets/5c2a96b3-5de3-4027-acf8-ae25aa630a9e)

### 练习

![image](https://github.com/user-attachments/assets/0c7c1d0b-1d8f-41bf-86fa-32dd5a258775)

![image](https://github.com/user-attachments/assets/e4d799cd-4728-4f81-b460-a9b9e47f9cf1)

![image](https://github.com/user-attachments/assets/366997b3-208f-43ee-a6ff-7b83279a4124)

![image](https://github.com/user-attachments/assets/bfb1cc8a-e0e0-423e-af87-bf9d67758c33)

# Advanced Functions and Queries

### Connecting to SQL Server from Power BI

![image](https://github.com/user-attachments/assets/2863df16-8ece-475f-85c9-88b3e36e6c67)

![image](https://github.com/user-attachments/assets/ae8ff0c9-364c-434b-8212-ec870b581f5f)

![image](https://github.com/user-attachments/assets/4f6cf4f3-fbd6-410e-aa5f-0f563d16cbf4)

![image](https://github.com/user-attachments/assets/5304c587-963f-49f9-b163-3fbf4af61168)

### Connecting to SQL from Tableau

![image](https://github.com/user-attachments/assets/3bbdf54d-ef4c-45ed-a99f-64f57ec234c1)

![image](https://github.com/user-attachments/assets/5fa714de-1cf2-4ead-bc7e-d7d8971bdc02)

![image](https://github.com/user-attachments/assets/481aaa3f-3892-47d7-8275-61c53d5a4ec0)

![image](https://github.com/user-attachments/assets/24b5b9c4-a827-47b1-8f07-5fea3e838dfb)

### Connecting to SQL Server from Excel

![image](https://github.com/user-attachments/assets/3df9fc9e-e976-4fa0-88b8-66eeff5254d8)

![image](https://github.com/user-attachments/assets/0e9634ab-9a35-44a6-b093-719e3f8d08fa)

![image](https://github.com/user-attachments/assets/6de2386e-a36b-4f44-88cd-56075cb2c297)

![image](https://github.com/user-attachments/assets/7a1e3c02-1153-4725-9619-ccb10ccd3465)

![image](https://github.com/user-attachments/assets/f12753f2-ba3e-476f-8f0e-57ec6dd84328)

### Using CUBE to Return Subtotals and Totals

如果不适用CUBE，那么返回的查询结果是并没有根据地区来做sum的，

![image](https://github.com/user-attachments/assets/a7cedae5-e1fa-44ac-8feb-35c7877a47e3)

因此用CUBE，来分别做sum

![image](https://github.com/user-attachments/assets/39e516e2-03b4-4cb5-a484-3d50a7572a8b)

### Using ROLLUP to Return Subtotals and Totals

如果碰到带有次层级的数据，那么就需要用ROLLUP，否则就会有重复的数据或者sub total计算出来的数据。

![image](https://github.com/user-attachments/assets/98b36ae4-d8c9-4893-8c56-ff29de8d70ab)

### Common Scenario Percent of total

案例：计算每个零售商的销售额占比总销售额是多少

1.查询每个销售商的销售额是多少

![image](https://github.com/user-attachments/assets/5d7812d1-7495-43f0-a129-38113c27d406)

2.计算总的销售额

![image](https://github.com/user-attachments/assets/3f1be14d-a656-440d-8613-ade32af433f3)

3.计算占比

![image](https://github.com/user-attachments/assets/fb024f41-da34-45f9-9c05-a289273697db)

### Introducing the Finance Schema

![image](https://github.com/user-attachments/assets/d88291c5-08e9-4361-8af8-a3d8c7a3b882)

步骤：

![image](https://github.com/user-attachments/assets/d180fe60-6eec-4609-922a-e68977b47133)

练习：

![image](https://github.com/user-attachments/assets/7e180df8-ee94-42ba-97f2-78b121339562)

![image](https://github.com/user-attachments/assets/df7013d8-ba3c-45ce-80bf-a2ff39a85b86)

2.

![image](https://github.com/user-attachments/assets/c603203a-061d-463f-9f86-e0d889825bea)

步骤：
（1）Return just the account description and the amount from each row in the fact table.

![image](https://github.com/user-attachments/assets/adebfa09-5c4b-4303-96a2-1812ee6a87ba)

(2)need to join the organization dimension table.

![image](https://github.com/user-attachments/assets/63d2f7d8-db3b-4bc0-8d5e-372a88d4d67c)

![image](https://github.com/user-attachments/assets/6cc67a9e-4b3a-46bb-a976-cbf8e3d0c4ad)

然后开始计算总数和占比

![image](https://github.com/user-attachments/assets/b7509de9-33e7-4cad-a856-d948b792c80b)

![image](https://github.com/user-attachments/assets/5e1340ba-fa37-40d9-b2cc-2898990a1db5)







