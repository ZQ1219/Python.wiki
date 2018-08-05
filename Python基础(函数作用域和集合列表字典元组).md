# 函数作用域
## 变量作用域
**变量有作用域范围限制**  
分类：按照作用域分类  
1、全局(global):在函数外部定义  
2、局部(local)：在函数内部定义

**LEGB原则：**  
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
