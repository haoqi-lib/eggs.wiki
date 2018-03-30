https://github.com/camsong/blog/issues/3

https://jigsawye.gitbooks.io/mostly-adequate-guide/content/ch3.html#8th-grade-math
https://llh911001.gitbooks.io/mostly-adequate-guide-chinese/content/ch3.html#%E8%BF%BD%E6%B1%82%E2%80%9C%E7%BA%AF%E2%80%9D%E7%9A%84%E7%90%86%E7%94%B1

https://haoqicat.com/fp 的内容很多也适合移动到书中。


# 一个概念就是函数式编程的全部

函数式编程是一种编程范式，其他两种常见的范式就是命令式编程和咱们所熟悉的面向对象编程。函数式编程思想是几十年前提出的，但是一直没有在产业界大火，直到最近 react 和 redux 火起来，大家对函数式编程的兴趣迅速被点燃。

### 函数就是转换器

函数式编程，关心的是输出和输出，函数参数就是输入，经过运算，返回值就是输出。每一个函数就是一个数据的转换器。程序中，数据从一个函数中流出，又流入另外一个函数，然后继续流入另外一个函数，就像一条管道。

下面的方式不是函数式编程的思路：

index.js

```js
let name = `Peter`

let greeting = `Hi, I'm`

console.log(greeting + name)
```

能够顺利完成任务。但是这个属于命令式编程了。

下面的是：

index.js

```js
const greet = name => `Hi, I'm ${name}`
const result = greet('Peter')
console.log(result)
```

`greet` 是一个函数，拿到输入 `name` ，给出的输出是一个更长一些的字符串，保存到 `result` 中。

命令行中，执行 `node index.js` 可以一样打印出 `Hi, I'm Peter` 。

### 纯函数

函数式编程中的函数，必须是纯函数。“纯”的意思就是，给定相同的输入永远会得到相同的输出，同时没有副作用。

所谓副作用，就是在函数内部做的跟运算最终的返回值没有关系的那些事，例如打印，发网络请求，存盘。

所以纯函数不能依赖于全局变量来运算结果，而要完全依赖于参数来运算输出，同时不能修改作为输入的变量，这个涉及到了函数式编程的另外一个重要概念 immutability 不变性，后面还会介绍到。例如下面的函数就不是纯函数。

```js
let name = `Peter`

const greet = () => console.log(`Hi, I'm ${name}`)
```

一方面，greet 函数中使用了全局变量，另外里面的打印语句属于副作用，没有关注运算返回值。

而对于纯函数

```js
const greet = name => `hi, i'm ${name}`
greet('Peter')
```

输出的内容，也就是 `Hi, I'm Peter` ，是完全由输入， 也就是 `Peter` ，决定的。并且函数内部的语句也完全关注于运算返回值，而没有做任何其他事情。

测试纯函数只需要传入必要的输入即可，没有任何环境需要被创建。容易测试的代码，即使不写测试，也是好代码。

理解了纯函数的概念，就理解的函数式编程的骨架，其他函数式编程的概念可以说都是纯函数概念的衍生品。


## immutable.js

当我们认为一个数据具有不变性之后，如果要进行修改操作，就需要先拷贝它。所以就像之前的这个例子，如果我想改其中一个 room ，就需要重新创建一个新的数组。对于小型数据，这样做也没什么。但是如果数据本身很复杂，每次修改一点点就拷贝整个数据，就非常低效甚至麻烦了。解决这个问题就是采用 **持久化数据结构**（ presistant ）。持久化数据结构的本质是采用树形结构的方式，让我们可以每次只去修改一个大数据的某个分支，这样可以达成的效果是，虽然我们没有每次都拷贝数据，但是各个老版本都可以得以保留。

immutable.js 可以保证不用拷贝原始数据，同时又保证不变性。所以可以大大提高程序的执行效率。

使用 immutable.js ，比使用其他的持久化数据工具，例如 mori 的好处就是，它的 API 是 JS First 的，如果你是 JS 开发者，熟悉 ES6 ，就会很快上手 immutable.js 。另外，immutable.js 也是 facebook 的产品，配合 react 使用非常适合。

```js
let f = Immutable.List.of(1, 2)
let t = f.push(3)
```

这里的 push 不会修改 f 的。
