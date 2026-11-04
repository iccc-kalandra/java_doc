# ArrayList



## 1. 什么是ArrayList

ArrayList是Java开发过程中常用的集合，底层实现是动态数组（可自动扩容），它在物理磁盘上是连续的一块区域，所以支持指定下标快速定位元素位置。因此它的特点就是增删慢（尾插尾删除外），查询快。



## 2. ArrayList的特点

ArrayList的特点是增删慢（尾插尾删除外），查询快。它的底层结构是数组，所以插入元素的时候，如果不是尾插，插入位置后面的元素全部都要向后挪动，删除也是同理，后面的元素要往前挪动。所以它增删慢。查询快是因为它是连续存储的，可以通过下标快速定位到元素的位置。



## 3. ArrayList的自动扩容机制

ArrayList初始创建的时候，未指定容量的情况下，容量大小是0，只有第一次插入元素的时候，会默认分配10的大小。这里有一个注意点，如果创建数组的时候，指定容量为0，那么第一次扩容的时候就不会分配10了，而是1，从1开始慢慢上上进行扩容。扩容的时候会创建一个新的数组，调用Arrays.copyOf方法，扩容完成后再把新数组的地址值赋值给elementData。

源码如下：
```java
// miniCapacity就是需要的容量大小，比如当前是1，调用一次add，miCapacity就是11。插入本次元素所需的最小容量。
private void grow(int minCapacity) {
    // overflow-conscious code
    int oldCapacity = elementData.length;
    int newCapacity = oldCapacity + (oldCapacity >> 1);
    if (newCapacity - minCapacity < 0)
        newCapacity = minCapacity;
    if (newCapacity - MAX_ARRAY_SIZE > 0)
        newCapacity = hugeCapacity(minCapacity);
    // minCapacity is usually close to size, so this is a win:
    elementData = Arrays.copyOf(elementData, newCapacity);
}
```



## 4. add()和remove()方法

### 4.1 add()

因为arrayList的容量是1.5倍扩容，也没有负载因子这个机制。所以在执行add之前，就会先校验容量是否足够，不够的话就会触发扩容

### 42. remove()

remove方法比较特殊，他有一个重载，一个方法是传入索引，一个方法是传入元素本身。先说remove(int index)。传入一个索引，先判断下标是否合理，然后就是判断是否尾删，是的话直接把最后一个置null，不是的话就正常删除，再挪动旧的元素位置。最后的返回值是返回被删除的元素。再说remove(Object o)，就开始遍历查找该元素进行删除，可以传入null作为方法参数。最后的返回值是boolean。

## 5. ArrayList和数组的区别

| 对比项 |       数组        |  ArrayList   |
| :----: | :---------------: | :----------: |
|  长度  |       固定        |   动态扩容   |
|  存储  | 基本数据类型+对象 | 只能存储对象 |
|  API   |       简单        |     丰富     |



## 6. ArrayList是否线程安全

ArrayList不是线程安全的，它没有做任何防并发修改机制，也就意味着，在并发中使用ArrayList可能会出现数据前后不一致，数据覆盖等问题，如果需要保证线程安全，可以使用CopyOnWriteArrayList，该集合是线程安全的。它使用了可重入锁机制，对写入集合做了加锁控制。但是他的遍历是不加锁的，这样也能保证性能，遍历不加锁是它的副本机制。在遍历时，它拿到的是当前集合的副本，其他线程的写入动作不会影响副本的遍历。



## 7.ArrayList和LinkedList

LinkedList也是常见的集合，它和ArrayList的区别是它的底层是链表结构，所以它的特点是增删快，查询慢。

|  对比项  |   ArrayList    |   LinkedList   |
| :------: | :------------: | :------------: |
| 线程问题 |     不安全     |     不安全     |
| 数据结构 |      数组      |    双向链表    |
|   特点   | 查询快，增删慢 | 查询慢，增删快 |



## 8. fail-fast机制

这个是在集合遍历的过程中，使用集合本身的remove()方法或者add()等导致结构发生变化的，都会抛出ConcurrentModificationException。抛出这个异常是因为，在使用迭代器遍历的过程中，迭代器自身会维护一个expectedModCount，集合自身有一个modCount。这个是记录数据结构被修改了几次。在使用迭代器遍历的过程中，使用迭代器提供的方法修改了数据，迭代器会++expectedModCount，同时也会++modCount。以保证每次循环前的校验expectedModCount==modCount。如果不使用迭代器提供的方法，而是使用集合本身的方法，如remove等，会导致modCount变化，而expectedModCount没有改动，下一次循环前的比较就不成立，抛出异常。

****











