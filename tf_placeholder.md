## tf.placeholder
> slice & shape
> 
> slice_choice=tf.placeholder(tf.int16)
> 
> shape=tf.placeholder(tf.int32,(3))

至少且必须要传入类型，对于在传入前无法确定的类型，可以传入路径后使用tf.read_file读取。