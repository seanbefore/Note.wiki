# 如何显示tf中生成的二维图像
## 生成image后显示：
* 无法在过程中（sess.run(image)之前）显示
* 
*	
		re=sess.run(image)	
	 	imageShow.imageShow(re)
* imageShow.imageShow(image) 为自定义函数：

		import numpy as np
		from PIL import Image
	
		def imageShow(imageShow):
	    	maxValue=np.amax(imageShow)
	    	imageShow=imageShow*(255/maxValue)
	    	imageShow=Image.fromarray(imageShow)	        
	    	imageShow.show()