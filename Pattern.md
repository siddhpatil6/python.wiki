Example 1 👍 
```
for i in range(4) :

    for j in range(4) :
        print("# " ,end="")

    print()
```
Output

```
# # # # 
# # # # 
# # # # 
# # # # 
```

Example 2 👍 
```
for i in range(4) :

    for j in range(i+1) :
        print("# " ,end="")

    print()
```

Output

```
# 
# # 
# # # 
# # # # 
```

Example 3:

```
for i in range(4) :

    for j in range(4-i) :
        print("# " ,end="")

    print()
```

Output 👍 

```
# # # # 
# # # 
# # 
# 
```

