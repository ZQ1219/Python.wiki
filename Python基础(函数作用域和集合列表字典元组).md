# 函数作用域以及集合列表字典元组
## 变量作用域
**变量有作用域范围限制**  
分类：按照作用域分类  
1、全局(global):在函数外部定义  
2、局部(local)：在函数内部定义

**变量访问的搜索顺序(LEGB原则)：**  
L:(local) 局部作用域  
E:(Enclosing function local) 外部嵌套函数作用域  
G:(Global module) 函数定义所在模块作用域  
B:(Buildin) python内置模块的作用域

## 提升局部变量位全局变量
使用global
```python
def fun():
    global b
    b = 100
print(b)
```
## globals,locals函数
可以使用globals和locals显示出局部变量和全局变量
```python
#globals和locals就是内建函数
a = 1
b = 2
def fun(c,d):
    e = 111
    print("Locals={0}".format(locals()))
    print("Global={0}".format(globals()))
fun(100,200)
```

## eval函数和exec函数
1、eval函数：把一个字符串当成一个表达式来执行，并且返回结果  
2、exec函数：把一个字符串当成一个表达式来执行，但是不返回结果  
```python
x = 100
y = 200
z = x+y
z1 = eval("x+y")
z2 = exec("print('x+y:',x+y)")
print(z1) #返回结果 
print(z2) #结果为None
```  
## 递归函数
1、python对递归深度有限制，超过限制会报错，大概为1965  
2、写递归的时候一定注意结束条件  
3、递归的资源消耗大  

## 内置数据结构(变量类型)
### List(列表)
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
