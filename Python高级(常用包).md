# 常用模块
-calendar  
-time  
-datetime  
-timeit  
-os  
-shutil  
-zip  
-math  
-string  
上述所有模块使用前都需要导入模块，string是特例  
## calendar
跟日历相关的模块  
```python
# calendar:获取一年的日历字符串  
# 参数
# w = 每个日期之间的间隔字符数
# l = 每周所占用的行数  
# c = 每个月之间的间隔字符数
cal = calendar.calendar(2018)
print(cal)


cal = calendar.calendar(2017, l=0, c=5)


# isleap:判断某一年是否是闰年
calendar.isleap(2000)
#isleaps:获取指定年份之间的闰年的个数
calendar.isleaps(2001, 2018)


# month():获取某个月的日历字符串
# 格式：calendar.minth(年，月)
# 回值：月日历的字符串
m3 = calendar.month(2018, 3)


# monthrange():获取一个月的周几开始，天数
# 格式：calendar.monthrange(年，月)
# 回值：元组(周几开始，总天数)
t = calendar.monthrange(2017, 3)
```

## time模块
### 时间戳
　　-一个时间表示，表示不同语言，可以是整数或者浮点数  
　　-是从1970年1月1日0时0分0秒到现在经历的秒数  
```python
# 需要单独导入
import time

# 时间模块的属性
# timezone：当前时区和UTC时间相差的秒数，东八区的是-28800
# daylight：测试当前是否是夏令时时间状态，0代表是

# 得到时间戳
time.time()

# localtime:得到当前时间的时间结构
# astime()：返回元组的正常字符串化后的时间格式
t = time.localtime()
tt = time.asctime(t)

# ctime:获取字符串化的当前时间
t = time.ctime()

```

## datetime模块
-datetimer提供日期和时间的运算和表示  
```python
# datetime常见属性
# datetime.date:一个理想的日期，提供year，month，day属性
print(datetime.date(2018, 8, 19))


# timeit-时间测量工具
# 测量程序运行时间间隔
def p():
　　time.sleep(3.6)
t1 = time.time()
p()
print(time.time() - t1)

```
## os模块
与操作系统相关，主要是文件操作  
与系统相关的操作，主要包含在三个模块里  
　　-os ，操作系统目录相关  
　　-os.path，系统路径相关操作  
　　-shutil，高级文件操作，目录树的操作，文件复制，删除，移动  
路径：  
　　-绝对路径：总是从目录上开始  
　　-相对路径：基本以当前环境为开始的一个相对的地方  
```
python
# getcwd 获取当前的工作目录
# 格式：os.getcwd()
# 返回值:当前工作目录的字符串
mydir = os.getcwd()
print(mydir)


# chdir() 改变当前的工作目录
# 格式：os.chdir(路径)
# 返回值：无
os.chdir('/home/tlxy')  //linux下的
print(os.getcwd())


# listdir() 获取一个目录中所有子目录和文件的名称列表
# 格式：os.listdir(路径)
# 返回值：所有子目录和文件名称的列表
print(os.listdir())


# makedirs() 递归创建文件夹
# 格式：os.makedirs(递归路径)
# 返回值：无
rst = os.makedirs("ZQ")
```

## os.path模块
```
python
# abspath() 将路径转化为绝对路径
# 格式：os.path.abspath('路径')
# 返回值：路径的绝对路径形式
absp = op.abspath(".")


# join()将多个路径拼合成一个路径
# 格式：os.path.join(路径1，路径2...)
# 返回值：组合之后的新路径字符串
bd = "/home/ZQ"
fn = "ZZT"
p = op.join(bd,fn)
```


## shutil模块
```
python
# copy() 复制文件的同时，可以给文件重命名
# 返回值：返回目标路径
rst = shutil.copy("/home/ZQ/ZZT","/home/ZLX/ZT")

```