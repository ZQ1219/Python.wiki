# 列表list
## 内置数据结构之list(变量类型)
一组有顺序的数据的组合  
```python
#创建列表的方法如下：
L1 = []
L2 = [100]
L3 = list()
```

列表常用操作：  
1、访问  
(1)使用下标操作  
(2)列表的位置从0开始  

2、分片操作  
(1)对列表进行任意一段的截取  
(2)L[:]  
```python
L=[1,2,3,4,5,6]
#分片操作
#注意截取的范围：包含左边的下标值，不包含右边的下标值
#下标值可以为空，如果不写，左下标默认为0；右下标默认为最后一个数据位置
print(L[:])
print(L[:4])
print(L[2:])

#分片可以控制增长幅度，默认增长幅度为1
print(L[1:5:2])#此时增长幅度为2，隔一个打印一个

#下标可以超出范围，超出后不再考虑多余下标内容
print(L[1:15])

#下标值，增长幅度可以为负数
#为负数，表明顺序是从右往左
#规定：列表最后一个数字的下标是-1
#正常情况，分片左边的值一定小于右边的值
print(L[-4:-2]) 

#如果分片一定左边值比右边大，则步长参数要使用负数
#这为list直接正反颠倒提供了一种思路
print(L[-2:-4:-1])
```
**分片操作时生成一个新的list**  
内置函数id，负责显示一个变量或者数据的唯一确定编号
```python
#id函数
a = 100
c = a
print(id(a))
print(id(c))
a = 200
print(a)
print(c)
```  
3、删除操作
```python
a = [1,2,3,4,5]
del a[2] #将3删除，对原有的list进行操作
print(a)
```  
4、使用加号操作list
```python
#使用加号连接两个列表
a = [1,2,3]
b = [4,5,6]
c = a + b
print(c)
```
5、使用乘号操作list  
列表直接跟一个整数相乘，相当于把n个列表接在一起  

6、列表的遍历  
for    
while  

7、双层列表循环  
```python
#a为嵌套列表，也叫双层列表
#k,v,w的个数要与解包出来的变量的个数一直
a = [ ["one",1],["two",2],["three",3] ]
for k,v in a:
    print(k,"---",v)
```

8、列表内涵  
```python
#将a列表的每个数都乘10，构成b列表
a = [1,2,3,4,5]
b = [i*10 for i in a]
print(b)

#过滤原来list中的内容并放入新列表
#比如原有列表a，需要把a中的偶数生成新的列表b
a = [x for x in range[1,35]]
b = [m for m in a if m % 2 ==0]
print(b)

#列表生成可以嵌套,也可以使用条件表达式
a = [x for x in range[1,4]]
b = [x for x in range[100,400] if x % 100 ==0]
c = [m+n for m in a for n in b]
print(c)
```

9、列表的常用函数  
```python
# len:求列表的长度
# max:求列表中的最大值
# min:求列表中的最小值

# list:将其它格式的数据转换成列表
s = "l love you"
print(list(s))

# append 插入一个内容，在末尾追加
# insert 在指定位置插入，插入位置是index前面
a = [i for i in range(1,5)]
a.append(100)
a.insert(3,666)

# pop 把最后一个元素取出
print(a.pop())

# remove 在列表中删除指定的值的元素
a.remove(666)

# clear 清空列表里的数据
a.clear()

# reverse 翻转列表内容
a.reverse()

# extend 扩展列表，把一个直接拼接到另一个列表后面
a.extend(b)

# count 查找列表中指定值的元素的个数
a = [1,1,2,3,4]
a.count(1)

# copy 拷贝，浅拷贝
#list类型，简单赋值操作，是传地址
a = [1,2,3,4]
b = a
#为了解决以上问题，list赋值采用copy函数
#此时a和b的地址不一样
b = a.copy()

# 深拷贝和浅拷贝的区别
# 浅拷贝只拷贝一层，对于嵌套列表，列表内部的列表的地址一致
# copy函数只拷贝一层内容
# 深拷贝需要特定的工具
a = [1,2,3,[10,20,30]]
b = a.copy()
print(id(a))
print(id(b))
print(id(a[3]))
print(id(b[3]))
a[3][2] = 666
print(a)
print(b) 
```