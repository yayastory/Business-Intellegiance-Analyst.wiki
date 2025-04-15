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



