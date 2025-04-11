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

we can just update our exist index and match formula this time to make sure both the rows and the columns are dynamic and can respond to different values in our column header.

# Conditional formulas
## The file link:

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






