# JavaScript 进阶

### 1. JS 基础语法

##### 1.什么是变量

变量是用来存储某种/某些数值的存储器.

##### 2.变量命名

**命名规则**

- 必须以字母/下划线或美元符号开头.
    - 后面可以跟字母,下划线,美元符号和数字.
    - 注意不能用数字开头.
- 变量名区分大小写
- 不允许使用 JavaScript 关键字和保留字做变量名.

![](http://img.mukewang.com/529c07c000014f5103080447.jpg)

##### 3.变量声明

```js
声明变量语法: var 变量名;
``` 

变量假设是一个盒子, `var`就相当于找盒子的动作,在 JavaScript 中是关键字(即保留字),这个关键字的作用是声明变量,并未"变量"准备位置(即内存).

```js
var mynum;
```

- 可以同时声明多个变量,用逗号隔开

```js
var num1, num2;
```

**注意**

- 变量也可以不声明,直接使用,但为了规范,需要先声明,然后使用.

##### 4.变量赋值

使用`"="`号给变量存储内容.

```js
var munum = 5;
```

##### 5.表达式

表达式指具有一定的值,用操作符把常数和变量连接起来的代数式.**一个表达式可以包含常数或者变量**.

![](http://img.mukewang.com/52b9227d0001acc703000174.jpg)

##### 6. "+"号操作符

操作符是用于在 JavaScript 中指定一定动作的符号.

- 操作符
    - 下面`"="`和`"+"`都是操作符. 

```js
sum = numa + numb;
```

- `"+"`操作符
    - 在 JavaScript 中,"+" 不只代表加法,还可以连接两个字符串.如

    ```js
    myString = "Java" + "Script";
    ```
    
##### 7.自加1和自减1 ("++"和"--")

```js
mynum = 10;
mynum++; // 等同于: mynum = mynum + 1;
munum--; // 等同于: mynum = mynum - 1;
```

##### 8.比较操作符.

比较后得值为真(true)和假(false)
 
![](http://img.mukewang.com/532a3c150001c65802010207.jpg)

##### 9."逻辑与"操作符

```js
&&
```

- 同真为真,一假为假

![](http://img.mukewang.com/52a16f880001d27803770180.jpg)


##### 10."逻辑或"操作符

```js
||
```

- 一真为真

![](http://img.mukewang.com/530a9d2b0001a33e03770178.jpg)

##### 11."逻辑非"操作符

- 非真即假.非假即真

```js
!
```

![](http://img.mukewang.com/52a1760c000159a702330111.jpg)

##### 12.操作符优先级

`算术操作符 -> 比较操作符 -> 逻辑操作符 -> "="赋值符号`

### 2.数组

##### 1.什么是数组?

数组是一个值的集合,每个值都有一个索引号,从0开始,每个索引都有一个相应的值,根据需要添加更多数值.

![](http://img.mukewang.com/52c9ff5c0001085a05460266.jpg)

##### 2.如何创建数组

```js
var myArray = new Array();
```

![](http://img.mukewang.com/52ca004b0001c81103980228.jpg)

- 我们创建数组时,还可以为数组指定长度,长度可任意指定.

```js
// 创建数组,存储 8个数据.
var myArray = new Array(8);
```

##### 3.数组赋值

**数组的表达方式:**

```js
第一步: 创建数组 
var myArr = new Array();

第二步: 给数组赋值 
myArr[1] = "张三";
myArr[2] = "lisi";
```
##### 4.向数组增加一个新元素

![](http://img.mukewang.com/52ca00eb0001dd4805120199.jpg)

使用下一个未用的索引.任何时刻可以不断向数组增加新元素.

```js
myArray[5] = 88;
```

##### 5.使用数组元素

通过索引号拿数组元素

##### 6.数组属性 length

length 表示数组的长度.即数组中元素的个数.

```js
myArray.length;
```

##### 7.二维数组

- 一维数组表示方式:

```js
myArray[];
```

- 二维数组表示方式:

```js
myArray[][];
```

**二维数组定义方法**

- 方法一

```js
// 1.先声明一维数组
var myArr = new Array();
// 2.一维数组长度为2
for(var i=0; i<2; i++) {

    // 3.再声明二维数组
    myArr[i]= new Array();
    
    // 4.二维长度为3
    for(var j=0;j<3;j++){
        // 5.赋值,每个数组元素的值为 i+j;
        myArr[i][j]=i+j;
    }
}
```

![](http://img.mukewang.com/537957a20001c24c03200210.jpg)


- 方法二

```js
var myArr = [[0,1,2][1,2,3]];
```

- 方法三,赋值

```js
// 将5的值传入到数组中,覆盖原有值.
myArr[0][1] = 5;
// 说明: myArr[0][1], 0表示表的行, 1表示表的列.
```

### 三.流程控制语句

##### 1.做判断(if 语句)

##### 2.二选一(if...else 语句)

##### 3.多重判断(if...else 嵌套语句)

##### 4.多种选择(switch 语句)

##### 5.重复重复(for 循环)

##### 6.反反复复(while 循环)

##### 7.来来回回(Do...while 循环)

do...while 和 while 基本相同,但是它保证循环体**至少被执行一次**,因为它是先执行代码,后判断条件.

##### 8.退出循环 break

在 while,for,do...while,while 循环中使用 break 语句退出当前循环,直接执行后面的代码.

##### 9.继续循环 continue

continue 的作用是仅仅跳过本次循环,而整个循环体继续执行.

### 四.函数

##### 1.定义函数

```js
function 函数名() {

}
```

- function
    - 定义函数的关键字

##### 2.函数调用

函数定义好之后,不能自动执行的,需要调用它.直接在需要的位置写函数名.

**第一种情况: 在`<script>`标签内调用**

```js
<script type="text/javascript">
    function add2() {
        sum = 1+1;
        alert(sum);
    }
    
    // 调用函数,直接写函数名
    add2();
</script>
``` 

**第二种情况: 在 HTML 文件中调用,如通过点击按钮后调用定义好的函数.**

```html
<html>

<head>
<script type="text/javascript">
    function add2() {
        sum = 5+6;
        alert(sum);
    }
</script>
</head>

<body>
    <form>
    
        // 按钮, onclick 点击事件,直接写函数名
        <input type="button" value="click it" onclick="add2()">
    </form>
</body>

</html>
```

##### 3.有参数的函数

```js
function add2(参数1,参数2) {
    
}
```

##### 4.返回值的函数

```js
function add(x,y) {
    sum = x + y;
    return sum;
}
```

### 五.事件响应,让网页交互

##### 1.什么是事件?

![](http://img.mukewang.com/53e198540001b66404860353.jpg)

##### 2.鼠标点击事件(`onclick`)

##### 3.鼠标经过事件(`onmouseover`)

鼠标移到一个对象上时,该对象就触发`onmouseover`事件,并执行`onmouseover`事件调用的程序.

##### 4.鼠标移开事件(`onmouseout`)

##### 5.光标聚焦事件(`onfocus`)

当网页中的对象获得聚点时,执行`onfocus`调用的程序就会被执行.

##### 6.失焦事件(`onblur`)

##### 7.内容选中事件(`onselect`)

##### 8.文本框内容改变事件(`onchange`)

##### 9.加载事件(`onload`)

网页加载完成后,立即发生,同时执行被调用的程序.

**注意**

- 1.加载页面时,触发`onload`事件,事件写在`<body>`标签内.

##### 10.卸载事件(`onunload`)

当用户退出页面时(页面关闭,页面刷新等),触发`onunload`事件.

### 六. JavaScript 内置对象

##### 1.什么是对象?

JavaScript 中所有事物都是对象,每个对象带有**属性**和**方法**.

- **对象的属性**
    - 反映该对象某些特定的性质的 
- **对象的方法**
    - 能够在对象上执行的动作.

JavaScript 提供多个内建对象,如 String. Date. Array 等等,使用对象前先定义,如下使用数组对象

```js
// 使用 new 关键字定义对象
var objectName = new Array();

// 或者
var objectName = [];
```

**访问对象属性的方法**

```js
objectName.propertyName
```

**访问对象的方法**

```js
objectName.methodName
```

##### 2.Date 日期对象

日期对象可以存储任意一个日期,并且可以精确到毫秒数(1/1000秒).

定义一个时间对象

```js
var Udate = new Date();
```

**注意**:使用关键字 new, Date() 的首字母必须大写.

- 自定义日期的初始值

```js
var d = new Date(2012, 10, 1);
或
var d = new Date('Oct 1, 2012');
```

![](http://img.mukewang.com/555c650d0001ae7b04180297.jpg)

##### 3.返回/设置年份方法

`get/setFullYear()` 返回/设置年份,用四位数表示.

```js
var mydate = new Date();
// 输出当前时间
document.write(mydate+"<br>");

// 输出当前年份
documetn.write(mydate.getFullYear()+"<br>");

// 设置年份
mydate.setFullYear(81);
// 输出年份被设定为 0081年
document.write(mydate+"<br>");
```

##### 4.返回星期方法

`getDay()`返回星期,返回的0~6. 0代表周日.如果要返回相对应的"星期",荣国数组完成,代码如下

```js
<script type="text/javascript">

    var mydate = new Date();
    var weekday = ["星期日","星期一","星期二","星期三","星期四","星期五","星期六",];
    
    var mynum = mydate.getDay();
    
    // 输出 getDay() 获取值
    document.write(mydate.getDay());
    document.write("今天是:"+weekday[mynum]);

</script>
```

##### 5.返回/设置时间方法

`get/setTime()`.单位毫秒数.

如果将目前日期对象的时间推迟1小时,代码如下

```js
<script type="text/javascript">
    var mydate = new Date();
    document.write("当前时间: "+mydate+"<br>");
    mydate.setTime(mydate.getTime() + 60 * 60 * 1000);
    document.write("推迟一小时时间: " + mydate);
</script>
```

##### 6.String 字符串对象

定义字符串的方法就是直接赋值

```js
var mystr = "i love javaScript";
```

定义之后,就可以访问其属性和方法了.

- **访问字符串属性的 length**

```js
var mystr = "Hello world!";
var mylength = mystr.length;
```

- **访问字符串对象的方法**
    - 使用 string 对象的`toUpperCase()`方法来将字符串`小写字母转换为大写`: 

      ```js
      var mystr = "Hello world!";
      var mynum = mystr.toUpperCase();
      ```
      
      
    - `toLowerCase` .大写转小写

##### 7.返回指定位置的字符

`charAt()`方法可以返回指定位置的字符.返回的字符是长度为1的字符串.

```js
// 语法
stringObject.charAt(index)
```

![](http://img.mukewang.com/53251a310001cf1e03370092.jpg)

```html
<script type="text/javascript">
    var mystr = "I love JavaScript!";
    document.write(mystr.charAt(2));
</script>
```

##### 8.返回指定的字符串首次出现的位置

`indexOf()`方法可找我们想找的字符串的值,在整个字符串中第一次出现的位置.

```js
stringObject.indexOf(substring, startpos)
```

![](http://img.mukewang.com/53853d4200019feb04920149.jpg)

- 该方法将从头到尾地检索字符串 stringObject, 看它是否含有子串 sunstring.
- 可选参数,从 stringObject 的 startpos 位置开始查找 substring, 如果没有此参数将从 stringObject 的开始位置查找.
- 如果找到一个 substring, 则返回 substring 的第一次出现的位置. stringObject 中的字符位置是从0开始的.

**注意**

- indexOf()方法区分大小写.
- 如果要检索的字符串值没有出现,返回-1;

##### 9.字符串分割 `split()`

`split()`方法将字符串分割为字符串数组,并返回此数组.

```js
stringObject.split(separator,limit)
```

![](http://img.mukewang.com/532bee4800014c0404230108.jpg)

- separator
    - 以这个字符开始分割
    - 如果传`""`,则每个字符都分割

- limit
    - 想分割几个字符就传几
    - 不传的话,分割所有

##### 10.提取字符串`substring()`

```js
stringObject.substring(startPos, stopPos);
```  

##### 11.提取指定数目的字符 substr()

从字符串中提取从startPos 位置开始的指定书目的字符串

```js
stringObject.substr(startPos,length);
```

##### 12.Math 对象

提供对数据的数学计算.

```html
<script type="text/javascript">
    // π
    var mypi = Math.PI;
    // 取绝对值
    var myabs = Math.abs(-15);
    document.write(mypi);
    document.write(myabs);
</script>
```

- Math 对象属性

![](http://img.mukewang.com/532fe7cf0001e7b505170269.jpg)


- Math 对象方法

![](http://img.mukewang.com/532fe841000174db05160622.jpg)

##### 13.向上取整 `ceil()`

对一个数进行向上取整.

```js
// x 必须是一个数值.
Math.ceil(x);
```

- 返回的是大于或等于 x, 并且与 x 最接近的整数.

##### 14.向下取整 `floor()`

对一个整数进行向下取整

##### 15.四舍五入 `round()`

##### 16.随机数 `random()`

返回介于`0~1`(大于或等于0 但小于1)之间的一个随机数

##### 17.Array 数组对象

**数组定义的方法**

- 定义一个空数组

```js
var nullArray = new Array();
```

- 定义时指定有 n 个空元素的数组:

```js
var array = new Array(n);
```

- 定义数组时,直接初始化数据.

```js
var array = [<元素1>, <元素2>, <元素3>...];

var myArray = [2, 8, 6];

```

**数组元素使用**

```js
// 根据下标取对应的值
myArray[0] = 2;
```

**数组方法**

![](http://img.mukewang.com/533295ab0001dead05190599.jpg)

##### 18.数组连接 `concat()`

连接两个或多个数组.此方法返回一个新数组,不改变原来的数组.

```js
arrayObject.concat(array1, array2, ..., arrayN);
```

##### 19.指定分隔符连接数组元素 `join()`

把数组中的所有元素放入一个字符串.元素是通过指定的分隔符进行分隔的.

```js
arrayObject.join(分隔符);
```

```html
<script type = "text/javascript">
    var myarr = new Array(3);
    myarr[0] = "I";
    myarr[1] = "love";
    myarr[2] = "javaScript";
    document.write(myarr.join());
</script>

// 运行结果
I,love,javaScrit
```

```html
<script type = "text/javascript">
    var myarr = new Array(3);
    myarr[0] = "I";
    myarr[1] = "love";
    myarr[2] = "javaScript";
    document.write(myarr.join("."));
</script>

// 运行结果
I.love.javaScript
```

##### 20.颠倒数组元素顺序 `reverse()`

```js
arrayObject.reverse();
```

- 改变原有数组,不会创建出新的数组来.

##### 21.选定元素 `slice()`

可以从已有的数组中返回选定的元素.

```js
arrayObject.slice(start,end);
```

##### 22.数组排序 `sort()`

使数组中的元素按照一定的顺序排列.

```js
arrayObject.sort(方法函数)
```

- 如果不指定`<方法函数>`,则按`unicode`码顺序排列
- 如果指定`<方法函数>`,则按`<方法函数>`所指定的排序方法排序.

```js
myArray.sort(sortMethod);
```

### 七.浏览器对象

##### 1.Window 对象

window 对象是 BOM 的核心, window 对象指当前的浏览器窗口.

![](http://img.mukewang.com/535483720001a54506670563.jpg)

##### 2.JavaScript 计时器

**类型**

- 一次性计时器
    - 仅在指定的延迟时间之后触发一次. 
- 间隔性触发计时器
    - 每隔一定的时间间隔就触发一次.

**计时器方法**

![](http://img.mukewang.com/56976e1700014fc504090143.jpg)    

##### 3.计时器 `setInterval()`

每隔指定的时间执行代码

```js
// 交互时间单位: ms
setInterval(代码,交互时间);
```

- 返回值
    - 一个可以传递给 clearInterval() 从而取消对"代码"的周期性执行的值.

**调用函数格式**

```js
// clock()为一个函数
setInterval("clock()", 1000);
或
setInterval(clock, 1000);
``` 

##### 4.取消计时器 `clearInterval()`

取消由 `setInterval()`设置的交互时间.

```js
// id_of_setInterval 由 setInterval()方法返回的 ID 值
clearInterval(id_of_setInterval);
```

##### 5.计时器 `setTimeOut()`

仅执行一次.

```js
setTimeout(代码,延迟时间);
```

##### 6.取消计时器 `clearTimeout()`

```js
clearTimeout(id_of_setTimeout);
```

##### 7.History 对象

记录了用户曾经浏览过的页面(url),并可以实现浏览器前进与后退相似的导航功能.

```js
// window 可以省略
window.history.[属性|方法]
```

**History 对象属性**

- length
    - 返回浏览器历史列表中的 url 数量

- History 对象方法
    - back() : 加载 history 列表中的前一个 url
    - forward() : 加载 history 列表中的下一个 url
    - go() : 加载 history 列表中的某个具体的页面

##### 8.返回前一个浏览的页面

`back()`  方法,加载 history 列表中的前一个 url.

```js
window.history.back();
```

相当于如下代码

```js
window.history.go(-1);
```



