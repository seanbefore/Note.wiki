# Saving and Restoring

## Saving and restoring variables

tf.train.Saver类提供保存和恢复Variable的方法；构造方法向graph中的部分（list）或者全部Variables添加保存和恢复的方法。

tf将Variable保存到二进制的checkpoint文件中，建立Variable和name的映射。

### Saving variables
tf.train.Saver()创建一个Saver来管理model中所有的Variable，tf.train.Saver.save 方法将Variables保存进一个节点文件中。

	# Create some variables.
	v1 = tf.get_variable("v1", shape=[3], initializer = tf.zeros_initializer)
	v2 = tf.get_variable("v2", shape=[5], initializer = tf.zeros_initializer)
	
	inc_v1 = v1.assign(v1+1)
	dec_v2 = v2.assign(v2-1)
	
	# Add an op to initialize the variables.
	init_op = tf.global_variables_initializer()
	
	# Add ops to save and restore all the variables.
	saver = tf.train.Saver()
	
	# Later, launch the model, initialize the variables, do some work, and save the
	# variables to disk.
	with tf.Session() as sess:
	  sess.run(init_op)
	  # Do some work with the model.
	  inc_v1.op.run()
	  dec_v2.op.run()
	  # Save the variables to disk.
	  save_path = saver.save(sess, "/tmp/model.ckpt")
	  print("Model saved in file: %s" % save_path)

### Restoring variables

tf.train.Saver.restore 可以从节点文件中恢复变量，可以根据name查找

	tf.reset_default_graph()
	
	# Create some variables.
	v1 = tf.get_variable("v1", shape=[3])
	v2 = tf.get_variable("v2", shape=[5])
	
	# Add ops to save and restore all the variables.
	saver = tf.train.Saver()
	
	# Later, launch the model, use the saver to restore variables from disk, and
	# do some work with the model.
	with tf.Session() as sess:
	  # Restore variables from disk.
	  saver.restore(sess, "/tmp/model.ckpt")
	  print("Model restored.")
	  # Check the values of the variables
	  print("v1 : %s" % v1.eval())
	  print("v2 : %s" % v2.eval())

###　Choosing which variables to save and restore

如果不向tf.train.Saver()传参，Saver会处理graph中所有的Variable，按照存储的名字存储。

存储和恢复部分Variable很有用，比如要把5层网络的参数应用在新的6层网络时。

	tf.reset_default_graph()
	# Create some variables.
	v1 = tf.get_variable("v1", [3], initializer = tf.zeros_initializer)
	v2 = tf.get_variable("v2", [5], initializer = tf.zeros_initializer)
	
	# Add ops to save and restore only `v2` using the name "v2"
	saver = tf.train.Saver({"v2": v2})
	
	# Use the saver object normally after that.
	with tf.Session() as sess:
	  # Initialize v1 since the saver will not.
	  v1.initializer.run()
	  saver.restore(sess, "/tmp/model.ckpt")
	
	  print("v1 : %s" % v1.eval())
	  print("v2 : %s" % v2.eval())