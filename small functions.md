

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