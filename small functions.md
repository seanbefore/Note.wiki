## 11 tf.variable

一个variable会在调用run()时维护状态，通过创造Variable实例向graph中添加对象  
Variable()产生的Variable对象可以像其他Tensor一样被graph中的OP调用
Variable()构造函数需要初始值，可以是任意类型和值的Tensor，构造后shape和type固定，value可以用一个assign方法设定


    import tensorflow as tf  
	# Create a variable.
	w = tf.Variable(<initial-value>, name=<optional-name>)
	
	# Use the variable in the graph like any Tensor.
	y = tf.matmul(w, ...another variable or tensor...)
	
	# The overloaded operators are available too.
	z = tf.sigmoid(w + y)
	
	# Assign a new value to the variable with `assign()` or a related method.
	w.assign(w + 1.0)
	w.assign_add(1.0)

使用Variable前需要初始化，有两种方法：  

	# Launch the graph in a session.
	with tf.Session() as sess:
	    # Run the variable initializer.
	    sess.run(w.initializer)
	    # ...you now can run ops that use the value of 'w'...

---

	# Add an Op to initialize global variables.
	init_op = tf.global_variables_initializer()
	
	# Launch the graph in a session.
	with tf.Session() as sess:
	    # Run the Op that initializes global variables.
	    sess.run(init_op)
	    # ...you can now run any Op that uses variable values...
* Variable的_init_方法  

		_init__(
		    initial_value=None,
		    trainable=True,
		    collections=None,
		    validate_shape=True,
		    caching_device=None,
		    name=None,
		    variable_def=None,
		    dtype=None,
		    expected_shape=None,
		    import_scope=None,
		    constraint=None
		)
主要几个参数：初始值initial_value，是否可训练trainable，名称name，数据类型dtype  
[Variable#__init__详细内容](https://www.tensorflow.org/versions/master/api_docs/python/tf/Variable#__init__)

## 10 tf.identity

    identity(
	    input,
	    name=None
    )
输出一个和input内容，shape相同的tensor
## 9 tf.equal

    equal(
	    x,
	    y,
	    name=None
    )
返回（x==y）语句在元素级上的真实值

>
x: A Tensor. 类型: half, float32, float64, uint8, int8, int16, int32, int64, complex64, quint8, qint8, qint32, string, bool, complex128.  
y: A Tensor. Must have the same type as x.  
name: A name for the operation (optional).

## 8 tf.histogram_summary
`tf.histogram_summary(tag, values, collections=None, name=None)` 用来生成直方图

*  Outputs a Summary protocol buffer with a histogram
> *  tag: A string Tensor. 0-D. Tag to use for the summary value.  
* values: A float32 Tensor. Any shape. Values to use to build the histogram.  
* collections: Optional list of graph collections keys. The new summary op is added to these collections. Defaults to [GraphKeys.SUMMARIES].  
* name: A name for the operation (optional).



## 7 tf.scalar_summary
`tf.scalar_summary(tags, values, collections=None, name=None)`

*  输入的tags和 values必须具有相同的shape（一个tag对应一个value）
*  为每一对tag和value生成的summary    

    	tags: A 1-D string Tensor. Tags for the summaries.
	    values: A 1-D float32 or float64 Tensor. Values for the summaries.
	    collections: Optional list of graph collections keys. The new summary op is added to these collections. Defaults to [GraphKeys.SUMMARIES].
	    name: A name for the operation (optional).

## 6 tf.summary.scalar

    scalar(
	    name,
	    tensor,
	    collections=None,
	    family=None
    )

返回一个Summary协议的buffer，包含有一个单一的标量值

生成的Summary有一个tensor.proto 包含了input tensor

参数：  

* name： 用来生成node，这个名字也同时是TensorBoard中的级名
* Tensor：包含单个实数值的Tensor
* collections：  graph 集合 keys 的 op list，新的summary op被加到这些集合中，默认是 [GraphKeys.SUMMARIES]
* family：可选的，作为前缀，用来控制面板中使用的tab name

## 5 Graph.name_scope
	name_scope(name)
* 返回一个上下文管理器，可以为op创建分层的name  
* 一个graph维护一个name scope的stack，`with name_scope(...):`语句向stack中加入一个新的name，直到上下文的结束    
参数name为以下类型时可接受：
* string型（不能以‘/’结尾），将创建一个name scope，此中创建的op都被加上 name作为前缀
* 如果是从`with g.name_scope(...) as scope:`语句中捕获的scope，它会被当作absolute scope,使得可以重新进入已经存在的scope
* None或者空string 会将现在的name scope 放到栈顶。
* example： 
 
        with tf.Graph().as_default() as g:
          c = tf.constant(5.0, name="c")
	      assert c.op.name == "c"
	      c_1 = tf.constant(6.0, name="c")
	      assert c_1.op.name == "c_1"
    
	      # Creates a scope called "nested"
	      with g.name_scope("nested") as scope:
		    nested_c = tf.constant(10.0, name="c")
		    assert nested_c.op.name == "nested/c"
    
		    # Creates a nested scope called "inner".
		    with g.name_scope("inner"):
		      nested_inner_c = tf.constant(20.0, name="c")
		      assert nested_inner_c.op.name == "nested/inner/c"
    
		    # Create a nested scope called "inner_1".
		    with g.name_scope("inner"):
		      nested_inner_1_c = tf.constant(30.0, name="c")
		      assert nested_inner_1_c.op.name == "nested/inner_1/c"
    
		      # Treats `scope` as an absolute name scope, and
		      # switches to the "nested/" scope.
		      with g.name_scope(scope):
			    nested_d = tf.constant(40.0, name="d")
			    assert nested_d.op.name == "nested/d"
    
			    with g.name_scope(""):
			      e = tf.constant(50.0, name="e")
			      assert e.op.name == "e"

`with g.name_scope(...) as scope:`语句获得当前scope的name，在变量`scope`中，这个值可以用来命名一个op：

    inputs = tf.constant(...)
    with g.name_scope('my_layer') as scope:
      weights = tf.Variable(..., name="weights")
      biases = tf.Variable(..., name="biases")
      affine = tf.matmul(inputs, weights) + biases
      output = tf.nn.relu(affine, name=scope)
参数 name 的范式为

    [A-Za-z0-9.][A-Za-z0-9_.\\-/]* (for scopes at the root)
    [A-Za-z0-9_.\\-/]* (for other scopes)

## 4 tf.name_scope

别名：`tf.contrib.keras.backend.name_scope`  

    name_scope(
	    name,
	    default_name=None,
	    values=None
    )

* 返回一个在定义python op时使用的上下文管理器
* 此上下文管理器会确保 values 来自于同一个graph，并将这个graph当成默认graph，并在这个graph中添加域名

exmple,定义python op my_op：  

    def my_op(a, b, c, name=None):
      with tf.name_scope(name, "MyOp", [a, b, c]) as scope:
	    a = tf.convert_to_tensor(a, name="a")
	    b = tf.convert_to_tensor(b, name="b")
	    c = tf.convert_to_tensor(c, name="c")
	    # Define some computation that uses `a`, `b`, and `c`.
	    return foo_op(..., name=scope)
参数：  

* name: name 传给这个函数的名字参数；（对于name 的处理详见 graph.name_scope）
* default_name：默认的name，如果参数为None
* values: 传给这个op的tensor 参数 

如果只有values而没有其他参数


## 3 tf.truncated_normal
    truncated_normal(
    	shape,
    	mean=0.0,
    	stddev=1.0,
    	dtype=tf.float32,
    	seed=None,
    	name=None
    )
**生成截尾正态分布的随机数，如果值与参数mean的差大于2倍的stddev（standard devition）就抛弃并选择下一个**

## 2 tf.matmul

    matmul(
	    a,
	    b,
	    transpose_a=False,
	    transpose_b=False,
	    adjoint_a=False,
	    adjoint_b=False,
	    a_is_sparse=False,
	    b_is_sparse=False,
	    name=None
    )
**返回a\*b**

## 1 tf.reduce_mean

    reduce_mean(
    	input_tensor,
	    axis=None,
	    keep_dims=False,
	    name=None,
	    reduction_indices=None
    )

这个函数有几个功能：  

* 在交叉的多维之间计算均值
* 在给定axis上降维1，除非keep_dims为true（此维长度会保留为1）
For example:  

>     # 'x' is [[1., 1.]
    # [2., 2.]]
    tf.reduce_mean(x) ==> 1.5
    tf.reduce_mean(x, 0) ==> [1.5, 1.5]
    tf.reduce_mean(x, 1) ==> [1.,  2.]

