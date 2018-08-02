# 三大结构
## 一、分支
### 1、if语句
if　条件表达式：  
　　语句1  
　　语句2  
　　语句3  

注意：表达式后面的冒号不能少！  
```python
 age=17  
 if age<18:  
    print("不行。")
```  
### 2、if...else...语句  
if　条件表达式：  
　　语句1  
　　语句2  
else：  
　　语句1  
　　语句2  
```python
#input的作用
#1、在屏幕上输出括号内的字符串
#2、接受用户输入的内容并返回到程序
#3、input返回的内容一定是字符串类型
gender=input("请输入性别：")
print("你输入的性别是：{0}".format(gender))

if gender=="man":
   print("先生您好!")
else:
   print("女士您好!")
```
### 3、多路分支语句
if　条件表达式：  
　　语句1  
　　语句2  
elif　条件表达式：  
　　语句1  
　　语句2  
elif　条件表达式:  
　　语句1  
　　语句2  
else:  
　　语句1
### 4、if语句其它
Python没有switch语句!
## 二、顺序

## 三、循环
### 1、for循环
for　变量　in　序列：  
　　语句1  
　　语句2  

**列表就是一列数字或者其它值，一般用中括号表示**    
例如：['zzt','zq','zlx']
```python
for name in ['zzt','zq','zlx']:
    print(name)
```
**range介绍：生成一个数字序列，具体范围可以设定**
```python
#range练习
#打印从1-10的数字
#注意：一般在python中，如果由表示数字范围的两个数，一般是包含左边的数，不包含右边的数字
#randint是特例，它左右都包含
for i in range(1,11):
    print(i)
```
**for-else语句**  
当for循环结束的时候，会执行else语句  
```python
for name in ['XM','XL','XG']:
    if(name=="XM"):
        print("你是小明!")
    else:
        print("你不是小明!")
else:
    print("我和小明是好朋友!")
```
### 2、while循环
#### while语法：
while　条件表达式:  
　　　　语句块  
```python
#本钱有10万，年利率为0.067，多少年能赚到20万
money=100000
year=0
while money<200000:
      money*=(1+0.067)
      year+=1
      print("第{0}年，赚到了{1}元！".format(year,money))
```
**while-else语句：**  
当while循环结束的时候，会执行else语句 
### 3、循环之break，continue，pass
break：无条件结束整个循环。  
continue：无条件结束本次循环，重新进入下一轮。  
pass：表示略过。  
**注意：在Python中，如果循环变量名称不重要，可以用下划线(_)代替**  
```python
#pass例子，一般用于占位
#pass没有跳跃功能，pass后面的代码依然会执行
for _ in range(1,11):
    pass
```


