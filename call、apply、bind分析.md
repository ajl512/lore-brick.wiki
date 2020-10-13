# 一. call的原理解析
首先上一个call的使用
```js
function add(c,d) {
    return this.a + this.b + c + d
}

const obj = { a: 1, b: 2 }

add.call(obj,3,4) //10
add.apply(obj,[3,4]) //10
```
大统上的说法就是：call改变this的指向。……，但是实际上发生的过程大致就是下面的样子
```js
const obj = {
    a: 1，
    b: 2,
    add(3,4) {
        return this.a + this.b + c + d
    }
}

// 1. 给obj添加一个add属性，这时候this就是指向obj的了；
// 2. Obj.add(3,4) 的结果和add.call(Obj,3,4)相同
// 3. 但是给对象obj添加了一个额外的属性add,这个属性我们是不需要的，所以可以使用delete删除它
```
so 基本可以分为以下三步
```js
//  1.将函数设置为对象的属性
o.fn = bar
// <!-- 2. 执行该函数 -->
o.fn()
// <!-- 3.删除该多余的属性 -->
delete o.fn()
```

所以我们基于ES3实现call方法
```js
// 1.Function原型链上添加es3Call 这样函数可以直接调用es3Call add.es3Call() 
// 2.进一步解释就是add是一个Function,可以调用Function原型链上的方法 
Function.prototype.es3Call = function(context) { 
    //  形参就一个 
    //  如果add.call() 入参为空，则content就是window 否则就是传入的值 
    //  add.call(obj,3,4) //那么context就是obj，但是arguments为传入多少个就是多少个 arguments = [obj,3,4] 
    var content = context ? Object(context) : window // content是一个对象
    //  add.call()时 this就是调用call()的add函数
    var content.fn = this //给content对象条件add方法(谁调用call，this就是谁)
    var args = []
    //  arguments是类数组对象，遍历之前需要保存长度，过滤出第一个参数 
    for (var i = 1; len = arguments.length; i < len;i++) {
        args.push('arguments['+i+']')
    }
    // eval方法，会对传入的字符串，当做JS代码进行解析，执行。 
    var result = eval('content.fn('+args+')')
    //  args 会自动调用 args.toString() 方法，因为'context.fn(' + args +')'本质上是字符串拼接，会自动调用toString()方法["a1", "b2", "c3"].toString  // 'a1','a2','a3'： 
    delete content.fn
    return result
}

console.error(add.es3Call(obj, 3, 4)); // 10
console.log(add.es3Call({ a: 3, b: 9 }, 3, 4)); // 19
console.log(add.es3Call({ a: 3, b: 9 }, {xx: 1}, 4)); // 12[object Object]4
```

基于ES6 实现call, 其实差别不大，es6新增… rest，这就可以放弃eval的写法，如下
```js
Function.prototype.es6Call = function(context) {
    let content = context || window
    content.fn = this
    let args = [...arguments].slice(1);
    const result = content.fn(...args)
    return result
}
```

# 二、apply的原理分析
```js
    Function.prototype.apply = function(context,arr) {
        context = context ? Object(context) : window;
        context.fn = this

        var result;
        if (!arr) {
            result = context.fn();
        } else {
        // <!-- ES3 -->
            result = eval('context.fn('+arr+')')
        //  <!-- ES6 -->
            result =  context.fn(...arr) 
        }
        delete context.fn
        return result
    }
```

释疑
```js
// 示例这个
console.error(add.es3Call(obj, 3, 4)); // 10
Function.prototype.es3Call = function(context) { 
    var content = context ? Object(context) : window 
    // 形参为obj,所以content = obj
    var content.fn = this
    // add.es3Call(obj),所以this就是指代add这个fn,因此就是 obj.fn = add;此时obj = {a:1,b:2,fn:f(c,d)}
    var args = []
    for (var i = 1; len = arguments.length; i < len;i++) {
        args.push('arguments['+i+']')
    }
    // 循环后 args = [3,4]
    // eval方法，会对传入的字符串，当做JS代码进行解析，执行。 
    var result = eval('content.fn('+ args +')')
    // + args + 数组字符串拼接，自动调用toString()方法，所以等同于[3,4].toSting() => 3,4;
    // eval('obj.fn(3,4)')
    delete content.fn
    // 给obj多添加的属性进行删除
    return result
}

var arguments = [{a:1},3,4]
var args = [].slice.call(arguments,1)  等同于ES6的 let args = [...arguments].slice(1);
过程解析：
1. 给arguments添加数组的slice方法，传入slice方法所需参数
2. 调用slice方法，剔除第一个值后的剩余数组返回值
3. 删除arguments中的slice方法
