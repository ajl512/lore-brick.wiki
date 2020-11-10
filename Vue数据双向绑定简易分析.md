


首先创建Vue实例，observer订阅vm.$data,用defineProperty递归订阅data中的每一个变量
# 观察者
```js
// observer对数据对象可能嵌套的子对象属性进行递归注册getter和setter
function observer(data) {
  if (!data || typeof data !== 'object') {
    return
  }

  Object.keys(data).forEach(key => {
    defineReactive(data, key, data[key])
  })
}

function defineReactive(data, key, val) {
  observer(val) // 递归注册子属性getter和setter
  Object.defineProperty(data, key, {
    get() {
      return val
    },
    set(newVal) {
      if (val !== newVal) {
        console.log('监听到属性被赋予新值')
        val = newVal
        // 这里可以进行通知订阅者更新
      }
    }
  }) 
}

const America = { president: '特朗普'}
observer(data)
data.name = '拜登'
```
这样已经给每个对象都注册了监听器了，那么监听到变化之后就是怎么通知订阅者（或者说订阅者如何去订阅）

很简单，维护一个数组，用来收集订阅者，数据变动触发notify,再调用订阅者的update方法
# 二、 订阅器
## 2.1 订阅器生成（简化版本）
```js
class Dep() {
  constructor(){
    this.subs = []
  }

  addSub(sub) {
    this.subs.push(sub)
  }

  notify(newVal) {
    this.subs.forEach(sub => {
      sub.update(newVal)
    })
  }
}

```
## 2.2 关键是看什么时候把watcher添加到dep.subs[]里的

**大概顺序是这么回事，编译html模板时，发现需要特殊处理的变量，比如v-model="name",这个name被发现以后，就准备为其创建watcher,在创建watcher的时候，先把这个watcher挂载到Dep.target这个全局静态变量上，然后触发一次get事件，这样就触发了get函数中的Dep.target && dep.addSub(Dep.target);等到get到变量以后，也已经添加到subs列队里了，这时候令Dep.target = null;**

**但是注意一点，在变量改变，触发set函数时，要调用watcher.update()函数，这里也要触发一次get函数。因此可能会重复往subs队列中添加watcher，因此还要设置一个可以自增的depid来进行唯一控制，这时就需要一个targetStack来管理，防止重复添加watcher,但这这里暂时不做延伸**

```js
function Observer(data) {
  if (!data || typeof data !== 'object') {
    return
  }
  defineReactive(data)
}

function defineReactive(data) {
  var dep = new Dep()
  Observer(data)
  Object.keys(data).forEach(key => {
    Object.definePrototype(data, key, {
    get() {
      Dep.target && dep.addSub(Dep.target)
      return val
    },
    set(newVal) {
      if (val !== newVal) {
        console.log('监听到属性值变化了')
        val = newVal
        // 这里可以进行通知订阅者更新
        dep.notify();
      }
    }
    })
  })
}
```

# 三、订阅者
watcher主要是接收属性变化的通知，然后去执行更新函数去更新试图：
1. 把Watcher添加到Dep容器中，这里用到监听器的get函数

2. 接收到通知，执行更新函数
```js
class Watcher {
  constructor(vm, prop,callback){
    this.vm = vm
    this.prop = prop
    this.callback = callback
    this.value = this.get()
  }

  get() {
    Dep.target = this; // 储存订阅器
    // 属性被监听，会执行监听器里的get方法即 添加进入subs中(Dep.target && dep.addSub(Dep.target))
    const value = this.vm.$data[this.prop] 
    // 添加完毕再置空
    Dep.target = value
    return value
  }

  update() {
    const value = this.vm.$data[this.prop]
    const oldVal = this.value
    if(value !== oldVal) {
      this.value = value
      this.callback(value)
    }
  }
}
```
这时已经可以实现数据到视图的绑定了，查看效果点击这里[查看](https://github.com/ajl512/lore-brick/wiki/vue数据双向绑定测试代码)
余下的将视图中的变化数据更新到M中，就是解析模板指令，将模板中的变量替换成数据等等，可自行查阅Compile


总结：
Observer监听器：用来监听属性的变化通知订阅者
Watcher订阅者：收到属性的变化，然后更新视图
Compile解析器: 解析指令，初始化模板，绑定订阅者
[更多可以看这](https://www.cnblogs.com/carrotWu/p/9016009.html)