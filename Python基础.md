# Python基础
## 一、字符串
### 1、转义字符
(1)`\'='`

(2)`\\=\`

(3)Windows下\n为换行；Linux下\r\n为换行

### 2、格式化
把字符串按照一定格式打印或者填充：利用百分号(%)；利用format函数
#### 利用百分号
    %d：此处放入一个整数
    %s：此处放入一个字符串
    `print("I love %s"%"you")`
    `print("I am %s,i am %d years old!"%("ZZT",21))`
#### 利用format函数格式化字符串
    `s="Yes,i am {1} years old.I am {0}.I am {1} years old.".format("ZZT",21)`
    `print(s)`
### 3、内建函数

## 二、None
表示什么都没有<br> 
如果函数没有返回值，可以返回None<br> 
用来占位置<br> 
用来接触变量绑定<br> 