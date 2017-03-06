###JVM虚拟机

####Java内存区域
![](http://img.my.csdn.net/uploads/201302/28/1362052704_3271.jpg)

#####程序计数器

>记录当前线程所执行的字节码行号，字节码解释器工作时就是通过改变当前线程的程序计数器选取下一条字节码指令来工作的。任何分支、循环、方法调用、判断、异常处理、线程等待以及线程恢复、递归等等就是通过这个计数器完成的。

>由于Java多线程交替线程轮流切换并分配处理器时间的方式，在任何一个确定的时间里，在处理器的一个内核只会执行一条线程中的指令。因此为了线程等待结束需要恢复到正确的位置执行，每条线程都会有一个独立的程序计数器来记录当前指令的行号。计数器之间相互独立互不影响，我们称这块内存为“线程私有”的内存。

>如果所调用的方法为native的，则PC寄存器中不存储任何信息。

#####JVM栈(java栈、虚拟机栈)


>java栈是线程私有的，每个线程都会创建JVM栈，把一个方法从调用到执行完成，就对应着一个栈帧从虚拟机进栈到出栈的过程。JVM栈中存放为当前线程中局部的基本类型的变量（java中定义的八种基本类型：：boolean、char、byte、short、int、long、float、double），部分返回结果以及stack Frame，非基本类型的对象在JVM栈上仅存放一个指向堆上的地址，因此java中基本变量是值传递，而非基本类型的变量是引用传递，sun jdk的实现中jvm栈的空间是物理内存上分配的，而不是从堆上分配。

>由于JVM栈是线程私有的，因此其在内存分配上非常高效，并且当线程运行完毕后，这些内存也就被自动回收。

>当JVM栈的空间不足时，会抛出StackOverflowError的错误，在Sun JDK中可以通过-Xss来指定栈的大小，例如如下代码：

```java
new Thread(new Runnable(){

           public void run() {

              loop(0);

           }

          

           private void loop (int i){

              if(i!=1000){

                  i++;

loop (i);

              }

              else{

                  return;

              }

           }

          

}).start();
```

#####堆

>JVM中存储对象实例以及数组值的区域，java中所有通过new创建的对象内存都在此分配，heap中对象的内存需要等待GC回收，，Heap在32位的操作系统上最大为2G，在64位的操作系统上则没有限制，其大小通过-Xms和-Xmx来控制，-Xms为JVM启动时申请的最小Heap内存，默认为物理内存的1/64但小于1G，-Xmx为JVM可申请的最大Heap内存，默认为物理内存的1/4，默认当空余堆内存小于40%时，JVM会增大Heap的大小到-Xmx指定的大小，可通过-XX:MinHeapFreeRatio=来指定这个比例，当空余堆内存大于70%时，JVM会将Heap的大小往-Xms指定的大小调整，可通过-XX:MaxHeapFreeRatio=来指定这个比例，但对于运行系统而言，为了避免频繁的Heap Size的大小，通常都会将-Xms和-Xmx的值设成一样，因此这两个用于调整比例的参数通常是没用的。其实jvm中对于堆内存的分配、使用、管理、收集等有更为精巧的设计，具体可以在JVM堆内存分析中进行详细介绍。

>当堆中需要使用的内存超过其允许的大小时，会抛出OutOfMemory的错误信息。

#####方法区域

>存放了加载的类的信息，类中的静态变量，类中定义为final类型的常量，类中的Field信息，类中的方法信息，当开发人员在程序中通过Class对象中的getName/isInterface方法来获取信息时，这些数据都来源于方法区域。同样，方法区域也是全局共享的，它在虚拟机启动时在一定的条件下它也会被GC，当方法区域需要使用的内存超过其允许的大小时，会抛出OutOfMemory的错误信息。

>在Sun JDK中这块区域对应的为PermanetGeneration，又称为持久代，默认为64M，可通过-XX:PermSize以及-XX:MaxPermSize来指定其大小。


#####运行时常量池
>是方法区的一部分，用于存放编译期生成的各种字面量和符号引用，类似C中的符号表，存放的为类中的固定的常量信息、方法和Field的引用信息等，其空间从方法区域中分配。类或接口的常量池在该类的class文件被java虚拟机成功装载时分配。用于存储编译期生成的各种字面量和符号引用，这部分内容将在类加载后进入方法区的运行时常量池中存放。

#####本地方法堆栈
>JVM采用本地方法堆栈来支持native方法的执行，此区域用于存储每个native方法调用的状态。

```java
public class A {

      public static void main(String[]args){

           String a="a";

          String b="b";

           String ab="ab";

           System.out.println((a+b)==ab);       // false

           System.out.println(("a"+"b")==ab);   // true

           final String afinal="a";

           String result=afinal+"b";

           System.out.println(result==ab);      // true

           String plus=a+"b";

           System.out.println(plus==ab);        // false

             System.out.println(plus.intern()==ab);  // true

    }

}
```

分析下上面代码执行的结果，可通过javap –verbose A来辅助理解分析。

l  (a+b)==ab

a+b是两个变量相加，需要到运行时才能确定其值，到运行时后JVM会为两者相加后产生一个新的对象，因此a+b==ab的结果为false。

l  (“a”+”b”)==ab

“a”+”b”是常量，在编译时JVM已经将其变为”ab”字符串了，而ab=”ab”也是常量，这两者在常量池即为同一地址，因此(“a”+”b”)==ab为true。

l  result==ab

result=afinal+”b”，afinal是个final的变量， result在编译时也已经被转变为了”ab”，和”ab”在常量池中同样为同一地址，因此result==ab为true。

l  plus=ab

plus和a+b的情况是相同的，因此plus==ab为false。

l  plus.intern()==ab

这里的不同点在于调用了plus.intern()方法，这个方法的作用是获取plus指向的常量池地址，因此plus.intern()==ab为true。

在掌握了JVM对象内存分配的机制后，接下来看看JVM是如何做到自动的对象内存回收的，这里指的的是Heap以及Method Area的回收，其他几个区域的回收都由JVM简单的按生命周期来进行管理。

转载自http://blog.csdn.net/zhaozheng7758/article/details/8623562

####垃圾收集器与内存分配策略

#####在什么时候执行垃圾收集？对象已死的时候，怎么判断对象已死？

######引用器引用算法，给对象添加一个引用计数器，每当有地方引用它，计数器数值加一，引用失效的时候，计数器数值减一，任何时刻计数器为0，就是不可能再引用的。不好，1.难以解决对象之间相互引用的问题，比如ObjA.instance = ObjB.instance，ObjB.instance = ObjA.instance,除此之外，这两个对象再无任何其他引用，因为它们互相引用对方，导致它们引用计数不为0，于是引用算法无法通过GC收集它们。2.需要编译器配合，编译器需要生成特殊指令来进行引用计数的操作。

######可达性分析算法，通过一系列GC roots对象作为起点，当一个对象到GC Roots没有任何引用链相连，则证明这个对象是不可用的。GC root的对象包括：1.虚拟机栈中引用的对象2.方法区中类静态变量引用的对象3.方法区中常量引用的对象4.本地方法栈中JNI引用的对象。
>强引用》软引用》弱引用》虚引用

######垃圾收集算法
>标记-清除算法：首先标记出要回收的对象，在标记完成时，统一回收所有被标记的对象。缺点，1.标记/清除效率都不高2.清除后产生大量不连续的内存碎片。

>复制算法：将可用内存按照容量划分为大小相等的两块，每次只使用其中一块，当这一块的内存用完了，就将还存活的对象复制到另一块上。移动堆顶指针，按照顺序分配内存即可。缺点：将可用内存缩小了一半。回收新生代.

>标记整理算法：同标记清除相同，但后续步骤不是直接对可回收对象进行整理，而是让存活的对象向一段移动，然后直接整理超出边界的内存。用于老生代。

>分代收集算法：新生代用复制，老生代用标记整理。

>对象优先在Eden分配，当Eden没有足够的空间时，虚拟机将发起一次Minor GC。大对象直接进入老年代，例如很长的字符串以及数组。长期存活的对象将进入老年代，虚拟机给每个对象定义了Age计数器，如果对象在Eden出生，并且能被Survior空间容纳，年龄就增加一岁。对象在Survior区中每熬过一岁，年龄就会增加一岁，当它年龄增加到一定程度（默认十五岁），就会被晋升到老年代中。为了更好适应不同程序的内存情况，虚拟机也不是永远要求对象的年龄必须达到默认值，如果Survior空间中相同年龄所有对象大小总和超过Survior空间的一半，年龄大于等于该年龄的对象就直接进入老年代。

#####类文件结构：ClassLoader

>当写好一个java程序后，不管是CS还是BS应用，都是由.class文件组织而成的一个完整的java程序，当程序在运行时，会调用该程序的一个入口函数，而这些都封装在不同的class文件中。


######java默认提供的三个classloader


>BootStrap ClassLoader：称为启动类加载器，是Java类加载层次中最顶层的类加载器，负责加载JDK中的核心类库。

>Extension classLoader:称为拓展类加载器，负责加载java的拓展类库，默认加载JAVA_HOME/jre/lib/ext/类目下所有的jar

>App ClassLoader:称为系统类加载器，负责加载应用程序classpath目录下所有的jar和class文件

#####为什么要使用双亲委托这种模型呢？

>因为这样可以避免重复加载，当父亲已经加载了该类的时候，就没有必要子ClassLoader再加载一次。考虑到安全因素，我们试想一下，如果不使用这种委托模式，那我们就可以随时使用自定义的String来动态替代java核心api中定义的类型，这样会存在非常大的安全隐患，而双亲委托的方式，就可以避免这种情况，因为String已经在启动时就被引导类加载器（Bootstrcp ClassLoader）加载，所以用户自定义的ClassLoader永远也无法加载一个自己写的String，除非你改变JDK中ClassLoader搜索类的默认算法。

######JVM在搜索类的时候，又是如何判定两个class是相同的呢？

**JVM在判断两个class是否相同时，不仅要判断两个类名是否相同，而且要判断是否由同一个类加载器实例加载。只有两者都满足的情况下，JVM才认为这两个class是相同的。**

![](http://hi.csdn.net/attachment/201202/25/0_13301699801ybH.gif)

####java集合类

```
Collection
├List
│├LinkedList
│├ArrayList
│└Vector
│　└Stack
└Set
Map
├Hashtable
├HashMap
└WeakHashMap
```

#####Collection

>Collection是最基本的集合接口，一个Collection代表一组Object，即Collection的元素。一些Collection允许相同元素，而一些不行。一些能排序，而另一些不行。

Java SDK不提供直接继承自Collection














