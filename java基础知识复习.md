### JVM虚拟机

#### Java内存区域
![](http://img.my.csdn.net/uploads/201302/28/1362052704_3271.jpg)

##### 程序计数器

>记录当前线程所执行的字节码行号，字节码解释器工作时就是通过改变当前线程的程序计数器选取下一条字节码指令来工作的。任何分支、循环、方法调用、判断、异常处理、线程等待以及线程恢复、递归等等就是通过这个计数器完成的。

>由于Java多线程交替线程轮流切换并分配处理器时间的方式，在任何一个确定的时间里，在处理器的一个内核只会执行一条线程中的指令。因此为了线程等待结束需要恢复到正确的位置执行，每条线程都会有一个独立的程序计数器来记录当前指令的行号。计数器之间相互独立互不影响，我们称这块内存为“线程私有”的内存。

>如果所调用的方法为native的，则PC寄存器中不存储任何信息。

##### JVM栈(java栈、虚拟机栈)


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

##### 堆

>JVM中存储对象实例以及数组值的区域，java中所有通过new创建的对象内存都在此分配，heap中对象的内存需要等待GC回收，，Heap在32位的操作系统上最大为2G，在64位的操作系统上则没有限制，其大小通过-Xms和-Xmx来控制，-Xms为JVM启动时申请的最小Heap内存，默认为物理内存的1/64但小于1G，-Xmx为JVM可申请的最大Heap内存，默认为物理内存的1/4，默认当空余堆内存小于40%时，JVM会增大Heap的大小到-Xmx指定的大小，可通过-XX:MinHeapFreeRatio=来指定这个比例，当空余堆内存大于70%时，JVM会将Heap的大小往-Xms指定的大小调整，可通过-XX:MaxHeapFreeRatio=来指定这个比例，但对于运行系统而言，为了避免频繁的Heap Size的大小，通常都会将-Xms和-Xmx的值设成一样，因此这两个用于调整比例的参数通常是没用的。其实jvm中对于堆内存的分配、使用、管理、收集等有更为精巧的设计，具体可以在JVM堆内存分析中进行详细介绍。

>当堆中需要使用的内存超过其允许的大小时，会抛出OutOfMemory的错误信息。

##### 方法区域

>存放了加载的类的信息，类中的静态变量，类中定义为final类型的常量，类中的Field信息，类中的方法信息，当开发人员在程序中通过Class对象中的getName/isInterface方法来获取信息时，这些数据都来源于方法区域。同样，方法区域也是全局共享的，它在虚拟机启动时在一定的条件下它也会被GC，当方法区域需要使用的内存超过其允许的大小时，会抛出OutOfMemory的错误信息。

>在Sun JDK中这块区域对应的为PermanetGeneration，又称为持久代，默认为64M，可通过-XX:PermSize以及-XX:MaxPermSize来指定其大小。


##### 运行时常量池
>是方法区的一部分，用于存放编译期生成的各种字面量和符号引用，类似C中的符号表，存放的为类中的固定的常量信息、方法和Field的引用信息等，其空间从方法区域中分配。类或接口的常量池在该类的class文件被java虚拟机成功装载时分配。用于存储编译期生成的各种字面量和符号引用，这部分内容将在类加载后进入方法区的运行时常量池中存放。

##### 本地方法堆栈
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

#### 垃圾收集器与内存分配策略

##### 在什么时候执行垃圾收集？对象已死的时候，怎么判断对象已死？

###### 引用器引用算法，给对象添加一个引用计数器，每当有地方引用它，计数器数值加一，引用失效的时候，计数器数值减一，任何时刻计数器为0，就是不可能再引用的。不好，1.难以解决对象之间相互引用的问题，比如ObjA.instance = ObjB.instance，ObjB.instance = ObjA.instance,除此之外，这两个对象再无任何其他引用，因为它们互相引用对方，导致它们引用计数不为0，于是引用算法无法通过GC收集它们。2.需要编译器配合，编译器需要生成特殊指令来进行引用计数的操作。

###### 可达性分析算法，通过一系列GC roots对象作为起点，当一个对象到GC Roots没有任何引用链相连，则证明这个对象是不可用的。GC root的对象包括：1.虚拟机栈中引用的对象2.方法区中类静态变量引用的对象3.方法区中常量引用的对象4.本地方法栈中JNI引用的对象。
>强引用》软引用》弱引用》虚引用

###### 垃圾收集算法
>标记-清除算法：首先标记出要回收的对象，在标记完成时，统一回收所有被标记的对象。缺点，1.标记/清除效率都不高2.清除后产生大量不连续的内存碎片。

>复制算法：将可用内存按照容量划分为大小相等的两块，每次只使用其中一块，当这一块的内存用完了，就将还存活的对象复制到另一块上。移动堆顶指针，按照顺序分配内存即可。缺点：将可用内存缩小了一半。回收新生代.

>标记整理算法：同标记清除相同，但后续步骤不是直接对可回收对象进行整理，而是让存活的对象向一段移动，然后直接整理超出边界的内存。用于老生代。

>分代收集算法：新生代用复制，老生代用标记整理。

>对象优先在Eden分配，当Eden没有足够的空间时，虚拟机将发起一次Minor GC。大对象直接进入老年代，例如很长的字符串以及数组。长期存活的对象将进入老年代，虚拟机给每个对象定义了Age计数器，如果对象在Eden出生，并且能被Survior空间容纳，年龄就增加一岁。对象在Survior区中每熬过一岁，年龄就会增加一岁，当它年龄增加到一定程度（默认十五岁），就会被晋升到老年代中。为了更好适应不同程序的内存情况，虚拟机也不是永远要求对象的年龄必须达到默认值，如果Survior空间中相同年龄所有对象大小总和超过Survior空间的一半，年龄大于等于该年龄的对象就直接进入老年代。

##### 类文件结构：ClassLoader

>当写好一个java程序后，不管是CS还是BS应用，都是由.class文件组织而成的一个完整的java程序，当程序在运行时，会调用该程序的一个入口函数，而这些都封装在不同的class文件中。


###### java默认提供的三个classloader


>BootStrap ClassLoader：称为启动类加载器，是Java类加载层次中最顶层的类加载器，负责加载JDK中的核心类库。

>Extension classLoader:称为拓展类加载器，负责加载java的拓展类库，默认加载JAVA_HOME/jre/lib/ext/类目下所有的jar

>App ClassLoader:称为系统类加载器，负责加载应用程序classpath目录下所有的jar和class文件

##### 为什么要使用双亲委托这种模型呢？

>因为这样可以避免重复加载，当父亲已经加载了该类的时候，就没有必要子ClassLoader再加载一次。考虑到安全因素，我们试想一下，如果不使用这种委托模式，那我们就可以随时使用自定义的String来动态替代java核心api中定义的类型，这样会存在非常大的安全隐患，而双亲委托的方式，就可以避免这种情况，因为String已经在启动时就被引导类加载器（Bootstrcp ClassLoader）加载，所以用户自定义的ClassLoader永远也无法加载一个自己写的String，除非你改变JDK中ClassLoader搜索类的默认算法。

###### JVM在搜索类的时候，又是如何判定两个class是相同的呢？

**JVM在判断两个class是否相同时，不仅要判断两个类名是否相同，而且要判断是否由同一个类加载器实例加载。只有两者都满足的情况下，JVM才认为这两个class是相同的。**

![](http://hi.csdn.net/attachment/201202/25/0_13301699801ybH.gif)

#### java集合类

```
Collection
├List（允许有相同的元素，不允许有null元素）
│├LinkedList（允许有相同的元素，允许有null元素）
│├ArrayList（允许有相同的元素，允许有null元素，没有同步）
│└Vector（允许有相同的元素，允许有null元素，同步）
│　└Stack（允许有相同的元素，允许有null元素，同步，push，pop，peek）
└Set（不允许有相同的元素）

Map
├Hashtable（同步）
├HashMap（非同步）
└WeakHashMap
```

##### Collection

>Collection是最基本的集合接口，一个Collection代表一组Object，即Collection的元素。一些Collection允许相同元素，而一些不行。一些能排序，而另一些不行。

Java SDK不提供直接继承自Collection

##### List

>List是有序的Collection，使用此接口能够精确控制每个元素的插入位置，用户能够用索引来访问List中的元素，这类似java的数组，和下面提到的Set不同，List允许有相同的元素。

##### LinkedList

>LinkedList实现了List接口，允许null元素。此外LinkedList提供额外的get，remove，insert方法在 LinkedList的首部或尾部。这些操作使LinkedList可被用作堆栈（stack），队列（queue）或双向队列（deque）。

>注意LinkedList没有同步方法。如果多个线程同时访问一个List，则必须自己实现访问同步。一种解决方法是在创建List时构造一个同步的List：
　　　　List list = Collections.synchronizedList(new LinkedList(...));

##### ArrayList类

>ArrayList实现了可变大小的数组。它允许所有元素，包括null。ArrayList没有同步。size，isEmpty，get，set方法运行时间为常数。但是add方法开销为分摊的常数，添加n个元素需要O(n)的时间。其他的方法运行时间为线性。

>每个ArrayList实例都有一个容量（Capacity），即用于存储元素的数组的大小。这个容量可随着不断添加新元素而自动增加，但是增长算法 并没有定义。当需要插入大量元素时，在插入前可以调用ensureCapacity方法来增加ArrayList的容量以提高插入效率。

>和LinkedList一样，ArrayList也是非同步的（unsynchronized）。

##### Vector类

>Vector非常类似ArrayList，但是Vector是同步的。由Vector创建的Iterator，虽然和 ArrayList创建的Iterator是同一接口，但是，因为Vector是同步的，当一个Iterator被创建而且正在被使用，另一个线程改变了 Vector的状态（例如，添加或删除了一些元素），这时调用Iterator的方法时将抛出 ConcurrentModificationException，因此必须捕获该异常。


##### Stack类

>Stack继承自Vector，实现一个后进先出的堆栈。Stack提供5个额外的方法使得Vector得以被当作堆栈使用。基本的push和pop 方法，还有peek方法得到栈顶的元素，empty方法测试堆栈是否为空，search方法检测一个元素在堆栈中的位置。Stack刚创建后是空栈。

##### Set接口

>Set是一种不包含重复的元素的Collection，即任意的两个元素e1和e2都有e1.equals(e2)=false，Set最多有一个null元素。
>很明显，Set的构造函数有一个约束条件，传入的Collection参数不能包含重复的元素。
>请注意：必须小心操作可变对象（Mutable Object）。如果一个Set中的可变元素改变了自身状态导致Object.equals(Object)=true将导致一些问题。


##### Map接口

*请注意，Map没有继承Collection接口，Map提供key到value的映射。一个Map中不能包含相同的key，每个key只能映射一个 value。Map接口提供3种集合的视图，Map的内容可以被当作一组key集合，一组value集合，或者一组key-value映射。*

##### HashTable类

>Hashtable继承Map接口，实现一个key-value映射的哈希表。任何非空（non-null）的对象都可作为key或者value。添加数据使用put(key, value)，取出数据使用get(key)，这两个基本操作的时间开销为常数。

>Hashtable通过initial capacity和load factor两个参数调整性能。通常缺省的load factor 0.75较好地实现了时间和空间的均衡。增大load factor可以节省空间但相应的查找时间将增大，这会影响像get和put这样的操作。
>使用Hashtable的简单示例如下，将1，2，3放到Hashtable中，他们的key分别是”one”，”two”，”three”：
　　　　Hashtable numbers = new Hashtable();
　　　　numbers.put(“one”, new Integer(1));
　　　　numbers.put(“two”, new Integer(2));
　　　　numbers.put(“three”, new Integer(3));
>要取出一个数，比如2，用相应的key：
　　　　Integer n = (Integer)numbers.get(“two”);
　　　　System.out.println(“two = ” + n);
>由于作为key的对象将通过计算其散列函数来确定与之对应的value的位置，因此任何作为key的对象都必须实现hashCode和equals方 法。hashCode和equals方法继承自根类Object，如果你用自定义的类当作key的话，要相当小心，按照散列函数的定义，如果两个对象相 同，即obj1.equals(obj2)=true，则它们的hashCode必须相同，但如果两个对象不同，则它们的hashCode不一定不同，如 果两个不同对象的hashCode相同，这种现象称为冲突，冲突会导致操作哈希表的时间开销增大，所以尽量定义好的hashCode()方法，能加快哈希 表的操作。
》如果相同的对象有不同的hashCode，对哈希表的操作会出现意想不到的结果（期待的get方法返回null），要避免这种问题，只需要牢记一条：*要同时复写equals方法和hashCode方法，而不要只写其中一个。*

##### HashMap类

>HashMap和Hashtable类似，不同之处在于HashMap是非同步的，并且允许null，即null value和null key，但是将HashMap视为Collection时（values()方法可返回Collection），其迭代子操作时间开销和HashMap 的容量成比例。因此，如果迭代操作的性能相当重要的话，不要将HashMap的初始化容量Capacity（Capacity就是bucket的大小）设得过高，或者load factor（bucket填满程度的最大比例）过低。

>hashmap中put函数的实现

```
public V put(K key, V value) {
    // 对key的hashCode()做hash
    return putVal(hash(key), key, value, false, true);
}

final V putVal(int hash, K key, V value, boolean onlyIfAbsent,
               boolean evict) {
    Node<K,V>[] tab; Node<K,V> p; int n, i;
    // tab为空则创建
    if ((tab = table) == null || (n = tab.length) == 0)
        n = (tab = resize()).length;
    // 计算index，并对null做处理
    if ((p = tab[i = (n - 1) & hash]) == null)
        tab[i] = newNode(hash, key, value, null);
    else {
        Node<K,V> e; K k;
        // 节点存在
        if (p.hash == hash &&
            ((k = p.key) == key || (key != null && key.equals(k))))
            e = p;
        // 该链为树
        else if (p instanceof TreeNode)
            e = ((TreeNode<K,V>)p).putTreeVal(this, tab, hash, key, value);
        // 该链为链表
        else {
            for (int binCount = 0; ; ++binCount) {
                if ((e = p.next) == null) {
                    p.next = newNode(hash, key, value, null);
                    if (binCount >= TREEIFY_THRESHOLD - 1) // -1 for 1st
                        treeifyBin(tab, hash);
                    break;
                }
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    break;
                p = e;
            }
        }
        // 写入
        if (e != null) { // existing mapping for key
            V oldValue = e.value;
            if (!onlyIfAbsent || oldValue == null)
                e.value = value;
            afterNodeAccess(e);
            return oldValue;
        }
    }
    ++modCount;
    // 超过load factor*current capacity，resize
    if (++size > threshold)
        resize();
    afterNodeInsertion(evict);
    return null;
}
```

1.对key的hashCode()做hash，然后再计算index;
2.如果没碰撞直接放到bucket里；
3.如果碰撞了，以链表的形式存在buckets后；
4.如果碰撞导致链表过长(大于等于TREEIFY_THRESHOLD)，就把链表转换成红黑树；
5.如果节点已经存在就替换old value(保证key的唯一性)
6.如果bucket满了(超过load factor*current capacity)，就要resize。

*get函数实现*
```
public V get(Object key) {
    Node<K,V> e;
    return (e = getNode(hash(key), key)) == null ? null : e.value;
}

final Node<K,V> getNode(int hash, Object key) {
    Node<K,V>[] tab; Node<K,V> first, e; int n; K k;
    if ((tab = table) != null && (n = tab.length) > 0 &&
        (first = tab[(n - 1) & hash]) != null) {
        // 直接命中
        if (first.hash == hash && // always check first node
            ((k = first.key) == key || (key != null && key.equals(k))))
            return first;
        // 未命中
        if ((e = first.next) != null) {
            // 在树中get
            if (first instanceof TreeNode)
                return ((TreeNode<K,V>)first).getTreeNode(hash, key);
            // 在链表中get
            do {
                if (e.hash == hash &&
                    ((k = e.key) == key || (key != null && key.equals(k))))
                    return e;
            } while ((e = e.next) != null);
        }
    }
    return null;
}
```
1.bucket里的第一个节点，直接命中；
2.如果有冲突，则通过key.equals(k)去查找对应的entry
3.若为树，则在树中通过key.equals(k)查找，O(logn)；
4.若为链表，则在链表中通过key.equals(k)查找，O(n)。

详见http://yikun.github.io/2015/04/01/Java-HashMap%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86%E5%8F%8A%E5%AE%9E%E7%8E%B0/

#### 以上Collection相互区别：
##### Vector和ArrayList
1.vector是线程同步的，所以它也是线程安全的，而arraylist是线程异步的，是不安全的。如果不考虑到线程的安全因素，一般用arraylist效率比较高。
2.如果集合中的元素的数目大于目前集合数组的长度时，vector增长率为目前数组长度的100%,而arraylist增长率为目前数组长度的50%.如过在集合中使用数据量比较大的数据，用vector有一定的优势。
3.如果查找一个指定位置的数据，vector和arraylist使用的时间是相同的，都是0(1),这个时候使用vector和arraylist都可以。而如果移动一个指定位置的数据花费的时间为0(n-i)n为总长度，这个时候就应该考虑到使用linklist,因为它移动一个指定位置的数据所花费的时间为0(1),而查询一个指定位置的数据时花费的时间为0(i)。
4.ArrayList 和Vector是采用数组方式存储数据，此数组元素数大于实际存储的数据以便增加和插入元素，都允许直接序号索引元素，但是插入数据要设计到数组元素移动 等内存操作，*所以索引数据快插入数据慢*，Vector由于使用了synchronized方法（线程安全）所以性能上比ArrayList要 差，LinkedList使用*双向链表实现存储，按序号索引数据需要进行向前或向后遍历*，但是插入数据时只需要记录本项的前后项即可，*所以插入数度较快*！

##### arraylist和linkedlist

1.ArrayList是实现了基于动态数组的数据结构，LinkedList基于链表的数据结构。
2.对于随机访问get和set，ArrayList觉得优于LinkedList，因为LinkedList要移动指针。
3.对于新增和删除操作add和remove，LinedList比较占优势，因为ArrayList要移动数据。

>这一点要看实际情况的。若只对单条数据插入或删除，ArrayList的速度反而优于LinkedList。但若是批量随机的插入删除数 据，LinkedList的速度大大优于ArrayList. 因为ArrayList每插入一条数据，要移动插入点及之后的所有数据。

##### HashMap与TreeMap
1.HashMap通过hashcode对其内容进行快速查找，而TreeMap中所有的元素都保持着某种固定的顺序，如果你需要得到一个有序的结果你就应该使用TreeMap（HashMap中元素的排列顺序是不固定的）。

2.“集合框架”提供两种常规的Map实现：HashMap和TreeMap (TreeMap实现SortedMap接口)。
3.在Map 中插入、删除和定位元素，HashMap 是最好的选择。但如果您要按自然顺序或自定义顺序遍历键，那么TreeMap会更好。使用HashMap要求添加的键类明确定义了hashCode()和 equals()的实现。这个TreeMap没有调优选项，因为该树总处于平衡状态。

##### hashtable与hashmap

1.历史原因:Hashtable是基于陈旧的Dictionary类的，HashMap是Java 1.2引进的Map接口的一个实现
2.同步性:Hashtable是线程安全的，也就是说是同步的，而HashMap是线程序不安全的，不是同步的
3.值：只有HashMap可以让你将空值作为一个表的条目的key或value，HashSet基于hashmap。

转载自http://blog.csdn.net/softwave/article/details/4166598/



### 数据库

#### ACID
>原子性：一个事务（transaction）中的所有操作，要么全部完成，要么全部不完成，不会结束在中间某个环节。事务在执行过程中发生错误，会被回滚（Rollback）到事务开始前的状态，就像这个事务从来没有执行过一样。
>一致性：在事务开始之前和事务结束以后，数据库的完整性没有被破坏。这表示写入的资料必须完全符合所有的预设规则，这包含资料的精确度、串联性以及后续数据库可以自发性地完成预定的工作。
>隔离性：数据库允许多个并发事务同时对其数据进行读写和修改的能力，隔离性可以防止多个事务并发执行时由于交叉执行而导致数据的不一致。事务隔离分为不同级别，包括读未提交（Read uncommitted）、读提交（read committed）、可重复读（repeatable read）和串行化（Serializable）。
>持久性：事务处理结束后，对数据的修改就是永久的，即便系统故障也不会丢失。

### 操作系统

#### CPU调度算法

1.先到先服务调度FCFS（first-come,first-served）
当一个进程进入到就需队列，其pcb就被链接到队列的尾部，当CPU空闲时，CPU被分配给位于队列头的进程。接着，该运行进程从队列中被删除。
*FCFS策略的平均等待时间相当长*
*FCFS调度算法是非抢占式的。*

2.最短作业优先调度SJF（shortest-job-first）
*SJF算法的真正困难时如何知道下一个CPU请求的长度。*SJF调度经常用于长期调度。
3.优先权调度
每个进程都有一个优先权与其关联，具有最高优先权的进程会被分配到CPU。具有相同优先权的进程按FCFS顺序调度。
*优先权可以通过内部或外部方式来定义。*
*优先权调度可以使可抢占的或者非抢占的。*
*优先权调度算法的一个主要问题是无穷阻塞。解决办法是老化，老化是一种技术，以逐渐增加在系统中等待很长时间的进程的优先权。*
4.轮转法调度
>轮转法（RR）调度算法是专门为分时系统设计的。定义一个小时间单元，称为时间量或时间片。时间片通常为10ms到100ms。就绪队列作为循环队列处理。CPU调度程序循环就需队列，为每个进程分配不超过一个时间片间隔的CPU。如果上下文切换时间约为时间片的10%，那么约10%的CPU时间会浪费在上下文切换上。
5.多级队列调度（multilevel queue-scheduling algorithm）
>不同队列可用于前台和后台进程，前台队列可能使用RR算法调度，而后台队列可能使用FCFS算法调度。
6.多级反馈队列调度
>对于多级队列调度算法，通常进程进入系统时，被永久地分配到一个队列，进程并不在队列之间移动。

#### 通常抛出的异常有几种类型
```
空指针异常类：NullPointerException
类型强制转换异常：ClassCastException
数组负下标异常：NegativeArrayException
数组下标越界异常：ArrayIndexOutOfBoundsException
违背安全原则异常：SecturityException
文件已结束异常：EOFException
文件未找到异常：FileNotFoundException
字符串转换为数字异常：NumberFormatException
操作数据库异常：SQLException
输入输出异常：IOException
方法未找到异常：NoSuchMethodException
```

#### java垃圾收集器

![](http://upload-images.jianshu.io/upload_images/650075-8c5080659578032d.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1. Serial收集器（非并行，非并发，单线程，stop the world简暴力）
2. ParNew收集器（并发，多CPU适用）
3. Parallel Scavenge收集器（并行，关注吞吐量，复制算法收集器）
4. Serial Old收集器，serial老年代版本，标记整理算法
5. Parallel Old收集器，Parallel Scavenge老年代版本，(并发，标记-整理算法）
6. CMS收集器，获取最短回收停顿时间，应用较广，标记-清除算法（并行，并发，停顿时间短）
```
初始标记（CMS initial mark）
初始标记仅仅只是标记一下GC Roots能直接关联到的对象，速度很快，需要“Stop The World”。

并发标记（CMS concurrent mark）
并发标记阶段就是进行GC Roots Tracing的过程。

重新标记（CMS remark）
重新标记阶段是为了修正并发标记期间因用户程序继续运作而导致标记产生变动的那一部分对象的标记记录，这个阶段的停顿时间一般会比初始标记阶段稍长一些，但远比并发标记的时间短，仍然需要“Stop The World”。

并发清除（CMS concurrent sweep）
并发清除阶段会清除对象。
```

![](http://upload-images.jianshu.io/upload_images/650075-b50cffd6ed9e15df.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

>缺点：
1. 对CPU资源非常敏感，（CPU数量+3）/ 4，CPU越多，开线程越多，占用越少，CPU越少，对用户程序影响较大
2. CMS收集器无法处理浮动垃圾，收集的时候还在产生垃圾，于是CMS不能等老年代几乎完全被填满了再进行收集，需要预留一部分出来，如果CMS运行期间预留的内存无法满足程序需要，就会出现一次“Concurrent Mode Failure”失败，这个时候就需要启用Serial Old收集器来重新进行老年代的垃圾收集。
3. CMS收集器会产生大量空间碎片，CMS基于“标记-清除”算法，意味着收集结束时会有大量空间碎片产生。碎片太多会导致无法给大对象找到足够大的连续空间来分配当前对象，不得不提前触发一次Full GC。
7. G1收集器（并行与并发、可预测停顿、分代收集（不需要与别的收集器合用）、标记整理算法）
将整个java堆划分为大小相等的独立区域，虽然还保留有新生代和老生代的概念，但新生代和老年代不再是物理隔离了，他们都是一部分Region，虽然还保留有新生代、老年代的概念，但新生代老年代不再是物理隔离了，它们都是一部分Region。

G1收集器有计划的避免在整个java堆中进行全区域的垃圾收集，** G1跟踪各个Region里面垃圾堆积的价值大小，在后台维护一个优先列表，每次根据允许的手机时间，优先回收价值最大的Region。 **

初始->并发->最终标记->筛选回收（筛选回收阶段首先对各个Region的回收价值和成本进行排序，根据用户所期望的GC停顿时间来制定回收计划，这个阶段其实也可以做到与用户程序一起并发执行，但是因为只回收一部分Region，时间是用户可控制的，而且停顿用户线程将大幅提高收集效率。）
![]( http://upload-images.jianshu.io/upload_images/650075-6c9c9253495eb757.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)








