Welcome to the lore-brick wiki!
# 前言
要弄清什么是函数柯里化，首先要知道函数式编程； 函数式编程是一种将函数作为参数传递和返回，并且没有副作用的一种编程方式；函数式编程也带来了很多概念，函数柯里化只是函数式编程中的一种模式，归纳的一种概念。
* 纯函数（Pure Function）: 只是返回新的值，不改变系统变量；
* 柯里化（Currying): 接受多个参数的函数转换成接受单一参数的函数的操作；
* 高阶函数（Higher-order function): 一个可以接收函数作为参数，甚至返回一个函数的函数

# 什么是函数柯里化
函数柯里化（currying)又称部分求值。 一个currying的函数首先会接受一些参数，接受了这些参数之后，该函数并不会立即求值，而是继续返回另外一个函数，刚才传入的参数在函数形成的闭包中被保存起来。待到函数被真正需要求值的时候，之前传入的所有参数都会被一次性用于求值。

有人概括说柯里化就是将一个多元函数转换为低元函数的操作

**闭包就是能够读取其他函数内部变量的函数，所以闭包可以理解成为定义在一个函数内部的函数**。

通用定义
```js
function currying(fn) {
  var slice = Array.prototype.slice
  // 固定可预期参数
  _args = slice.call(arguments,1)
  // 返回一个接受余下参数的而且返回结果的新函数的技术
  return function() {
    var _inArgs = slice.call(arguments)
    return fn.apply(null,_args.concat(_inArgs))
  }
}

// 使用
// 调用curry返回一个闭包函数，第一次接受的参数被存储在闭包函数中
var specificFun = currying(()=>{}, stableVar)
```

# 示例1
有时候应用中，会对同一个规则进行反复使用，这样就造成了代码的重复性
```js
function square(i){
	return i * i;
}
function dubble(i){
	return i *= 2;
}
function map(handeler,list){
	return list.map(handeler)
}
// 数组的每一项平方
map(square, [1, 2, 3, 4, 5]);
map(square, [6, 7, 8, 9, 10]);
map(square, [10, 20, 30, 40, 50]);

// 数组的每一项加倍
map(dubble, [1, 2, 3, 4, 5]);
map(dubble, [6, 7, 8, 9, 10]);
map(dubble, [10, 20, 30, 40, 50]);

```
可以看到上述中三次使用求平方时都传入了square， 三次使用翻倍时都传入了dubble，可以将其作为最初函数的第一个固定参数
因此进行柯里化改造
```js
// 求平方
var mapSQ = currying(map, square)
// 使用
mapSQ([1, 2, 3, 4, 5]);
mapSQ([6, 7, 8, 9, 10]);
mapSQ([10, 20, 30, 40, 50]);

// 加倍
var mapDB = currying(map, dubble)
// 使用
mapDB([1, 2, 3, 4, 5]);
mapDB([6, 7, 8, 9, 10]);
mapDB([10, 20, 30, 40, 50]);

```
<!-- 执行过程解析 以翻倍示例 -->
```js
// 第一步
var mapSQ = currying(map, square)
// 1. 当在内存中声明一个引用时，currying被调用，返回一个函数
// return function() {var _inArgs = slice.call(arguments) return fn.apply(null,_args.concat(_inArgs)) }
// 该函数会用于接收余下的参数
// 因此var mapSQ = currying(map, square) 在内存中已经变成如下
var mapSQ = function(){
  var _inArgs = slice.call(arguments)
  return fn.apply(null,_args.concat(_inArgs))
}
// 其中fn 就是map函数，_args = [fn(square方法)]
var mapSQ = function(){
  var _inArgs = slice.call(arguments)
  return fn.apply(null,_args.concat(_inArgs))
}
// // 第二步
mapSQ([1, 2, 3, 4, 5]);
// 调用内存中最新的mapSQ，中的arguments就是[1, 2, 3, 4, 5]，用apply传入参数并执行map方法，return出最终结果

```
由此可以看到我们缩小了函数的适用范围（比方mapSQ只能用于翻倍），但是提高了函数的精准适用性（mapSQ就是用于翻倍）


再看一个应用更为广泛的更为熟悉的例子Ajax
封装ajax的get和post请求，每次请求都需要传入请求类型type,因此可以考虑柯里化固定这个参数
```js
function Ajax() {
  this.xhr = new XMLHttpRequest()
}

// 核心处理器
Ajax.prototype.open = function(type,url,data,callback) {
  this.onload = function() {
    callback(this.xhr.responseText, this.xhr.status, this.xhr)
  }
  this.xhr.open(type, url, data.async);
  this.xhr.send(data.paras);
}

// 在内存中推入一个get post方法，传入固定的第一个参数type,分别为get和post
'get post'.split(' ').forEach(function(type) {
  Ajax.prototype[type] = currying(Ajax.prototype.open,type)
})

var xhr1 = new Ajax()
// 调用柯里化后的函数，传入余下的参数url,data,callback
xhr1.get(url,data,callback)

var xhr2 = new Ajax();
xhr2.post(url,data,callback);
```
可以理解为，在函数式编程中，利用闭包的特点将一些固定的参数存储起来，处理一半返回一个新的函数，用于在真正调用时使用。
总结，如果一个功能函数需要传入多个参数，其中某几个参数基本固定，就可以考虑科柯里化实现