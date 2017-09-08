

### tf.truncated_normal
    truncated_normal(
    	shape,
    	mean=0.0,
    	stddev=1.0,
    	dtype=tf.float32,
    	seed=None,
    	name=None
    )
**生成截尾正态分布的随机数，如果值与参数mean的差大于2倍的stddev（standard devition）就抛弃并选择下一个**

### tf.matmul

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

### tf.reduce_mean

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