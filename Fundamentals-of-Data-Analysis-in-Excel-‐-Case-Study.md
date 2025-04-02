# Lookingup data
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

Lookup data task 3：'Use VLOOKUP() with HLOOKUP() to populate the third column of the Dynamic - Source Table




