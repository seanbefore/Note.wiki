# GitHub markDown编辑小笔记
  
______
## windows推荐使用[markdownPad](http://www.markdownpad.com/)作为本地编辑器，属于轻便型编辑器
____
## Block元素
### 段落和换行  
写段落时，想换行需要在文字末尾 加两个空格且回车  
一个空格 不能换行，只回车不打空格
不能换行
### 标题
标题前面 加 # （# ，## ，### 代表标题大小逐渐减小）
### 引用
>markdown支持在一段前面加>表示引用（email格式）
### 列表
列表就是每行开头加*，+或-
* 用*
+ 用+
- 用-

### 分割线
三个或者更多的*，-，_（星号，连接符，下划线）
***  
___

---  

## span元素
### 链接  
连接有两种inline 和 reference  
inline：用`[文本](链接)`：[seanbefore](https://github.com/seanbefore)  
用两层[]和|，`[[文本|链接]]`：[[user | https://github.com/seanbefore]]
### 强调
强调有两个形式星号和下划线 `*和_`  
**双星强调** *单星强调* __双下环线__ _单下划线_
### code
### 代码块
+ 用 \`  \` 包住每一行代码  
`code `  
    `code_line `   
+ 包住一段：   
`  code   
  
    code2  `   
 
不可行  
### image图片
格式和连接一样,只需在原来的格式前加感叹号   
`![文本](链接)`  
 ![whale](https://avatars1.githubusercontent.com/u/18042583?v=4&u=aac5cc46d82d86521f79f2fd90b2916596754a6e&s=400)

***
## miscellaneous
### 展示实际链接
* 用一对尖括号包装地址，`<address >`like <https://github.com/seanbefore>  

### 用反斜杠打出特殊字符
\* \<> \_

