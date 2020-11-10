```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>测试</title>
</head>
<body>
  <div id="app">{{name}}</div>
</body>
<script>

class Observer{
  constructor(data) {
    if (!data || typeof data !== "object") {
    return;
    }
    Object.keys(data).forEach(key => {
      this.defineReactive(data, key, data[key]);
    });
  }

  defineReactive(data, key, value) {
    //递归调用，监听所有属性
    new Observer(value);
    var dep = new Dep();
    Object.defineProperty(data, key, {
      get() {
        console.log('2触发Observer的get方法')
        console.log("Dep.target:"+ Dep.target)
        if (Dep.target) {
          dep.addSub(Dep.target);
          console.log(dep.subs)//[watcher]
          // {callback:value => {this.$el.textContent = value}, prop:'name',value: '特朗普', vm: MyVue{$data:{}, $el: div#app, $options: {{data:{}, el:'#app'}, $props: 'name'}}}
          
        }
        return value;
      },
      set(newVal) {
        if (value !== newVal) {
          value = newVal;
          console.log('发生变化，通知订阅者')
          dep.notify(); //通知订阅器
        }
      }
    });
  }
}

class Dep {
  constructor(params) {
    this.subs = [];
  }

  addSub(sub) {
    this.subs.push(sub);
  }

  notify() {
    console.log('属性变化通知 Watcher 执行更新视图函数');
    this.subs.forEach(sub => {
      sub.update();
    })
  }
}

Dep.target = null;


class Watcher {
  constructor(vm, prop, callback) {
    this.vm = vm;
    this.prop = prop;
    this.callback = callback;
    this.value = this.init();
  }

  init() {
    Dep.target = this; //储存订阅器
    console.log('1触发watcher的init方法')
    const value = this.vm.$data[this.prop]; //因为属性被监听，这一步会执行observer里的get方法
    Dep.target = null;
    return value;
  }

  update() {
    const value = this.vm.$data[this.prop];
    const oldVal = this.value;
    if (value !== oldVal) {
      this.value = value;
      this.callback(value);
    }
  }
}

class MyVue {
  constructor(options, prop) {
    this.$options = options;
    this.$data = options.data;
    this.$prop = prop;
    this.$el = document.querySelector(options.el);
    this.init();
  }
  init() {
    console.log('实例化Observer')
    new Observer(this.$data);
    console.log('实例化Watcher')
    new Watcher(this, this.$prop, value => {
      this.$el.textContent = value;
    });
    console.log('读取props')
    this.$el.textContent = this.$data[this.$prop]; // 此处就要触发一次observer的get方法
  }
}


const vm = new MyVue({
    el: "#app",
    data: {
      name: "特朗普"
    }
}, "name");
// 在控制台输入vm.$data.name = '拜登' 就可以看到视图发生变化
</script>
</html>
```