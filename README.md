# program-5c
# 🧪 C Programming Lab
## 📘 Experiment No: 5c
### 🔹
**Date:** 27/3/2026  
**Name:** AKshara.k 
**Register No:** 25003090 

---

## 🎯 AIM
To write a C program to find the sum of opposite diagonal elements of a given matrix.
---

## 🧠 ALGORITHM
1.Get a matrix as an input from the user.
2.Find the sum of diagonal elements using for loop anf if else statements.
3.print the result using printf() function.
---

## 💻 PROGRAM
```
#include <stdio.h>

int main()
{
    int n1,n2;
    scanf("%d %d",&n1,&n2);
    int mat[n1][n2];
    for(int i=0;i<n1;i++)
    {
        for(int j=0;j<n2;j++)
        {
            scanf("%d",&mat[i][j]);
        }
    }
    int sum=0;
    for(int i=0;i<n1;i++)
    {
        for(int j=0;j<=n2;j++)
        {
            if(i+j==2){
            printf("%d ",mat[i][j]);
            sum+=mat[i][j];}
        }printf("\n");
    }printf("The Sum of Opposite Diagonal Elements of a Matrix =  %d",sum);  
    return 0;
}

```

## 🖼️ OUTPUT SCREENSHOT

<img width="829" height="206" alt="image" src="https://github.com/user-attachments/assets/a929c5cd-012d-4cf2-9ec6-00a13cff7da6" />


---

## ✅ RESULT
Thus the C program to find the sum of opposite diagonal elements of a given matrix is executed successfully.
