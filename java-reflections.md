reflection用途
reflection通常用来检查同一系统中的其他代码。
例如，你有一个对象在java中是不知道类型的，你想要在它上面调用一个'doSomething'的方法，java的静态系统不支持这个，除非这个对象继承自一个已知的接口，但是使用反射机制，你的代码可以检视这个对象，并找出是否真的有方法叫做'doSomething'然后调用它如果你需要的话。

给出一个java中的代码实例：
```java
Method method = foo.getClass().getMethod("doSomething", null);
method.invoke(foo, null);
```



http://www.oracle.com/technetwork/articles/java/javareflection-1536171.html

reflection是一种java语言的特性，它允许一个执行的java程序去自我检测，并操纵程序内部的属性。例如，java可以去获取所有成员的名字并把他们展示出来。

这种能力通过自身去测试和操纵一个java类可能听起来一般，但是其他编程语言，是没有这个feature的，在Pascal，c或c++程序中获取在程序中定义的方法是不可能的。


一种可确认的使用reflection的机制是在javaBean中，软件组件可以通过一个创建工具被可视化的操纵，这个工具使用reflection机制使用反射机制去获取java组件的属性正如他们被动态加载。



