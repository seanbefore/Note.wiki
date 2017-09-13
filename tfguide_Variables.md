# Variables

TensorFlow variable是用来表现程序操作状态最好的方法。

variables是通过tf.Variable类操作，它是一个值可以通过运行op改变的Tensor，并且与Tensor不同的是，它存在与单一的调用session.run上下文之外。tf.Variable存储一个长存的Tensor，特定的ops可以读取修改它的值，并且是可视的

##Creating a Variable  

`my_variable = tf.get_variable("my_variable", [1, 2, 3])` 

生成name为my_variable 。shape为`[1 ，2 ，3]` 的3维tensor 。默认类型为tf.float32 。并且会被`tf.glorot_uniform_initializer`随机初始化。自己可以设定类型和初始化函数:

		my_int_variable = tf.get_variable("my_int_variable", [1, 2, 3], dtype=tf.int32, 
		  initializer=tf.zeros_initializer)


可以使用tensor来初始化，此时自己不可定义shape，按照tensor的shape为准

	other_variable = tf.get_variable("other_variable", dtype=tf.int32, 
	  initializer=tf.constant([23, 42]))


## Variable collections
由于同一个tensorflow程序的不同部分都可能会创建Variable 以统一的方式访问他们是必要的。tensorFlow提供collections 包含已命名的tensors或其他对象，比如Variable实例。

每一个tf.Variable都会默认的被放置在两个collections中，`tf.GraphKeys.GLOBAL_VARIABLES` 表示可被多硬件共享和 `tf.GraphKeys.TRAINABLE_VARIABLES` 表示可计算梯度

如果不想Variable可训练，可以加入另一个集合中，如下：

	my_local = tf.get_variable("my_local", shape=(), 
	collections=[tf.GraphKeys.LOCAL_VARIABLES])

或者设置参数：

	my_non_trainable = tf.get_variable("my_non_trainable", 
                                   shape=(), 
                                   trainable=False)

或者是自己设定的collection 没有必要单独的设置collection 直接将变量添加进一个collection tf会自动生成，my_local是Variable：

	tf.add_to_collection("my_collection_name", my_local)

使用collection：

	tf.get_collection("my_collection_name")

## Device placement

tf可以将Variables同op一样放置在特定的设备上：

	with tf.device("/gpu:1"):
  		v = tf.get_variable("v", [1])

正确的选择设备很重要，`tf.train.replica_device_setter`可以自动的将Variable 放置到parameter server（参数服务器）：
	
	cluster_spec = {
	    "ps": ["ps0:2222", "ps1:2222"],
	    "worker": ["worker0:2222", "worker1:2222", "worker2:2222"]}
	with tf.device(tf.train.replica_device_setter(cluster=cluster_spec)):
	  v = tf.get_variable("v", shape=[20, 20])  # this variable is placed 
	                                            # in the parameter server
	                                            # by the replica_device_setter

## Initializing variables

使用前必须初始化，高级框架会自动初始化，低级接口需要自己初始化。

`tf.global_variables_initializer()`返回一个op，用来初始化`tf.GraphKeys.GLOBAL_VARIABLES`中所有的Variables：

	session.run(tf.global_variables_initializer())
	# Now all variables are initialized.

使用自己的初始化方法：

	session.run(my_variable.initializer)

检查未被初始化的Variable;

	print(session.run(tf.report_uninitialized_variables()))

如果Variable之间有相互依赖关系，最好使用下面的方法，表示依赖关系，否则可能在初始化时发生错误：（被依赖者未被初始化）

	v = tf.get_variable("v", shape=(), initializer=tf.zeros_initializer())
	w = tf.get_variable("w", initializer=v.initialized_value() + 1)

## Using variables

使用和一般的tensor一样： 
 
	v = tf.get_variable("v", shape=(), initializer=tf.zeros_initializer())
	w = v + 1  # w is a tf.Tensor which is computed based on the value of v.
	           # Any time a variable is used in an expression it gets automatically
	           # converted to a tf.Tensor representing its value.

给Variable赋值，使用`assign, assign_add`或者 `tf.Variable` 类：

	v = tf.get_variable("v", shape=(), initializer=tf.zeros_initializer())
	assignment = v.assign_add(1)
	tf.global_variables_initializer().run()
	assignment.run()

可以用`tf.train.Optimizer`根据计算梯度更新值

	v = tf.get_variable("v", shape=(), initializer=tf.zeros_initializer())
	assignment = v.assign_add(1)
	with tf.control_dependencies([assignment]):
	  w = v.read_value()  # w is guaranteed to reflect v's value after the
	                      # assign_add operation.

## Sharing variables

两种共享方式：
> 
Explicitly passing tf.Variable objects around.  
>
Implicitly wrapping tf.Variable objects within  tf.variable_scope objects.

Variable scope可以帮助控制在调用方法时Variable的重用：

	def conv_relu(input, kernel_shape, bias_shape):
    # Create variable named "weights".
    weights = tf.get_variable("weights", kernel_shape,
        initializer=tf.random_normal_initializer())
    # Create variable named "biases".
    biases = tf.get_variable("biases", bias_shape,
        initializer=tf.constant_initializer(0.0))
    conv = tf.nn.conv2d(input, weights,
        strides=[1, 1, 1, 1], padding='SAME')
    return tf.nn.relu(conv + biases)


问题：

	input1 = tf.random_normal([1,10,10,32])
	input2 = tf.random_normal([1,20,20,32])
	x = conv_relu(input1, kernel_shape=[5, 5, 1, 32], bias_shape=[32])
	x = conv_relu(x, kernel_shape=[5, 5, 32, 32], bias_shape = [32])  # This fails.
	
	两个函数中的Variable重名了！

使用 scope：

	with tf.variable_scope("model"):
	  output1 = my_image_filter(input1)
	with tf.variable_scope("model", reuse=True):
	  output2 = my_image_filter(input2)

或使用`scope.reuse_variables()` 触发reuse

	with tf.variable_scope("model") as scope:
	  output1 = my_image_filter(input1)
	  scope.reuse_variables()
	  output2 = my_image_filter(input2)

使用已有的scope初始化Variable

	with tf.variable_scope("model") as scope:
	  output1 = my_image_filter(input1)
	with tf.variable_scope(scope, reuse=True):
	  output2 = my_image_filter(input2)