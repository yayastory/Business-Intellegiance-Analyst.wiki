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








