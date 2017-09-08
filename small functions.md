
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

* name: name 传给这个函数的名字参数；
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

