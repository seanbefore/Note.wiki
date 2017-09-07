## session
session是用来运行tf op的类，它将需运行的op和需计算的tensor封装到一个环境中
    
* 一个session包含很多资源，比如变量常量等；使用完变量之后需要释放资源，有两种办法：  
>     #Using the `close()` method.  
    sess = tf.Session()  
    sess.run(...)  
    sess.close()  
    
>     #Using the context manager.  
    with tf.Session() as sess:  
    sess.run(...)

* ConfigProto 提供了一些配置选项
* 一个graph可以用在多个session中，反之不可
> If you are using more than one graph (created with tf.Graph() in the same process, you will have to use different sessions for each graph, but each graph can be used in multiple sessions

* 自己创建的session，设置为默认（创建看API）
>      c = tf.constant(..)  
     sess = tf.Session()  
     with sess.as_default():  
       assert tf.get_default_session() is sess  
       print(c.eval())
The as_default context manager does not close the session when you exit the context, and you must close the session explicitly. 
 
>   	sess.close()

使用 `with tf.Session()`创建的session会自动关闭

* partial_run  部分运行
 
>     partial_run(  
    	handle,  
       	fetches,  
    feed_dict=None  )

***
>     a = array_ops.placeholder(dtypes.float32, shape=[])
    b = array_ops.placeholder(dtypes.float32, shape=[])
    c = array_ops.placeholder(dtypes.float32, shape=[])
    r1 = math_ops.add(a, b)
    r2 = math_ops.multiply(r1, c)
    
>     h = sess.partial_run_setup([r1, r2], [a, b, c])
    res = sess.partial_run(h, r1, feed_dict={a: 1, b: 2})
    res = sess.partial_run(h, r2, feed_dict={c: res})

* run  
>     run(
    fetches,
    feed_dict=None,
    options=None,
    run_metadata=None
    )  
  
运行op,且计算fetch中的tensor，run方法进行一轮（one step）运算，通过执行必要的graph fragment来执行每一个op和fetches中tensor，用feed_dict的值替换相关input中的值。  

*fetches*  参数的类型可以为多种  
te.op 的抓取值为none；  
tf.tensor的抓取值为一个numpy ndarray；
以及：
>A tf.SparseTensor. The corresponding fetched value will be a tf.SparseTensorValue containing the value of that sparse tensor.  
A get_tensor_handle op. The corresponding fetched value will be a numpy ndarray containing the handle of that tensor.  
A string which is the name of a tensor or operation in the graph.  

The value returned by run() has the same shape as the fetches argument:  
Example:

       a = tf.constant([10, 20])
       b = tf.constant([1.0, 2.0])
       # 'fetches' can be a singleton
       v = session.run(a)
       # v is the numpy array [10, 20]
       # 'fetches' can be a list.
       v = session.run([a, b])
       # v is a Python list with 2 numpy arrays: the 1-D array [10, 20] and the
       # 1-D array [1.0, 2.0]
       # 'fetches' can be arbitrary lists, tuples, namedtuple, dicts:
       MyData = collections.namedtuple('MyData', ['a', 'b'])
       v = session.run({'k1': MyData(a, b), 'k2': [b, a]})
       # v is a dict with
       # v['k1'] is a MyData namedtuple with 'a' (the numpy array [10, 20]) and
       # 'b' (the numpy array [1.0, 2.0])
       # v['k2'] is a list with the numpy array [1.0, 2.0] and the numpy array
       # [10, 20].

*feed_dict*

feed_dict参数允许调用时覆盖途中tensor的值，feed_dict中的每一个key可以是以下形式：  
如果是key是tf.tensor，值可以是`a Python scalar, string, list, or numpy ndarray that can be converted to the same dtype as that tensor`  
如果key是 tf.placeholder, 值的shape应该和key一样  
其他： 
>If the key is a tf.SparseTensor, the value should be a tf.SparseTensorValue.  
If the key is a nested tuple of Tensors or SparseTensors, the value should be a nested tuple with the same structure that maps to their corresponding values as above.