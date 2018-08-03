# 函数
## 函数的定义与使用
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
## print函数
注意：print函数打印完毕后默认换行。
## 查找函数帮助文档
`help(print)`

