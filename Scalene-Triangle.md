
t = int(input())

for  i in range (t):

    a,b,c = map(int,input().split())

    if (a!=b) and (b!=c) and (c!=a):

        print("yes")

    else:


        print("no")

    