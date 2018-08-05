# 变量作用域
**变量有作用域范围限制**  
分类：按照作用域分类  
1、全局(global):在函数外部定义  
2、局部(local)：在函数内部定义

**LEGB原则：**  
L:(local) 局部作用域  
E:(Enclosing function local) 外部嵌套函数作用域  
G:(Global module) 函数定义所在模块作用域  
B:(Buildin) python内置模块的作用域

# 提升局部变量位全局变量
使用global
```python
def fun():
    global b
    b = 100
print(b)
```
# globals,locals函数
可以使用globals和locals显示出局部变量和全局变量