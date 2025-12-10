# Python-24
.Write a Python program to print the following pattern.
A.n=int(input("Enter the limit:"))
for i in range(1,n+1):
    for j in range(1,i+1):
        print("*",end='')
    print("")

Output

Enter the limit:5
*
**
***
****
*****

B.n=int(input("Enter the limit:"))
for i in range(1,n+1)
     for k in range(n-i,0,-1):
          print(' ',end='')
     for j in range(1,i+1):
          print('*',end='')
     print("")



Output
Enter the limit:7
      *
     **
    ***
   ****
  *****
 ******
*******
C.s=input("Enter the string:")
n=len(s)
for i in range(0,n):
    for j in range(0,i):
        print(s[j],end='')
    print("")

Output
Enter the string:apple

a
ap
app
appl
