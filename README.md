num=int(input("enter the range:"))
for n in range(1,num):
for i in range(2,n):
if(n%i==0):
break

else:
print(n)
Output:
enter the range:6
3
5
5
5
