reflection用途
reflection通常用来检查同一系统中的其他代码。
例如，你有一个对象在java中是不知道类型的，你想要在它上面调用一个'doSomething'的方法，java的静态系统不支持这个，除非这个对象继承自一个已知的接口，但是使用反射机制，你的代码可以检视这个对象，并找出是否真的有方法叫做'doSomething'然后调用它如果你需要的话。

给出一个java中的代码实例：
```java
Method method = foo.getClass().getMethod("doSomething", null);
method.invoke(foo, null);
```
