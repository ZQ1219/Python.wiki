# OOP
## 一、面向对象概述
类：抽象名词，代表一个集合，共性的事物  
对象：具象的事物单个个体  

## 1、类的内容  
　(1)属性：表明事物的特征  
　(2)成员方法：表明事物功能或动作  
## 2、类的基本实现  
　(1)类的命名：  
　　·遵守变量名的规范  
　　·大驼峰(由一个或者多个单词构成，每个单词首字母大写，单词和单词直接相连)  
　　·尽量避开和系统命名相似的命名  
　(1)类的声明：  
　　·必须使用class关键字  
　　·成员属性定义可以直接使用变量赋值，如果没有值，需要使用None
```python
class Student():
   name = None
   age = 18
   course = "Python"
   # 需要注意
   # 系统默认有一个self参数
   def doHomework(self):
       print("我在做作业。")
       return None
mingyue = Student()

#可以通过如下方法查看某个类的所有成员，左右两边是两个下划线
Student.__dict__
```
## 3、类和对象的成员分析  
(1)类和对象都可以存储成员，成员可以归类所有，也可以归对象所有  
(2)类存储成员时使用的是与类关联的一个对象  
(3)独享存储成员是存储在当前对象中  
(4)对象访问一个成员时，如果对象中没有该成员，尝试访问类中的同名成员；如果对象中有此成员，一定使用对象中的成员  
(5)创建对象的时候，类中的成员不会放入对象当中，而是得到一个空对象，没有成员  
(6)通过对象对类中成员重新赋值或者通过对对象添加成员时，对应成员会保存在对象中，而不会修改类成员  

## 4、关于self  
(1)self在对象的方法中表示当前对象本身，如果通过对象调用方法，，那么该对象会自动传入到当前的第一个参数中  
注意：self不是关键字，可以改成别的变量名  
(2)方法中有self形参的方法成为非绑定类的方法，可以通过对象访问；没有self的是绑定类的方法，只能通过类访问  
(3)使用类访问绑定类的方法时，如果类方法中需要访问当前类的成员，可以通过__class__成员名来访问  
```python
class Teacher():
     name = "ZZT"
     age = 21
     def say(self):
         self.name = "ZQ"
         self.age = 20
         print("My name is {0}".format(self.name))
         print("My age is {0}".format(self.age))
     def sayAgain():
# 调用类的成员变量使用__class__
         print(__class__.name)
         print(__class__.age)
         print("Hello my dear!")
t = Teacher()
# 此时。系统会默认把a作为第一个参数传入函数
t.say()
# 此时，self被a替换
Teacher.say(t)
# 调用绑定类函数使用类名
Teacher.sayAgain()
# 同样可以把A作为参数传入
A.say(A)
```

## 5、面向对象的三大特性  
(1)封装    
封装就是对对象的成员进行访问限制  
封装的三个级别：  
公开：public  
　　　公开的封装实际对成员没有任何操作，任何地方都可以封装  
受保护的：protected  
　　　受保护的封装是将对象成员进行一定级别的封装，然后，在类中或者子类中都可以进行访问，但是在外部不可以  
　　　封装方法：在成员名称前添加一个下划线即可  
私有的：private  
　　　私有成员是最高级别的封装，只能在当前类或对象中访问  
　　　在成员名前面添加两个下划线即可：__age  
　　　python的私有不是真正的私有，是一种称为name manngling的改名策略，可以使用对　象._classname_attributename访问
注意：public，protected，private都不是关键字  
(2)继承  
继承就是一个类可以获得另外一个类中的成员属性和成员方法  
作用：减少代码，增加代码的复用功能，同时可以设置类与类之间的关系  

继承与被继承的概念：  
　　　被继承的类叫父类，基类，超类  
　　　用于继承的类叫子类，派生类  

继承的语法：  
```python
# 在python中，任何类都有一个共同的父类object
class Person():
     name = "Noname"
     age = 0
     def sleep(self):
         print("Sleeping....")
# 父类写在括号里
class Teacher(Person):
     def make_test(self):
         print("Testing....")
```

继承的特征：  
　　　所有的类都继承object类  
　　　子类一旦继承父类，则可以使用父类中除私有成员外的所有内容  
　　　子类继承父类后并没有将父类成员完全复制到子类中，而是用过引用关系访问调用  
　　　子类可以定义独有的属性和方法  
　　　子类中定义的成员和父类成员如果相同，则优先使用子类成员  
　　　子类如果想扩充父类的方法，可以在定义新方法的同时访问父类成员来进行代码重用，可以使用　父类名.父类成员　的格式来调用父类成员，也可以使用super().父类成员的格式来调用  
　　　继承变量函数的查找顺序问题：
　　　　　　优先查找自己的变量；没有则查找父类；
构造函数：  
　　　在类进行实例化之前进行调用  
　　　如果定义了构造函数，则实例化时使用构造函数，不查找父类构造函数  
　　　如果子类没有定义，父类的构造函数带参数，则构造对象时的参数应该按父类参数构造  
```python
class A():
     def __init__(self):
         print("A")
class B(A):
     def __init__(self,name):
         print("B")
         print(name)
# 如果子类想扩展父类的构造函数，有两种方法实现
# 1、通过父类名调用
class C(B):
     def __init__(self,name):
         # 首先调用父类的构造函数
         B.__init__(self,name)
         # 其次再增加自己的功能
         print("这是C中附加的功能")

# 2、使用super调用
class C(B):
     def __init__(self,name):
         # 首先调用父类的构造函数
         super(C,self).__init__(name)
         # 其次再增加自己的功能
         print("这是C中附加的功能")

```
super  
　　　super不是关键字，而是一个类  
　　　super的作用是获取MRO列表中的第一个类  
　　　super与父类之间没有任何实质性的关系，但通过super可以调用到父类  
```python
class Person():
     name = "Noname"
     age = 0
     __score = 0   #考试成绩是private类型
     _petname = "sec"   #小名是protected类型，子类可以使用，不能公用
     def sleep(self):
         print("Sleeping....")
     def work(self):
         print("Working....")

class Teacher(Person):
     teacher_id = "123"
     def make_test(self):
         print("Testing....")
     def work(self):
         # 扩充父类的功能，只需要调用父类相应的函数
         Person.work(self)
         # 扩充父类的另一种方法
         # super代表得到父类
         super().work()
         self.make_test()

t = Teacher()
t.work()
print(t.name)
```
单继承和多继承：  
```python
class Fish():
      def __init__(self,name):
          self.name = name
      def swim(self):
          print("I am swiming....")

class Person():
      def __init__(self,name):
          self.name = name
      def work(self):
          print("I am working....")
class SuperMan(Person,Fish):
      def __init__(self,name):
          self.name = name
s = SuperMan("ZZT")
s.fly()
```
菱形继承问题：  
　　多个子类继承于同一个父类，这些子类又被同一个类继承，于是继承关系形成了一个菱形  
　　关于多继承的MRO  
　　　　MRO就是多继承中，用于保存继承顺序的一个列表  
　　MRO列表的计算原则：  
　　　　子类永远在父类前面  
　　　　如果多个父类，则根据继承语法中括号内类的书写顺序存放  
　　　　如果多个类继承了同一个父类：孙子类中只会选取继承语法括号中第一个父类的父类  
(3)多态  
定义：多态就是同一个对象在不同情况下有不同的状态出现  
多态不是语法，而是一种设计思想   
多态性：一种调用方式，不同的执行效果  
多态：同一事物的多种形态，动物分为人类，狗类，猪类  

(4)Mixin设计模式  
主要采用多继承方式对类的功能进行扩展  
　　使用Mixin实现多继承的时候非常小心  
　　　　首先他必须表示某一单一功能，而不是某个物品  
　　　　职责必须单一，如果有多个功能，则写多个Mixin  
　　　　Mixin不能依赖于子类的实现  
　　　　子类即使没有继承这个Mixin类，也能照样工作，只是缺少了某个功能  
功能：  
　　使用Mixin可以在不对类进行任何修改的情况下，扩充功能  
　　可以方便的组织和维护不同功能组件的划分  
　　可以根据需要任意调整功能类的组合  
　　可以避免创建很多新的类，导致类的继承混乱  
```python
#Mixin案例
class TeacherMixin():
     def work():
         print("work")
class StudentMixin():
     def study():
         print("Study")
class TutorMixin(Person,TeacherMIxin,StudentMixin):
      pass
tt = TutorMixin()
print(TutorMixin.__mro__)
print(tt.__dict__)
print(TutorMixin.__dict__)
```
(5)相关函数  
issubclass：检测一个类是否是另一个类的子类    
isinstance：检测一个对象是否是一个类的实例  
hasattr：检测一个对象是否有成员XXX  
dir:获取对象的成员列表  
```python
# issubclass
class A():
     pass
class B():
     pass
class C():
     pass
print(issubclass(B,A))
print(issubclass(C,A))

# isinstance
class A():
      pass
a = A()
print(isinstance(a,A))

# hasattr
class A():
     name = "ZZT"
a = A()
print(hasattr(a,"name"))
print(hasattr(a,"age"))

```
## 6、类的成员描述符（属性）
类的成员描述符是为了在类中对类的成员属性进行相关操作而创建的一种方式  
　　get：获取属性的操作  
　　set：修改或添加属性操作  
　　delete：删除属性的操作  
三种方法：  
　　使用类实现描述器　　
　　使用属性修饰符  
　　使用property函数：property(fget, fset, fdel, doc)  
无论哪种修饰符都是为了对成员属性进行相应的控制  
　　类的方式：适合多个类中的多个属性共用一个描述符  
　　property：适合当前类中使用，可以控制一个类中多个属性  
　　属性修饰符：适合当前类中使用，控制一个类中的一个属性  
```python
class Student():
     def __init__(self, name, age):
         self.name = name
         self.age = age
         self.setName(name)
     def intro(self):
         print("Hai,my name is {0}".format(name))
     def setName(self,name):
         self.name = name.upper()
s1 = Student("LIU Ying",19)
s1.intro()
```

## 7、类的内置属性  
__dict__: 以字典的方式显示类的成员组成   
__doc__:获取类的文档信息  
__name__:获取类的名称，如果在模块中使用，获取模块的名称  
__bases__:获取某个类的所有父类，以元组的方式显示  

## 8、类的常用魔术方法  
魔术方法就是不需要认为调用的方法，基本是在特定的时刻自动触发  
魔术方法的统一特征：方法名被前后两个下划线包裹  
操作类：
　　__init__:构造函数  
　　__new__:对象实例化方法，此函数较特殊，不需要使用  
　　__call__:对象当函数的时候触发    
　　__str__:当对象被当做字符串使用的时候调用  
　　__repr__:返回字符串  
描述符相关：　　
　　__set__:  
　　__get__:  
　　__delet__:  
属性操作相关：  
　　__getattr__:访问一个不存在的属性时触发  
　　__setattr__:对成员属性进行设置的时候触发  
　　　　参数：
　　　　　　self用来获取当前对象  
　　　　　　被设置的属性名称，以字符串形式出现  
　　　　　　需要对属性名称设置的值  
　　　　作用：进行属性设置的时候进行验证或者修改  
　　　　注意：在该方法中不能对属性直接进行赋值操作，否则死循环  
运算分类相关魔法函数：  
　　__gt__:进行大于判断的时候触发的函数  
　　　　参数：  
　　　　　　self  
　　　　　　第二个参数是第二个对象  
　　　　　　返回值可以是任意值，推荐返回布尔值  

```python
# __call__举例
class A():
    def __init__(self,name = 0):
        print("哈哈，我被调用了")
    def __call__(self):
        print("我又一次被调用了")
a = A()
a()
```
```python
# __str__举例
class A():
    def __init__(self,name = 0):
        print("哈哈，我被调用了")
    def __call__(self):
        print("我又一次被调用了")
    def __str__(self):
        return "哈哈哈，我在这"
a = A()
print(a)
```
```python
# __getattr__举例
class A():
     name = "NoName"
     age = 18
     def __getattr__(self,name):
         print("没有找到该属性")
         print(name)
a = A()
print(a.name)
print(a.addr)
```
```python
# __setattr__举例
class Person():
     def __init__(self):
         pass
     def __setattr__(self, name, value):
         print("设置属性：{0}".format(name))
         # 下面的语句会导致死循环
         # self.name = value
         # 此种情况，为了避免死循环，规定统一调用父类魔法函数
         super().__setattr__(name, value)
p = Person()
print(p.__dict__)
p.age = 18
```

## 9、类和对象的三种方法  
实例方法：  
　　需要实例化对象才能使用的方法，使用过程中可能需要截至对象的其他对象的方法完成  
静态方法：
　　不需要实例化，通过类直接访问  
类方法：  
　　不需要实例化  
```python
class Person:
     # 实例方法
     def eat(self):
         print(self)
         print("Eating....")
     # 类方法
     # 类的第一个参数，一般命名为cls，区别与self
     def play(cls):
         print(cls)
         print("Playing....")
     # 静态方法
     # 不需要用第一个参数表示自身或者类
     def say():
         print("Saying....")

yueyue = Person()
# 实例方法
yueyue.eat()
# 类方法
Person.play()
# 静态方法
Person.say()
```
## 10、抽象类
抽象方法：没有具体实现内容的方法成为抽象方法  
抽象方法的主要意义是规范了子类的行为和接口  
抽象类的使用需要借助abc模块  
　　　　import abc  
抽象类：包含抽象方法的类叫抽象类，通常称为ABC类  
抽象类的使用：  
　　　抽象类可以包含抽象方法，也可以包含具体方法  
　　　抽象类中可以有方法也可以有属性  
　　　抽象类不能实例化  
　　　必须继承才可以使用，且继承的子类必须实现所有继承的抽象方法  
　　　假定子类没有实现所有继承的抽象方法，则子类也不能实例化  
　　　抽象类的主要作用是设定类的标准，以便于开发的时候具有统一的规范  

```python
# 抽象方法
class Animal():
     def sayHello(self):
         pass

class Dog(Animal):
      pass

class Person(Animal):
      pass

# 抽象类的实现
import abc

# 声明一个类并且指定当前类的元类
class Human(metaclass=abc.ABCMeta):

    #定义一个抽象的方法
    def smoking(self):
        pass

    #定义类抽象方法
    def drink():
        pass

    #定义静态抽象方法
    def play():
        pass

```

## 11、自定义类  
类其实是一个类定义和各种方法的自由组合  
可以定义类和函数，然后自己通过类直接赋值  
可以借助MethodType实现  
借助type实现  
利用元类实现-MetaClass  
　　元类是类，被用来创造别的类  
```python
# 自己组装一个类  
class A():
      pass

def say(self):
    print("Saying.....")

A.say = say
a = A()
a.say()
```

```python
# 组装类2
from types import MethodType

class A():
      pass

def  say(self):
     print("Saying......")

a = A()
a.say = MethodType(say,A)
a.say()
```

```python
# 利用type造一个类

#先定义类应该具有的成员函数
def say(self):
    print("haha")

def talk(self):
    print("Talking")

# 用type来创建一个类
A = type("AName",(object, ),{"class_say":say, "class_talk":talk}) 
# 然后可以像正常访问一样使用类
a = A()
a.class_say()
a.class_talk()
```

```python
# 元类演示
# 元类的写法是固定的，必须继承自type
# 元类一般命名以MetaClass结尾
class TulingMetaClass(type):
     # 注意一下写法
     def __new__(cls, name, bases, attrs):
         # 编写业务
         return type.__new__(cls, name, bases, attrs)

class Teacher(object, metaclass=TulingMetaClass):
      pass
t = Teacher()
t.__dict__

```