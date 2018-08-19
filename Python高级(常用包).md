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


```
