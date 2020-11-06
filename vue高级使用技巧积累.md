# 一. 对象新增的属性，渲染不响应 ？

## 1.1 原因：

这是因为在Vue内部，数据响应是通过使用**Object.definePrototype**监听对象的每一个键的**getter、setter**方法 来实现。但通过这种方法只能监听到已有属性，新增属性无法监听到。
## 1.2 解决办法：
（1） 提前在对象中定义好

（2）整个替换掉旧的对象
```js
this.obj = {
  ...this.obj,
  addNewKey: 'xxx'
}
```
(3) Vue.set(target,propertyName,value)

**缺点**需要引入Vue [import Vue from 'vue']

(4) Vue已经将将set方法挂载到原型链上了，即Vue.prototype.$set = Vue.set;

所以在Vue组件内部可以直接使用this.$set代替Vue.set；
```js
this.$set(this.userInfo,'officialAccount', '前端有的玩')
```
(5) $forceUpdate 强制让vue组件重新渲染，但是特别耗性能。

# 二、通过v-bind="$props"以及v-bind="$attrs"实现属性透传
示例：
```html
<template>
  <div>Component A</div>
  <b-component
    :uid="uid"
    :name="name"
    :age="age"
    :desc="desc"
    …
  ></b-component>

</template>
```
```html
<template>
  <div>Component B/div>
  <c-component
    :uid="uid"
    :name="name"
    :age="age"
    :desc="desc"
    …
  ></c-component>

</template>
```
优雅写法
```html
<template>
  <div>Component A</div>
  <b-component v-bind="postData"></b-component>
</template>
<script>
export default {
  name: 'A-page',
  data () {
    return {
      postData: {
        uid: '111',
        name: '这是A大大',
        age: '99',
        desc: '这个是描述，B子组件props中不识别'
      }
    }
  }
}
</script>
```

```html
<template>
  <div>Component B</div>
  <c-component  v-bind="$props" v-bind="$attrs"/>
</template>
<!-- 这里，B作为整个中间组件，起到接受并传递值的作用；
v-bind="$props" 涵盖B的props定义的接收的属性，v-bind="$attrs" 未在B的props中定义的，在组件根元素上能拿到的非props属性
 -->
```
```html
<template>
  <div>Component C</div>
  <div>{{uid, desc}}</div>
</template>
```

# 三、 两个component接收同样的props
```html
<template>
  <div>Component B</div>
  <a-component v-bind="$props"/>
</template>

<script>
import AComponent from '@/components/AComponent'
export default {
  props:{
    ...AComponent.options.props
  }
}
</script>
```
用这样的`props:{...AComponent.options.props}`能够保证在修了了A组件的props后，B组件也就不用再手动更改了，看起来也更简洁了；缺点是不直观。


# 四、 透传所有的事件监听
$listeners包含了父作用域中（不含.native修饰器的）v-on事件监听器。 她可以通过v-on="$listeners"传入组件内部

# 五、 作用域插槽
很多时候我们想复用一个组件的业务逻辑，但是不想使用该组件的UI,那么可以使用作用域插槽是吸纳业务逻辑的分离。

# 5. 动态的指令参数
在 Vue 2.6 中提供了这样一个特性：可以动态的将指令参数传递给组件。假设你有一个组件 <my-button>，有时候你需要绑定一个点击事件 click，有时候需要绑定一个双击事件 dblclick，这个时候你可以这么写
```html
<template>
  ...
  <my-button @[someEvent]="handleSomeEvent()"/>
  ...
</template>

<script>
  data(){
    return{
      someEvent: someCondition ? "click" : "dblclick"
    }
  },
  
  methods:{
    handleSomeEvent(){
      // do something
    }
  }
</script>
```

# 七. watch的immediate属性
watch有一个特点，在最初绑定的时候是不会执行的，要等到监听的属性发生变化时才执行监听计算，这可能导致我们在没第一次渲染出错。

想要在`watch`中声明了`id`后立即先执行`handler`方法，可以加上`immediate: true`
```js
watch: {
  id: {
    immediate: true,
    handler(newValue) {
      this.getDetails(newValue);
    },
    // 代表在wacth里声明了id后这个方法之后立即先去执行handler方法
  }
}
```
`immediate`属性默认是false,当immediate为false时就可以简写成我们常见的写法
```js
watch: {
  id(newValue) {
      this.getDetails(newValue);
  }
}
```
