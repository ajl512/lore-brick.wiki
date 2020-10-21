# Promise的学习
Promise/A+规范[秘籍](https://promisesaplus.com/)
# 一 promise的定义

* **聱牙的定义**： 表示延时或异步计算最终结果的占位符，[秘籍](https://promisesaplus.com/)中表示为一个异步操作的最终结果；

* **严谨的定义**：Promise是一种封装和组合未来值的易于复用机制，实现关注点分离、异步流程控制、异常冒泡、串行/并行控制等。

* **浪漫的定义**：<font color=red>Promise</font>是一个美好的承诺，
    * 承诺本身会做出正确延时或异步操作。
    * 承诺解决<font color=red>callback</font>处理异步回调可能产生的调用过早，调用过晚，调用次数过多过少，吞掉可能出现的错误或异常问题等。
    * 另外承诺只接受首次<font color=red>resolve(...)</font>或<font color=red>reject(...)</font>决议
    * 承诺本身状态转变后不会再变，承诺所有通过<font color=red>then(..)</font>注册的回调总是以此异步调用，
    * 承诺所有异常总会被捕获抛出。

    她，是一个可信的承诺。[摘选自雪天](https://juejin.im/post/6844903521284784142#heading-1)



# 一. Promise/A+阅读
Promise/A+规范[秘籍](https://promisesaplus.com/)，这里先摘抄部分要点：
##  1. 专业词汇（Terminology）：
1.1 "promise": 是具有then方法的对象或函数

1.2 "thenable": 定义then方法的对象或函数

1.3 "value": 是任何合法的JavaScript值(包括未定义、thenable或promise)

1.4 "exception":是使用throw语句抛出的值。

1.5 "reason":是否表示拒绝承诺的原因的值

## 2. 要求
### 2. 1 Promise states
一个Promise必须处于三种状态中的一种:等待、实现或拒绝

### 2.2 The then Method
一个承诺必须提供一种then方法来访问其当前或最终值或原因
```js
promise.then(onFulfilled, onRejected)
```

以上主要用作初步理解并模仿实现时的命名使用
# 二、Promise解析模仿
看使用时
```js
const asyncHandleSth = new Promise((resolve,reject) => {
  if (/*满足条件A*/) {
    resolve(value)
  } else {
    reject(reason)
  }
})

asyncHandleSth.then((value) => {
  console.log(value)
}).then((reason) => {
  console.log(reason)
})
```

# 1. Promise的声明

## 1.1 首先Promise肯定是一个类，我们就用class来声明。
* 由于new Promise((resolve,reject) => {})，所以传入一个参数（函数），[秘籍](https://promisesaplus.com/)中叫它executor（执行器）,传入就执行。

* executor中有两个参数，一个叫resolve(成功)，一个叫reject(失败)。

* 由于resolve和reject都是可执行的，所以都是函数，我们用let声明。
得到如下结果：
```js
class Promise {
  constructor(executor) {
    let resolve = () => {}
    let reject = () => {}
    // 立即执行
    executor(resolve, reject)
  }
}
```
**new Promise**中**new**的时候constructor就会执行，紧接着令executor执行。
```js
new Promise((resolve, reject)=> {}) // {}
```

解决基本状态
[秘籍](https://promisesaplus.com/)对Promise有规定：Promise存在三个状态：<font color=#409EFF>**pending**</font>、<font color=#67C23A>**fulfilled**</font>、<font color=#F56C6C>**reject**</font>。

* <font color=#409EFF>**pending**</font>为初始状态，并且可以转化为<font color=#67C23A>**fullfilled**</font>成功态、<font color=#F56C6C>**reject**</font>失败态；
* 成功是，不可转换成其它状态，且必须要有一个不可改变的值value(只要满足===即可)
```js
new Promise((resolve, reject)=>{resolve(value)})
// resolve为成功，接收参数value，状态改变为fulfilled，不可再次改变。
```
* 失败时，不可转换成其它状态，且必要要有一个不可改变的原因（reason)
```js
new Promise((resolve, reject)=>{reject(reason)})
// reject为失败，接收参数reason，状态改变为rejected，不可再次改变。
```

* 若是executor函数报错 直接执行reject();
于是乎，我们获得以下的代码
```js

class Promise {
  constructor(executor) {
    // state初始值
    this.state = 'pending' 
    // 成功的初始值
    this.value = undefined
    // 失败的初始值
    this.reason = undefined

    // 使用 new Promise((resolve, reject) => { resolve('ok') })
    let resolve = value => {
      if(this.state === 'pending') {
        this.state = 'fulfilled'
        this.value = value
      }
    }

    // 使用 new Promise((resolve, reject)=>{ reject(500) })
    let reject = reason => {
      if (state === 'pending') {
        this.state = 'reject'
        this.reason = reason
      }
    }

    // 若是executor函数报错 直接执行reject();
    try {
      executor(resolve, reject)
    } catch (err) {
      reject(err)
    }
    
  }
}

```

上述就基本实现了可以new调用成功和失败了
```js
const doSth = new Promise((resolve,reject) => {
  if (/*满足*/) {
    resolve('成功了')
  } else {
    reject('失败了')
  }
})
console.log(doSth) 
// { state: "fulfilled", value: "成功了", reason: undefined }
```
但是此时返回的是一个对象，要拿value还是得doSth.value或者doSth.reason去判断
* 此时根本不知走的是成功还是失败，还得从对象中value和reason去根据是否有值来判断。
* 抛出，让class内部帮我们去自行监听pending变化，监听成功还是失败，成功走成功的函数，失败走失败的函数。
这就利用函数式编程，引出以下then的方法

# then方法

[秘籍](https://promisesaplus.com/)规定：Promise有一个叫then的方法，里面有两个参数，onFulfilled,onRejected,成功有成功的值，失败有失败的原因
```js
const promise = new Promise((resolve,reject) => {
    if (/**达到什么条件**/) {
        resolve(value)
    } else {
        reject(reason)
    }
})
promise.then((value) => {}, (reason) => {})
```
* 当状态state变成<font color=#67C23A>**fulfilled**</font>，则执行onFulfilled,传入this.value。
* 当状态state为<font color=#F56C6C>**rejected**</font>时，则执行onRejected, 传入this.reason。

* onFulfilled, onRejected如果是函数，则必须别在state变成fulfilled或rejected后调用,value，reason依次作为他们的第一个参数

```js
class Promise {
  constructor (executor) {
    this.state = 'pending'
    this.value = undefined
    this.reason = undefined

    let resolve = value => {
      if (this.state === 'pending') {
        this.state = 'fulfilled'
        this.value = value
      }
    }

    let reject = reason => {
      if (this.state === 'pending') {
        this.state = 'reject'
        this.reason = reason
      }
    }

    try {
      executor(resolve, reject)
    } catch (err) {
      reject(err)
    }
  }

  // 对象有then方法，且then方法接收两个函数作为参数
  // 高阶函数
  then(onFulfilled, onRejected) {
    if (this.state === 'fulfilled') {
      onFulfilled(this.value)
    }

    if (this.state === 'reject') {
      onRejected(this.reason)
    }

    // ** 埋笔，可以看出，没有处理在调用then时，this.state === 'pending'的情况
  }
}
```
此时就可以实现了
```js
const executor = (resolve, reject) => {
  if ((new Date()).getDay() === 5) {
    resolve('今天是星期五，明天就要放假啦！')
  } else {
    reject('乖乖上班')
  }
}
// 实例化
const promise = new Promise(executor) 
// {state: "fulfilled", value: '今天是星期五，明天就要放假啦自由啦', reason: undefined}

const onFulfilled = (value) => {
  console.log(value)
}
const onRejected = reason => {
  console.error(reason)
}
// 调用
promise.then(onFulfilled,onRejected) 
// 今天是星期五，明天就要放假啦自由啦
```

<!-- 但是上述目前还不能实现异步问题，例如 -->
```js
const executor = (resolve, reject) => {
  setTimeout(() => {
    if (200 === 200) {
      resolve('模拟网络请求需要1000后才能拿到结果')
    } else {
      reject('请求失败')
    }
  },1000)
}

const promise = new Promise(executor)
console.log('执行器执行时promise对象-----', promise)

promise.then(value => value, reason => reason )
// waiting 1000毫秒后
console.log('-----------------')
setTimeout(() => {
  console.log('约1秒后promise对象-----', promise)
  promise.then(value => console.log('返回value---' + value), reason => console.log('返回reason---' +reason))
}, 1000)

// 打印结果
// 执行器执行时promise对象----- Promise {<pending>}
// -----------------
// 约1秒后promise对象----- Promise {<fulfilled>: "模拟网络请求需要1000后才能拿到结果"}
// 返回value---模拟网络请求需要1000后才能拿到结果
```

# 参考发布订阅模式如何解决异步问题

解决调用then,state依旧为<font color=#409EFF>**pending**</font>的情况

**我们在调用then时，将传入的需要执行的callback存到各自的数组，等到state变成<font color=#67C23A>**fulfilled**</font>或者<font color=#F56C6C>**reject**</font>时，再从数组中取出执行**。

类似于发布订阅，将then里面的两个函数储存起来，由于一个promise有多个then,所以存在同一个数组中。
```js
// 多个then的情况
let p = new Promise()
p.then()
p.then()
```
成功或者失败时，forEach调用他们
```js
class Promise {
    constructor(executor) {
        this.state = 'pending'
        this.value = undefined
        this.reason = undefined
        
        // 存放调用then时传入的待执行的成功逻辑函数
        this.onResolvedCallbacks = []
        // 存放调用then时传入的待执行的失败逻辑函数
        this.onRejectedCallbacks = []

        let resolve = value => {
            if (this.state === 'pending') {
                this.state = 'fulfilled'
                this.value = value
                // state变成fulfilled，将onResolvedCallbacks的待执行体运转起来
                this.onResolvedCallbacks.forEach(fn => fn(value))
            }
        }

        let reject = reason => {
            if (this.state === 'pending') {
                this.state === 'rejected'
                this.reason = reason
                // state变成rejected了，就将onRejectedCallbacks中的执行体执行
                this.onRejectedCallbacks.forEach(fn => fn(reason))
            }
        }
        executor(resolve,reject)
    }

    then(onfulfilled, onRejected) {
        if (this.state === 'resolve') {
            onfulfilled(this.value)
            return
        }

        if (this.state === 'reject') {
            onRejected(this.reason)
            return
        }
        // 当state === 'pending'时
        if (this.state === 'pending') {
            // onfulfilled存到onResolvedCallbacks中
            this.onResolvedCallbacks.push(onfulfilled) 
            // onRejected存到onRejectedCallbacks中
            this.onRejectedCallbacks.push(onRejected)
        }
    }
}
```

测试
```js
const executor = (resolve, reject) => {
  setTimeout(() => {
    if (200 === 200) {
      resolve('模拟网络请求需要1000后才能拿到结果')
    } else {
      reject('请求失败')
    }
  },1000)
}

const promise = new Promise(executor)
console.log('执行器执行时promise对象-----', promise)
promise.then(value => {
  console.log('返回value---' + value)
}, reason => {
  console.log('返回reason---' + reason)
})
// 执行器执行时promise对象----- Promise {state: "pending", value: undefined, reason: undefined, onResolvedCallbacks: Array(0), onRejectedCallbacks: Array(0)}
// 返回value---模拟网络请求需要1000后才能拿到结果
```
利用发布订阅思维解决了state === 'pending'时的异步处理，
[秘籍](https://promisesaplus.com/)中提到<font color=red>then</font>方法必须返回一个新的<font color=red>Promise</font>对象

# 解决链式调用
```js
promise1.then(onFulfilled1,onRejected1).then(onFulfilled2,onRejected2)
```

**我们常常用到<font color=red>new Promise().then().then()</font>,这就是链式调用 ，用来解决回调地域**

1. 为了达成链式调用，我们默认在第一个then里返回一个promise,就叫promise2,将这个promise2返回的值传递到下一个then中。
2. 当我们在第一个then中return了一个参数（参数未知，需要判断）。这个return出来的新的promise就是onFulfilled()或者onRejected()的值。
  Promise A+中规定，onFulfilled()或onRejected()出来的值，即第一个then返回的值，叫做x,判断x的函数叫做resolvePromise
  * 首先，要看x是不是promise
  * 如果是promise，则取它的结果，作为新的promise2成功的结果
  * 如果是普通值，就直接可以作为promise2成功的结果
  * 所以要比较x和promise2
  * resolvePromise的参数有promise2(默认返回promise)、x(我们自己return的对象)、resolve2、reject2

```js
class Promise {
  constructor(executor) {
    this.state = 'pending'
    this.value = undefined
    this.reason = undefined
    this.onFulfilledCallbacks = []
    this.onRejectedCallbacks = []

    let resolve = value => {
      if (this.state === 'pending') {
        this.state = 'fulfilled'
        this.value = value
        this.onFulfilledCallbacks.forEach(fn => fn(value))
      }
    }

    let reject = reason => {
      if (this.state === 'pending') {
        this.state = 'rejected'
        this.reason = reason
        this.onRejectedCallbacks.forEach(fn => fn(reason))
      }
    }

    try {
      executor(resolve, reject)
    } catch(err) {
      reject(err)
    }
  }

  then(onFulfilled,onRejected) {
    // 声明返回的promise2
    let promise2 = new Promise((resolve, reject) => {
      if (this.state === 'fulfilled') {
        let x = onFulfilled(this.value)
      }
    })
  }
}

```