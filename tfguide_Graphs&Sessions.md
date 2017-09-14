# Graphs and Sessions
tf 使用dataflow graph来表示计算在op之间的依赖性。在这个模型里可以定义dataflow图，创建session，在设备上运行部分图中的计算。

此教程适合使用低级接口的用户，高级接口的例如estimator已经将这部分对用户屏蔽了。

## Why dataflow graphs?

![](https://www.tensorflow.org/images/tensors_flowing.gif) 

 dataflow是并行计算的常用模型。

tf使用的dataflow的优势：

* 并行计算简单
* 分布式执行
* 编译出优秀代码
* 可移植性强

## What is a tf.Graph?

tf.Graph 包含两种相关信息：

* Graph结构
像是编码，它传递一些有用的信息而不是源码包含的全部信息。

* Graph collections
`tf.add_to_collection and tf.get_collection` 使得可以关联对象序列和key，并在后续使用。并在使用`tf.train.Saver or tf.train.Optimizer`时会使用到collections

## Building a tf.Graph

在创建tensor Variable 或者op时，这些会加入默认的Graph中。大多数程序都是用默认graph。

调用API仅仅是把op和tensor加入图中，并没有实际计算，要在session中计算。

## Naming operations

Graph会自动给op命名，但是指定name更好
> 
tf.constant(42.0, name="answer") creates a new tf.Operation named "answer" and returns a tf.Tensor named "answer:0"

如果name “answer”已经存在，tf会自动在name后面加“_1”“_2”来保证独特性。

`tf.name_scope `可以加前缀

example： 

	 c_0 = tf.constant(0, name="c")  # => operation named "c"
	
	# Already-used names will be "uniquified".
	c_1 = tf.constant(2, name="c")  # => operation named "c_1"
	
	# Name scopes add a prefix to all operations created in the same context.
	with tf.name_scope("outer"):
	  c_2 = tf.constant(2, name="c")  # => operation named "outer/c"
	
	  # Name scopes nest like paths in a hierarchical file system.
	  with tf.name_scope("inner"):
	    c_3 = tf.constant(3, name="c")  # => operation named "outer/inner/c"
	
	  # Exiting a name scope context will return to the previous prefix.
	  c_4 = tf.constant(4, name="c")  # => operation named "outer/c_1"
	
	  # Already-used name scopes will be "uniquified".
	  with tf.name_scope("inner"):
	    c_5 = tf.constant(5, name="c")  # => operation named "outer/inner_1/c"

* tf.Tensor 对象会在被op生成之后被含蓄的命名：`"<OP_NAME>:<i>"`:
> 
`"<OP_NAME>"` is the name of the operation that produces it.  
`"<i>"` is an integer representing the index of that tensor among the operation's outputs.

## Placing operations on different devices

tf.device可以分配设备

`/job:<JOB_NAME>/task:<TASK_INDEX>/device:<DEVICE_TYPE>:<DEVICE_INDEX>`

> * `<JOB_NAME>` is an alpha-numeric string that does not start with a number.
> 
* `<DEVICE_TYPE>` is a registered device type (such as GPU or CPU).
* 
`<TASK_INDEX>` 非负整数，代表job中的task
* `<DEVICE_INDEX>` is a non-negative integer representing the index of the device, for example, to distinguish between different GPU devices used in the same process.

	# Operations created outside either context will run on the "best possible"
	# device. For example, if you have a GPU and a CPU available, and the operation
	# has a GPU implementation, TensorFlow will choose the GPU.
	weights = tf.random_normal(...)
	
	with tf.device("/device:CPU:0"):
	  # Operations created in this context will be pinned to the CPU.
	  img = tf.decode_jpeg(tf.read_file("img.jpg"))
	
	with tf.device("/device:GPU:0"):
	  # Operations created in this context will be pinned to the GPU.
	  result = tf.matmul(weights, img)

分布式:

	with tf.device("/job:ps/task:0"):
	  weights_1 = tf.Variable(tf.truncated_normal([784, 100]))
	  biases_1 = tf.Variable(tf.zeroes([100]))
	
	with tf.device("/job:ps/task:1"):
	  weights_2 = tf.Variable(tf.truncated_normal([100, 10]))
	  biases_2 = tf.Variable(tf.zeroes([10]))
	
	with tf.device("/job:worker"):
	  layer_1 = tf.matmul(train_batch, weights_1) + biases_1
	  layer_2 = tf.matmul(train_batch, weights_2) + biases_2

` tf.train.replica_device_setter`可以对不同的op或者对象进行设置： 

	with tf.device(tf.train.replica_device_setter(ps_tasks=3)):
	  # tf.Variable objects are, by default, placed on tasks in "/job:ps" in a
	  # round-robin fashion.
	  w_0 = tf.Variable(...)  # placed on "/job:ps/task:0"
	  b_0 = tf.Variable(...)  # placed on "/job:ps/task:1"
	  w_1 = tf.Variable(...)  # placed on "/job:ps/task:2"
	  b_1 = tf.Variable(...)  # placed on "/job:ps/task:0"
	
	  input_data = tf.placeholder(tf.float32)     # placed on "/job:worker"
	  layer_0 = tf.matmul(input_data, w_0) + b_0  # placed on "/job:worker"
	  layer_1 = tf.matmul(layer_0, w_1) + b_1     # placed on "/job:worker"

## Tensor-like objects
为了方便，很多方法接受Tensor-like objects而不是tf.Tensor，使用`tf.convert_to_tensor`可以把它们转化为tensor。Tensor-like objects有以下集中类型：

> tf.Tensor  
tf.Variable    
numpy.ndarray  
list (and lists of tensor-like objects)  
Scalar Python types: bool, float, int, str  

## Executing a graph in a tf.Session（详细见页底）
低级API中： 

	# Create a default in-process session.
	with tf.Session() as sess:
	  # ...
	
	# Create a remote session.
	with tf.Session("grpc://example.org:2222"):
	  # ...

Session拥有资源，且会自己关闭，不用with语句需要自行关闭

`tf.Session.__init__` 接受3个可选参数;  

*  target：可指定远程设备，否则只使用local machine的设备
*  graph ：默认绑定到默认的graph上，多个graph时，可指定graph
*  config：可制定协议来控制session行为：
	*  allow_soft_placement：True时采用软策略，忽略cpu only 的指示
	*  cluster_def：分布式TensorFlow中指定 使用的机器
	*  graph_options.optimizer_options：指定最优化的方法
	*  gpu_options.allow_growth：改变gpu内存分配方式

## Using tf.Session.run to execute operations

tf.Session.run 是运行op，计算tensor的主要机制，可以传递多个op和tensor，tf.Session.run会运行依赖的op

tf.Session.run 也接受字典式输入（一般是placeholder tensors 的map），(typically Python scalars, lists, or NumPy arrays) 
 
	# Define a placeholder that expects a vector of three floating-point values,
	# and a computation that depends on it.
	x = tf.placeholder(tf.float32, shape=[3])
	y = tf.square(x)
	
	with tf.Session() as sess:
	  # Feeding a value changes the result that is returned when you evaluate `y`.
	  print(sess.run(y, {x: [1.0, 2.0, 3.0]})  # => "[1.0, 4.0, 9.0]"
	  print(sess.run(y, {x: [0.0, 0.0, 5.0]})  # => "[0.0, 0.0, 25.0]"
	
	  # Raises `tf.errors.InvalidArgumentError`, because you must feed a value for
	  # a `tf.placeholder()` when evaluating a tensor that depends on it.
	  sess.run(y)
	
	  # Raises `ValueError`, because the shape of `37.0` does not match the shape
	  # of placeholder `x`.
	  sess.run(y, {x: 37.0})

运行时信息：
	y = tf.matmul([[37.0, -23.0], [1.0, 4.0]], tf.random_uniform([2, 2]))
	
	with tf.Session() as sess:
	  # Define options for the `sess.run()` call.
	  options = tf.RunOptions()
	  options.output_partition_graphs = True
	  options.trace_level = tf.RunOptions.FULL_TRACE
	
	  # Define a container for the returned metadata.
	  metadata = tf.RunMetadata()
	
	  sess.run(y, options=options, run_metadata=metadata)
	
	  # Print the subgraphs that executed on each device.
	  print(metadata.partition_graphs)
	
	  # Print the timings of each operation that executed.
	  print(metadata.step_stats)

## Visualizing your graph 略

## Programming with multiple graphs
很多时候需要用多个graph，比如训练和测试。

定义新的op：

	g_1 = tf.Graph()
	with g_1.as_default():
	  # Operations created in this scope will be added to `g_1`.
	  c = tf.constant("Node in g_1")
	
	  # Sessions created in this scope will run operations from `g_1`.
	  sess_1 = tf.Session()
	
	g_2 = tf.Graph()
	with g_2.as_default():
	  # Operations created in this scope will be added to `g_2`.
	  d = tf.constant("Node in g_2")
	
	# Alternatively, you can pass a graph when constructing a `tf.Session`:
	# `sess_2` will run operations from `g_2`.
	sess_2 = tf.Session(graph=g_2)
	
	assert c.graph is g_1
	assert sess_1.graph is g_1
	
	assert d.graph is g_2
	assert sess_2.graph is g_2

查询：

	# Print all of the operations in the default graph.
	g = tf.get_default_graph()
	print(g.get_operations())
___

[API:session](https://www.github.com/seanbefore/Note/wiki/tf.session)