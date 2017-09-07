## interactiveSession

interactiveSession是一个用在交互式环境中的 session，与常规session唯一的不同是它在构造时将自己置为默认session  
 tf.Tensor.eval 和 tf.Operation.run 将使用这个session运行op；这在交互环境下是便利的，因为它不需要显式地传递session对象来运行op  
example：  
>        sess = tf.InteractiveSession()  
    a = tf.constant(5.0)  
    b = tf.constant(6.0)
    c = a * b
    # We can just use 'c.eval()' without passing 'sess'  
    print(c.eval())  
    sess.close()  

在with 语句下 常规session也可以实现相同的效果
>     a = tf.constant(5.0)
    b = tf.constant(6.0)
    c = a * b
    with tf.Session():
      # We can also use 'c.eval()' here.
      print(c.eval())

