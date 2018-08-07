# 字典-dict
定义：字典是一种组合数据，没有顺序，数据以键值对形式出现  
## 一、字典的创建
```python
# 字典的创建
d = {}
d = dict()
# 创建有值的字典，每一组数据用冒号隔开，每一对键值对用逗号隔开
d = {"one":1,"two":2,"three":3}
print(d)
d = dict({"one":1,"two":2,"three":3})
d = dict(one=1, two=2, three=3)
d = dict([("one",1),("two",2),("three",3)])
```
## 二、字典的特征
1、字典是序列类型，但是是无序序列，所以没有分片和索引  
2、字典中的数据每个都由键值对组成  
　　　(1)key：必须是可哈希的值，比如int，string，float，tuple，但是list，set，dict不行
　　　(2)value：任何值
## 三、字典的常见操作
```python
# 访问数据
d = {"one":1,"two":2,"three":3}
# 中括号内是键
print(d["one"])

# 改变某个键的值
d["one"]="who"

# 删除某个键值对
del d["one"]

# 成员检测
# 成员检测的是key的内容，不是value，也不是k-v

# 字典遍历
# 使用for循环，直接按key值访问
d = {"one":1,"two":2,"three":3}
for k in d:
　　print(k, d[k])
for k in d.keys():
　　print(k, d[k])
#只访问字典的值
for k in d.values():
　　print(v)


```