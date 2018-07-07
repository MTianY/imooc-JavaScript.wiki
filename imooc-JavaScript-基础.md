# JavaScript 基础

### 准备工作

##### 1.如何插入 JS

使用`<script>`标签.在 HTML 网页中插入 JavaScript 代码.

![](http://img.mukewang.com/52e31ea8000149f406440218.jpg)

`<script type="text/javascript"> `表示在`<script></script>`之间的是文本类型(text),JavaScript 是为了告诉浏览器里面的文本是属于 JavaScript 语言.

##### 2.引用外部 JS 文件.

单独创建一个 JavaScript 文件,其后缀一版为`.js`.然后将 JS 代码直接到这个 js 文件中.

**注意**

- 在 JS 文件中,不需要`<script>`标签,直接编写 JavaScript 代码即可.
- JS 文件不能直接运行,需嵌入到 HTML 文件中执行,我们需要在 HTML 中添加如下代码,即可将 JS 文件嵌入 HTML 文件中.

  ```html
  <script src="script.js"></script>
  ```
  
  ![](http://img.mukewang.com/52898b6900018aeb05540284.jpg)
  
##### 3.JS 在页面中的位置

我们可以将 JavaScript 代码放在 html 文件中任何位置.但是我们一般放在网页的 head或者 body 部分.

**放在`<head>`部分**

最常用的方式是在页面中 head 部分防止`<sript>`元素,浏览器解析 head 部分就会执行这个代码,然后才解析页面的其余部分.

**放在`<body>`部分**

JavaScript 代码在网页读取到该语句的时候就会执行.

![](http://img.mukewang.com/52a6ad240001086506440600.jpg)

**注意**

-  javascript作为一种脚本语言可以放在html页面中任何位置，但是浏览器解释html时是按先后顺序的，所以前面的script就先被执行。比如进行页面显示初始化的js必须放在head里面，因为初始化都要求提前进行（如给页面body设置css等）；而如果是通过事件调用执行的function那么对位置没什么要求的

##### 4.JavaScript--语句和符号

JavaScript 语句时发给浏览器的命令.

**每一句 JavaScript 代码格式:`语句`**;

```html
<script type="text/javascript">
    document.write("I");
    document.write("Love");
    document.write("JavaScript");
</script>
```

- 上面有三条JavaScript 语句,每句结束后都有";",按顺序执行语句.

##### 5.变量

用于存储某种/某些数值的存储器.

![](http://img.mukewang.com/52e32dc90001140c04120228.jpg)

**定义变量使用关键字 var. 语法如下:**

```js
var 变量名
```

- 变量名可任意取,弹药遵循命名规则
    - 必须使用字母,下划线或美元符号**开始**. 
    - 使用任意多个英文字母.数字.下划线或者美元符号组成
    - 不能使用 JavaScript 关键词与 JavaScript 保留字.

- 变量要先声明再赋值
- 变量可以重复赋值

##### 6.JavaScript--判断语句(if...else)

##### 7.JavaScript--函数

完成某个特定功能的一组语句,可减少代码量.

**定义一个函数**

```js
function 函数名() {
    函数代码;
}
```

- `function`是定义函数的关键字.

**函数调用**

- 函数定义好后,不能自动执行,所以需要调用它,只需直接在需要的位置写函数就 ok.

![](http://img.mukewang.com/5419430400012de808370459.jpg)

##### 8.JavaScript--输入内容(document.write)

`document.write()`可用于直接向 HTML 输出流写内容.

- 第一种: 输出内容用""括起,直接输入""号内的内容.

```js
<script type="text/javascript">
    document.write("I love");
</script>
```

- 第二种: 通过变量,输出内容

```js
<script type="text/javascript">
    var mystr = "Hello";
    document.write(mystr);
</script>
```

- 第三种: 输出多选内容,内容之间用+号连接.

```js
<script type="text/javascript">
    var mystr="hello";
    document.write("mystr"+"i love");
</script>
```

- 第四种:输出 HTML 标签,并起作用,标签使用""括起来.

```js
<script type="text/javascript">
    var mystr="hello";
    
    document.write(mystr+"<br>");
    document.write("javascript");
</script>
```


