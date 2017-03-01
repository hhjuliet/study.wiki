####UML类图
![](https://design-patterns.readthedocs.io/zh_CN/latest/_images/uml_class_struct.jpg)

#####泛化关系
自行车是车、猫是动物，(A继承自B)</br>

(上图的小汽车和SUV)</br>

(代码中，泛化关系表现为继承非抽象类)</br>

![](https://design-patterns.readthedocs.io/zh_CN/latest/_images/uml_generalization.jpg)

#####实现关系

抽象概念实现</br>

上图的小汽车，自行车实现自车</br>

（代码中，实现关系表现为继承抽象类）</br>
![](https://design-patterns.readthedocs.io/zh_CN/latest/_images/uml_realize.jpg)

#####聚合关系

![](https://design-patterns.readthedocs.io/zh_CN/latest/_images/uml_aggregation.jpg)</br>

B由A组成

#####组合关系，强依赖特殊聚合关系，整体不存在，部分不存在

#####关联关系：现实中的一种关联（在代码中用成员变量的形式实现）（学生，身份证）

#####依赖关系：与关联关系不同，他是一种临时性的关系，通常在运行时期产生，并随时间变化变化。（代码中，依赖关系体现为类构造方法及类方法的传入参数，箭头指向为调用关系）





