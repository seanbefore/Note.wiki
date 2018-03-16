# Tensors

TensorFlow是一个定义和运行计算的框架，计算主体就是tensors。TensorFlow中的tensors就是n维基本数据类型是数组。

TensorFlow程序中主要计算和传送的对象就是tf.Tensor，TensorFlow程序运行前首先要定义一个包含tf.Tensor对象的graph，graph描述了tensor之间如何依赖，计算；然后运行部分或全部graph来获取想要的值。

tf.Tensor的属性：

* a data type (float32, int32, or string, for example)
* 
a shape

tensor中的每一个element类型已知且相同。shape（维数和每一维的size）可只确定部分。大多数op（operation）输出tensor的shape已知（输入shape已知），一些情况运行时才知道。

有一些特殊的tensors:

* tf.Variable
* tf.Constant
* tf.Placeholder
* tf.SparseTensor

除了tf.Variable 其他tensor都是不变的

## Rank
tf.Tensor 的Rank 是它的维数，TensorFlow中的每一个rank对应不同的数学实体
> 
	Rank	Math entity  
	0	Scalar (magnitude only)  
	1	Vector (magnitude and direction)  
	2	Matrix (table of numbers)  
	3	3-Tensor (cube of numbers)  
	n	n-Tensor (you get the idea)   

* **Rank 0** 

		mammal = tf.Variable("Elephant", tf.string)
		ignition = tf.Variable(451, tf.int16)
		floating = tf.Variable(3.14159265359, tf.float64)
		its_complicated = tf.Variable((12.3, -4.85), tf.complex64)

	* Tensorflow中的string是一个单独的item而不是字符序列

* **Rank 1** 

		mystr = tf.Variable(["Hello"], tf.string)
		cool_numbers  = tf.Variable([3.14159, 2.71828], tf.float32)
		first_primes = tf.Variable([2, 3, 5, 7, 11], tf.int32)
		its_very_complicated = tf.Variable([(12.3, -4.85), (7.5, -6.23)], tf.complex64)

* **Rank 2**   
	至少一行一列

		mymat = tf.Variable([[7],[11]], tf.int16)
		myxor = tf.Variable([[False, True],[True, False]], tf.bool)
		linear_squares = tf.Variable([[4], [9], [16], [25]], tf.int32)
		squarish_squares = tf.Variable([ [4, 9], [16, 25] ], tf.int32)
		rank_of_squares = tf.rank(squarish_squares)
		mymatC = tf.Variable([[7],[11]], tf.int32)


更高rank的tensor包含了n维数组，图像处理中很多4维的tensor。每一维代表每个batch中的样例数，图像宽度，图像高度，图像通道数：

	my_image = tf.zeros([10, 299, 299, 3])  # batch x height x width x color	

### 获取rank
	
	r = tf.rank(my3d)
	# After the graph runs, r will hold the value 3.

获取Tensor的slice（片段）  

rank 0 无

rank 1 单一索引获得number ，索引也可以是标量tensor，以动态的获取元素 

    my_scalar = my_vector[2]


rank 2 传递两个索引获得一个标量或者一个索引获得子向量

	my_scalar = my_matrix[1, 2]

	my_row_vetor = my_matrix[2]
	my_column_vector = my_matrix[:, 3]

**：语法是python中的片段机制“保持这一维不变”，用于获得子向量子矩阵等**

## shape
tensor的shape是每一维元素的数目，tensorFlow在创建graph时自动推断shapes，这些推断出的shape的rank可能已知或未知，rank已知，每一维的大小也可能不确定。

	Rank	Shape	Dimension number	Example
	0	[]	0-D	A 0-D tensor. A scalar.
	1	[D0]	1-D	A 1-D tensor with shape [5].
	2	[D0, D1]	2-D	A 2-D tensor with shape [3, 4].
	3	[D0, D1, D2]	3-D	A 3-D tensor with shape [1, 4, 3].
	n	[D0, D1, ... Dn-1]	n-D	A tensor with shape [D0, D1, ... Dn-1].

### 获取shape

	zeros = tf.zeros(tf.shape(my_matrix)[1])

### 改变shape（reshape）

	rank_three_tensor = tf.ones([3, 4, 5])
	matrix = tf.reshape(rank_three_tensor, [6, 10])  # Reshape existing content into
	                                                 # a 6x10 matrix
	matrixB = tf.reshape(matrix, [3, -1])  #  Reshape existing content into a 3x20
	                                       # matrix. -1 tells reshape to calculate
	                                       # the size of this dimension.
	matrixAlt = tf.reshape(matrixB, [4, 3, -1])  # Reshape existing content into a
	                                             #4x3x5 tensor
	
	# Note that the number of elements of the reshaped Tensors has to match the
	# original number of elements. Therefore, the following example generates an
	# error because no possible value for the last dimension will match the number
	# of elements.
	yet_another = tf.reshape(matrixAlt, [13, 2, -1])  # ERROR!

## 数据类型

一个tensor不能包含多个数据类型，但是可以将任意的数据结构序列化并存储

	# Cast a constant integer tensor into floating point.
	float_tensor = tf.cast(tf.constant([1, 2, 3]), dtype=tf.float32)

Tensor.dtype可以查询数据的类型  
如果创建tensor时没有给出datatype，TensorFlow会自动选择可以代表这个数据的类型

## tensor的值


Tensor.eval是最简单的方法：

	constant = tf.constant([1, 2, 3])
	tensor = constant * constant
	print tensor.eval()

这个方法只在tf.Session活跃时有用，返回内容和tensor相同numpy array

	p = tf.placeholder(tf.float32)
	t = p + 1.0
	t.eval()  # This will fail, since the placeholder did not get a value.
	t.eval(feed_dict={p:2.0})  # This will succeed because we're feeding a value
	                           # to the placeholder.

可以打开一个session后获取tensor的值后在session外使用：

	shape=tf.shape(weights)
    length=shape[0]
    with tf.Session().as_default():
        length=length.eval()
    for i in range(0,length):
		...

如果用到队列，在查看任何tensor值前，首先要调用`tf.train.start_queue_runners`

## 打印Tensors

	t = <<some tensorflow operation>>
	print t  # This will print the symbolic tensor when the graph is being built.
	         # This tensor does not have a value in this context.
这段代码打印对象而不是值

	t = <<some tensorflow operation>>
	tf.Print(t, [t])  # This does nothing
	t = tf.Print(t, [t])  # Here we are using the value returned by tf.Print
	result = t + 1  # Now when result is evaluated the value of `t` will be printed.

想正确使用tf.Print，它的返回值必须要被使用
> TensorFlow provides the tf.Print operation, which returns its first tensor argument unchanged while printing the set of tf.Tensors it is passed as the second argument.
> When you evaluate result you will evaluate everything result depends upon. Since result depends upon t, and evaluating t has the side effect of printing its input (the old value of t), t gets printed.