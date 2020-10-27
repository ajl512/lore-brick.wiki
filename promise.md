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
[此处可阅读-js中的类和constructor]()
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
  * then方法如果返回一个普通的值，我们就将这个普通的值传递给下一个then
  * then方法如果返回一个promise，我们就将这个promise对象执行结果返回到下一个then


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
    let x
    let promise2 = new Promise((resolve, reject) => {
      if (this.state === 'fulfilled') {
        x = onFulfilled(this.value)
        resolve(x)
        // resolve(x)这一步只能处理普通值，但是x可能是一个函数对象，或者promise,所以要对x进行判断
        // 添加一个resolvePromise()的方法来判断x跟promise2的状态，决定promise2是走成功还是失败
      }

      if (this.state === 'rejected') {
        x = onRejected(this.reason)
        reject(x)
      }
      // 异步
      if (this.status === 'pending') {
        this.onFulfilledCallbacks.push(() => {
          x = onFulfilled(this.value)
          resolve(x)
        })
        this.onRejectedCallbacks.push(() => {
          x = onRejected(this.reason)
          resolve(x)
        })
      }
    })
    promise2
  }
}

```
复杂的then里面返回一个promise的时候怎么办,因为返回的promise的我们要判断他执行的状态，来决定是走成功态，还是失败态，这时候我们就要写一个resolvePromise(promise2,x,resolve,reject)来完成这个判断
```js
  then(onFulfilled,onRejected) {
    let x
    let promise2 = new Promise((resolve, reject) => {
      if (this.state === 'fulfilled') {
        // 同步无法使用promise2,所以借用setTimeout异步方式
        setTimeout(() => {
          try {
            x = onFulfilled(this.value)
            resolvePromise(promise2,x,resolve,reject)
          } catch (err) {
            reject(err)
          }
        },0)
      }

      if (this.state === 'rejected') {
          setTimeout(() => {
            try {
              x = onRejected(this.reason)
              resolvePromise(promise2,x,resolve,reject)
            } catch (err) {
              reject(err)
            }
          },0)
      }
      // 异步
      if (this.status === 'pending') {
        this.onFulfilledCallbacks.push(() => {
          setTimeout(() => {
            try {
              x = onFulfilled(this.value)
              resolvePromise(promise2,x,resolve,reject)
            } catch (err) {
              reject(err)
            }
          },0)
        })
        this.onRejectedCallbacks.push(() => {
          setTimeout(() => {
            try {
              x = onRejected(this.reason)
              resolvePromise(promise2,x,resolve,reject)
            } catch (err) {
              reject(err)
            }
          },0)
        })
      }
    })
    promise2
  }
```

下面再来实现核心的resolvePromise方法
```js
const resolvePromise = (promise2,x,resolve,reject) => {
  // x和promise2不能是同一个，如果是，就要抛出错误
  if (promise2 === x) {
    return reject(
      new TypeError('Chaining cycle detected for promise #<promise>')
    )
  }

  if (typeof x === 'object' && x != null || typeof x === 'function') {
    try {
      let then = x.then // 取then时可以报错，报错就走reject()
      if (typeof then === 'function') {
        // 用then.call() 为了避免在使用一次x.then报错
        then.call(x,y=> {
          console.log('y',y)
          resolve(y) // 采用promise的成功结果，并且向下传递
        }，r => reject(r)) // 采用promise的失败结果，并且向下传递
      } else {
        resolve(x) // x不是一个函数，是一个对象就直接resolve
      }
    } catch (err) {
      reject(err)
    }
  } else {
    // x是一个普通值
    resolve(x)
  }
}
```
此时基本的情况都实现的差不多了，下面还有一种如下的情况，x的值包含有promise
```js
const p2 = p.then((data) => {
  return new Promise((resolve,reject) => {
    resolve(new Promise(resolve,reject) => {
      setTimeout(() => {
        resolve(data * 1000)
      },1000)
    })
  })
})
```
我们只需要在判断x的值的时候多一个调用的回调，就可以解决以上的问题
```js
try { // 预防取.then的时候错误
  let then = x.then // Object.defineProperType
  if (typeof then === 'function') {
    // 用then.call() 为了避免在使用一次x.then报错
    then.call(x,y=> {
      // resolve(y) // 采用promise的成功结果，并且向下传递
      if (called) {
        return
      }
      // y有可能是一个promise,那么我们就要继续使用回调函数，知道解析出来的值是个普通值
      resolvePromise(promise2,y,resolve,reject)
    }，r => {
      if (called) {
        return
      }
      reject(r)
    }) // 采用promise的失败结果，并且向下传递
  } else {
    resolve(x) // x不是一个函数，是一个对象就直接resolve
  }
}
```

# Promise的核心代码
```js
const isFunction = (value) => typeof value === 'function'
const PENDING = 'pending'
const RESOLVED = 'fulFilled'
const REJECTED = 'rejected'
const resolvePromise = (promise2, x, resolve, reject) => {
    // x和promise2不能是同一个人，如果是同一个人就报错
    // 加一个开关，防止多次调用失败和成功，跟pending状态值一样的逻辑一样,走了失败就不能走成功了，走了成功一定不能在走失败
    if (promise2 === x) {
        return reject(
            new TypeError('Chaining cycle detected for promise #<promise>')
        )
    }
    // 判断如果x是否是一个对象，判断函数是否是对象的方法有：typeof instanceof constructor toString
    if ((typeof x === 'object' && x != null) || typeof x === 'function') {
        let called
        try { // 预防取.then的时候错误
            let then = x.then // Object.definePropertype
            if (typeof then === 'function') {
                // 用then.call()为了避免在使用一次x.then报错
                then.call(x, y => {
                    // resolve(y)// 采用promise的成功结果，并且向下传递
                    if (called) {
                        return
                    }
                    called = true
                    // y有可能是一个promise，那么我们就要继续使用回调函数,直到解析出来的值是一个普通值
                    resolvePromise(promise2, y, resolve, reject)
                }, r => {
                    if (called) {
                        return
                    }
                    called = true
                    reject(r)// 采用promise的失败结果，并且向下传递
                })
            } else {
                if (called) {
                    return
                }
                called = true
                resolve(x)// x不是一个函数，是一个对象
            }
        } catch (err) {
            if (called) {
                return
            }
            called = true
            reject(err)
        }
    } else {
        // x是一个普通值
        resolve(x)
    }
}
class MyPromise {
    constructor(executor) {
        this.status = PENDING
        this.value = undefined
        this.reason = undefined
        this.onResolvedCallbacks = []
        this.onRejectedCallbacks = []
        // 成功
        let resolve = (value) => {
            // pending最屏蔽的，resolve和reject只能调用一个，不能同时调用，这就是pending的作用
            if (this.status == PENDING) {
                this.status = RESOLVED
                this.value = value
                // 发布执行函数
                this.onResolvedCallbacks.forEach(fn => fn())
            }
        }
        // 失败
        let reject = (reason) => {
            if (this.status == PENDING) {
                this.status = REJECTED
                this.reason = reason
                this.onRejectedCallbacks.forEach(fn => fn())
            }
        }
        try {
            // 执行函数
            executor(resolve, reject)
        } catch (err) {
            // 失败则直接执行reject函数
            reject(err)
        }
    }
    then(onFulFilled, onRejected) {
        // onfulfilled, onrejected 都是可选参数
        onFulFilled = isFunction(onFulFilled) ? onFulFilled : data => data
        onRejected = isFunction(onRejected) ? onRejected : err => {
            throw err
        }
        let promise2 = new MyPromise((resolve, reject) => {
            // 箭头函数，无论this一直是指向最外层的对象
            // 同步
            if (this.status == RESOLVED) {
                setTimeout(() => {
                    try {
                        let x = onFulFilled(this.value)
                        // 添加一个resolvePromise（）的方法来判断x跟promise2的状态，决定promise2是走成功还是失败
                        resolvePromise(promise2, x, resolve, reject)
                    } catch (err) { // 中间任何一个环节报错都要走reject()
                        reject(err)
                    }
                }, 0) // 同步无法使用promise2，所以借用setiTimeout异步的方式
                // MDN 0>=4ms
            }
            if (this.status == REJECTED) {
                setTimeout(() => {
                    try {
                        let x = onRejected(this.reason)
                        resolvePromise(promise2, x, resolve, reject)
                    } catch (err) { // 中间任何一个环节报错都要走reject()
                        reject(err)
                    }
                }, 0) // 同步无法使用promise2，所以借用setiTimeout异步的方式
            }
            // 异步
            if (this.status == PENDING) {
                // 在pending状态的时候先订阅
                this.onResolvedCallbacks.push(() => {
                    // todo
                    setTimeout(() => {
                        try {
                            let x = onFulFilled(this.value)
                            resolvePromise(promise2, x, resolve, reject)
                        } catch (err) { // 中间任何一个环节报错都要走reject()
                            reject(err)
                        }
                    }, 0) // 同步无法使用promise2，所以借用setiTimeout异步的方式
                })
                this.onRejectedCallbacks.push(() => {
                    // todo
                    setTimeout(() => {
                        try {
                            let x = onRejected(this.reason)
                            resolvePromise(promise2, x, resolve, reject)
                        } catch (err) { // 中间任何一个环节报错都要走reject()
                            reject(err)
                        }
                    }, 0) // 同步无法使用promise2，所以借用setiTimeout异步的方式
                })
            }
        })
        return promise2
    }
}
```

# catch方法
```js
// catch方法
MyPromise.prototype.catch = function(onReJected) {
    // 返回一个没有第一个参数的then方法
    return this.then(undefined, onReJected)
}
```

# promise的all方法
```js
// 写一个判断函数是否是一个promise的方法
const isPromise = (value) => {
    if ((value != null && typeof value === 'object') || typeof value === 'function') {
        if (typeof value.then == 'function') {
            return true
        }
    } else {
        return false
    }
}
// static all方法
MyPromise.all = (lists) => {
    // 返回一个promise
    return new MyPromise((resolve, reject) => {
        let resArr = [] // 存储处理的结果的数组
        // 判断每一项是否处理完了
        let index = 0
        function processData(i, data) {
            resArr[i] = data
            index += 1
            if (index == lists.length) {
                // 处理异步，要使用计数器，不能使用resArr==lists.length
                resolve(resArr)
            }
        }
        for (let i = 0; i < lists.length; i++) {
            if (isPromise(lists[i])) {
                lists[i].then((data) => {
                    processData(i, data)
                }, (err) => {
                    reject(err) // 只要有一个传入的promise没执行成功就走reject
                    return
                })
            } else {
                processData(i, lists[i])
            }
        }
    })
}
```
# promise的race方法
```js
// promise的race方法
// 两个方法赛跑，哪个赢了就先返回哪个的状态
MyPromise.race = (lists) => {
    return new MyPromise((resolve, reject) => {
        for (let i = 0; i < lists.length; i++) {
            if (isPromise(lists[i])) {
                lists[i].then((data) => {
                    resolve(data)// 哪个先完成就返回哪一个的结果
                    return
                }, (err) => {
                    reject(err)
                    return
                })
            } else {
                resolve(lists[i])
            }
        }
    })
}
```

# promise的静态方法resolve（）
```js
// 静态resolve方法
MyPromise.resolve = (value) => {
    // 如果是一个promise对象就直接将这个对象返回
    if (isPromise(value)) {
        return value
    } else {
        // 如果是一个普通值就将这个值包装成一个promise对象之后返回
        return new MyPromise((resolve, reject) => {
            resolve(value)
        })
    }
}
```
# promise的reject（）方法
```js
// 静态reject方法
MyPromise.reject = (value) => {
    return new MyPromise((resolve, reject) => {
        reject(value)
    })
}
```
# promise的finally方法
```js
// 终极方法finally finally其实就是一个promise的then方法的别名，在执行then方法之前，先处理callback函数
MyPromise.prototype.finally = function(cb) {
    return this.then(
        value => MyPromise.resolve(cb()).then(() => value)
        ,
        reason => MyPromise.reject(cb()).then(() => { throw reason })
    )
}
```
** 参考文档
[史上最完整promise源码手写实现](https://www.cnblogs.com/xinggood/p/11836096.html)
[Promises/A+](https://promisesaplus.com/)