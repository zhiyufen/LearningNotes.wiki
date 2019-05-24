## Java笔记之BlockingQueue学习
&emsp;&emsp;BlockingQueue(阻塞队列)实现是线程安全的；它能很好的解决了多线程中，如何高效安全“传输”数据的问题。通过这些高效并且线程安全的队列类，为我们快速搭建高质量的多线程程序带来极大的便利。

&emsp;&emsp;多线程环境中，通过队列可以很容易实现数据共享，比如经典的“生产者”和“消费者”模型中，通过队列可以很便利地实现两者之间的数据共享。假设我们有若干生产者线程，另外又有若干个消费者线程。如果生产者线程需要把准备好的数据共享给消费者线程，利用队列的方式来传递数据，就可以很方便地解决他们之间的数据共享问题。但如果生产者和消费者在某个时间段内，万一发生数据处理速度不匹配的情况呢？理想情况下，如果生产者产出数据的速度大于消费者消费的速度，并且当生产出来的数据累积到一定程度的时候，那么生产者必须暂停等待一下（阻塞生产者线程），以便等待消费者线程把累积的数据处理完毕，反之亦然。然而，在concurrent包发布以前，在多线程环境下，我们每个程序员都必须去自己控制这些细节，尤其还要兼顾效率和线程安全，而这会给我们的程序带来不小的复杂度。好在此时，强大的concurrent包横空出世了，而他也给我们带来了强大的BlockingQueue。（在多线程领域：所谓阻塞，在某些情况下会挂起线程（即阻塞），一旦条件满足，被挂起的线程又会自动被唤醒）
### 主要API

#### 插入数据方法
* add(anObject):   把anObject加到BlockingQueue里,如果BlockingQueue可以容纳,则返回true,否则抛出异常; 
* offer(anObject): 将anObject加到BlockingQueue里,如果BlockingQueue可以容纳,则返回true,否则返回false; 
* put(anObject):   把anObject加到BlockingQueue里,如果BlockQueue没有空间,则调用此方法的线程被阻塞直到BlockingQueue里面有空间再继续，在这期间程序会一直在此阻塞等待；

&emsp;&emsp;put和take方法为一对阻塞存取；add和poll则为一对非阻塞存取，一般会成对使用；

#### 读取数据方法
* poll(time)： 取走BlockingQueue里排在首位的对象,若不能立即取出,则可以等time参数规定的时间,取不到时返回null; 取不到返回null；
* take()： 取走BlockingQueue里排在首位的对象,若BlockingQueue为空,阻断进入等待状态直到Blocking有新的对象被加入为止; 

#### 其它方法
* int remainingCapacity()： 返回队列剩余的容量，在队列插入和获取的时候，不要瞎搞，数 据可能不准, 不能保证数据的准确性；
* boolean remove(Object o)：从队列移除元素，如果存在，即移除一个或者更多，队列改 变了返回true；
* public boolean contains(Object o)：　查看队列是否存在这个元素，存在返回true；
* int drainTo(Collection<? super E> c)： 删除所有元素并将其放入Collection中；

### BlockingQueue的实现类
&emsp;&emsp;BlockingQueue只是一个接口类，具体的实现由其5个实现类完成；但常用的为ArrayBlockingQueue,LinkedBlockingQueue和PriorityBlockingQueue；

#### ArrayBlockingQueue<E>
&emsp;&emsp;基于数组的阻塞队列实现，在ArrayBlockingQueue内部，维护了一个定长的数组，以便缓存队列中的数据对象，此队列按 FIFO（先进先出）原则对元素进行排序; 其内部没实现读写分离，也就意味着生产和消费者不能完全并行。

#### LinkedBlockingQueue<E>
&emsp;&emsp;基于链表、任选范围的阻塞双端队列，同ArrayBlockingQueue类似，其内部也维持着一个数据缓冲队列（该队列由一个链表构成），此队列按 FIFO（先进先出）排序元素; LinkedBlockingQueue之所以能够高效地处理并发数据，是因为其内部实现采用分离锁（读写分离两个锁），从而实现生产者和消费者操作完全并行运行。可选的容量范围构造方法参数作为防止队列过度扩展的一种方法。如果未指定容量，则它等于 Integer.MAX_VALUE。

#### SynchronousQueue<E>
&emsp;&emsp;一种没有缓冲的队列，生产者产生的数据直接会被消费者获取并且立刻消费; 实际上它不是一个真正的队列，因为它不会为队列中元素维护存储空间。与其他队列不同的是，它维护一组线程，这些线程在等待着把元素加入或移出队列。
&emsp;&emsp;比如我们经常说一手交钱一手交货， 要两边人马分别到齐才能进行交易， 任何一边提交到，只能在那里阻塞进行等待；

##### 应用场景

```java
 /**
     * Creates a thread pool that creates new threads as needed, but
     * will reuse previously constructed threads when they are
     * available, and uses the provided
     * ThreadFactory to create new threads when needed.
     * @param threadFactory the factory to use when creating new threads
     * @return the newly created thread pool
     * @throws NullPointerException if threadFactory is null
     */
    public static ExecutorService newCachedThreadPool(ThreadFactory threadFactory) {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>(),
                                      threadFactory);
    }
```
&emsp;&emsp由于ThreadPoolExecutor内部实现任务提交的时候调用的是工作队列（BlockingQueue接口的实现类）的非阻塞式入队列方法（offer方法），因此，在使用SynchronousQueue作为工作队列的前提下，客户端代码向线程池提交任务时，而线程池中又没有空闲的线程能够从SynchronousQueue队列实例中取一个任务，那么相应的offer方法调用就会失败（即任务没有被存入工作队列）。此时，ThreadPoolExecutor会新建一个新的工作者线程用于对这个入队列失败的任务进行处理（假设此时线程池的大小还未达到其最大线程池大小）。

&emsp;&emsp;所以，使用SynchronousQueue作为工作队列，工作队列本身并不限制待执行的任务的数量。但此时需要限定线程池的最大大小为一个合理的有限值，而不是Integer.MAX_VALUE，否则可能导致线程池中的工作者线程的数量一直增加到系统资源所无法承受为止。

#### PriorityBlockingQueue<E>
&emsp;&emsp;基于优先级别的阻塞队列（优先级的判断通过构造函数传入的Compator对象来决定，也就是说传入队列的对象必须实现Comparable接口），在实现PriorityBlockingQueue时，内部控制线程同步的锁采用的是公平锁，需要注意的是它也是一个无界的队列。

&emsp;&emsp;虽然此队列逻辑上是无界的，但是资源被耗尽时试图执行 add 操作也将失败（导致 OutOfMemoryError）。此类不允许使用 null 元素。依赖自然顺序的优先级队列也不允许插入不可比较的对象（这样做会导致抛出 ClassCastException）。

&emsp;&emsp;在此类上进行的操作不保证具有同等优先级的元素的顺序。如果需要实施某一排序，那么可以定义自定义类或者比较器，比较器可使用修改键断开主优先级值之间的联系; 

#### DelayQueue<E>
&emsp;&emsp;带有延迟时间的Queue(无界阻塞队列)，其中的元素只有当其指定的延迟时间到了，才能够从队列中获取到该元素,该队列的头部 是延迟期满后保存时间最长的 Delayed 元素。DelayQueue中的元素必须先实现Delayed接口，DelayQueue是一个没有大小限制的队列; 

&emsp;&emsp;应用场景很多，比如对缓存超时的数据进行移除、任务超时处理、空闲连接的关闭等等。