# 函数
## 一、函数的定义与使用
·代码的一种组织形式  
·一个函数一般完成一项特定的功能  
```Python
#1.def关键字，后跟一个空格
#2.函数名，自己定义，起名需要遵循命名规则，大驼峰命名只给类用
#3.后面的括号和冒号不能省，括号内为参数
#4.函数内所有代码缩进
#5.函数执行到return语句后就结束了
def hello(person):
    print("{0},你在做什么？".format(person))
    return "{0}没有回答我！".format(person)

#函数的调用
#直接函数名后带括号
p="小明"
str=hello(p)
print(str)

#默认参数
#形参带有默认值
def reg(name,age,gender="male")

```
## 二、print函数
注意：print函数打印完毕后默认换行。
## 三、查找函数帮助文档
`help(print)`
## 四、函数的类别
1、普通参数  
2、默认参数  
3、关键字参数  
4、收集参数  
**关键字参数**
```python
#关键字参数
def stu(name="No name"，age=0，addr="No addr"):
    print("I am a stydent!")
    print("我叫{0}，我今年{1}岁，我住在{2}".format(name,age,addr))
#函数的调用
#好处：能够避免传参时的变量位置错误导致问题
n = "zhangzhengtong"
a = 18
addr = "西安电子科技大学"
stu(age=a, name=n, addr=addr)
```
**收集参数**
```python
#收集参数
#把没有位置，不能和定义时的参数位置想对应的参数，放入到一个特定的数据结构中
def stu(*args):
    print("我自我介绍一下自己：")
    for item in args:
        print(item)
#函数的调用
stu("zhangqi", 21, "xian", "single")
```
**收集参数之关键字参数**
```python
#把关键字参数按字典格式存入收集参数
def stu(**kwargs)：
    print("大家好，我自我介绍一下：")
    for k,v in kwargs.items():
        print(k,"---",v)
#函数的调用
stu(name="zzt", age=21, love="zq")

```