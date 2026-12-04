---
lang: zh-CN
---

> 收录 JS 语言章已补充的 155 条追问与参考回答。
> 完整上下文见 `~/Documents/ks/01-JS语言`。

# 类型与转换

## 为什么 19 位 ID 必须用 string？

**追问**

> GraphQL/JSON 接口如何定义大整数？

**追问参考**

GraphQL 用自定义标量（BigInt/Long）并在服务端解析为字符串；JSON 中统一以 string 传输，前端类型声明为 string，避免超过 MAX_SAFE_INTEGER 后精度丢失。确需运算时再转 BigInt，不要依赖 Number。

## 解释 == 和 === 的区别，并举例说明

**追问**

> `` `Object.is()` `` 和 `===` 有什么区别？React内部的比较机制（如`useEffect`依赖对比）用的是哪个？

**追问参考**

Object.is 与 === 基本一致，但 Object.is(NaN, NaN) 为 true、Object.is(+0, -0) 为 false。React 的依赖比较（useEffect/useMemo 等）使用 Object.is，所以 +0 与 -0 会被视为不同值。

## 0.1 + 0.2 === 0.3 的结果是什么？为什么？

**追问**

> 1. `Number.EPSILON` 适合解决什么问题？
> 2. 为什么金额通常用“分”作为整数单位存储？
> 3. `toFixed` 有哪些舍入边界问题？

**追问参考**

Number.EPSILON 是 1 与大于 1 的最小双精度数之差，适合作为绝对误差下限；金额用「分」存整数规避二进制小数；toFixed 采用近似舍入，1.005 等边界值可能得到意外结果，不要用于金额判定。

## BigInt 能否直接替代所有 Number？

**追问**

> 如何设计 BigInt 序列化？

**追问参考**

JSON.stringify 不支持 BigInt，序列化前要转成字符串（或自定义 replacer），反序列化时按契约转回 BigInt；接口里明确「大整数用 string」，避免前后端类型不一致。

## IME 输入为什么会触发误提交？

**追问**

> 移动端软键盘怎么办？

**追问参考**

组合输入期间用 compositionstart/end 或 isComposing 阻止 Enter 提交；移动端软键盘的 Enter 可能是换行或完成，要结合输入法状态判断。

## 解释JavaScript 中的"假值"（falsy values）有哪些？

**追问**

> 1. `||` 和 `??` 的区别是什么？
> 2. 为什么 `[] == false` 是 true，但 `Boolean([])` 是 true？
> 3. Vue/React 条件渲染中如何避免 `0` 被隐藏或误显示？

**追问参考**

`||` 对所有假值兜底，`??` 只在 null/undefined 时兜底。`[] == false` 为 true 是因为 ToPrimitive([]) 得到空字符串，再转数字为 0；Boolean([]) 为 true 是因为对象恒为真值。

## JavaScript 中的包装对象是什么？

**追问**

> 1. 为什么原始字符串能调用 `toUpperCase()`？
> 2. `String('1')` 和 `new String('1')` 有什么区别？
> 3. 为什么 `new Boolean(false)` 在条件判断中会进入 true 分支？

**追问参考**

原始值访问属性时会临时装箱；String('1') 返回原始值，new String('1') 返回对象；new Boolean(false) 是对象，条件判断为 true。

## 请解释JavaScript 中的原始数据类型有哪些？

**追问**

> 原始类型和引用类型在内存中的存储方式有什么区别？这如何影响赋值、比较和函数传参的行为？

**追问参考**

原始值按值存储，赋值与传参复制值，比较比较值；引用类型变量存引用，赋值与传参复制引用，比较比较地址，修改共享对象会互相可见。

## 解释JavaScript 中的装箱和拆箱操作

**追问**

> 1. `valueOf` 和 `toString` 在对象转原始值时谁先调用？
> 2. 为什么 `new Number(1) == 1` 可能为 true，但 `new Number(1) === 1` 为 false？
> 3. Symbol 为什么不能用 `new Symbol()` 创建？

**追问参考**

ToPrimitive 先看 Symbol.toPrimitive，再 valueOf，再 toString；new Number(1) == 1 为 true（拆箱），=== 为 false（类型不同）；Symbol 不能用 new，避免包装对象语义混淆。

## JavaScript中 undefined 和 null 的区别是什么？

**追问**

> 可选链操作符 `?.` 和空值合并操作符 `??` 是如何处理null和undefined的？它们与 `&&` 和 `||` 有什么区别？

**追问参考**

`?.` 只在 null/undefined 时短路返回 undefined；`??` 只在 null/undefined 时取右值；`&&` 与 `||` 按真值判断，会把 0、''、false 也当作需要兜底的情况。

## 什么是NaN？如何检测一个值是否为NaN？

**追问**

> 1. `isNaN` 和 `Number.isNaN` 的区别是什么？
> 2. 为什么 NaN 不等于自身？
> 3. `Object.is(NaN, NaN)` 和 `NaN === NaN` 为什么不同？

**追问参考**

全局 isNaN 会先做类型转换，`isNaN('abc')` 为 true；Number.isNaN 只在参数本来就是 NaN 时为 true。NaN 不等于自身是 IEEE 754 的规定；判断用 Number.isNaN，需要同时区分 +0/-0 时用 Object.is。

## Symbol.for()和Symbol()的区别

**追问**

> 1. 全局 Symbol 注册表在不同 iframe 中共享吗？
> 2. 为什么 `Symbol.keyFor(Symbol('x'))` 返回 `undefined`？
> 3. 如何避免 `Symbol.for` 的 key 冲突问题？

**追问参考**

全局 Symbol 注册表按 realm 共享，跨 iframe 不共享；keyFor 只对注册表 Symbol 有效；用命名空间前缀降低 key 冲突。

## Symbol.iterator的作用是什么？

**追问**

> 1. 为什么普通对象不能用 `for...of`？
> 2. `Symbol.iterator` 和 `Symbol.asyncIterator` 有什么区别？
> 3. `yield*` 在迭代器委托中的作用是什么？
> 4. 如何让一个对象既可以迭代又可以重置迭代？

**追问参考**

普通对象没有默认迭代器；asyncIterator 用于异步迭代；yield* 委托另一个迭代器；需要重置时返回新迭代器或提供 reset。

## 什么是Symbol？它的特点是什么？

**追问**

> 1. `Symbol.for('key')` 和 `Symbol('key')` 的区别是什么？
> 2. `JSON.stringify` 为什么忽略 Symbol 键属性？
> 3. 如何获取对象上所有 Symbol 键属性？

**追问参考**

Symbol.for 走全局注册表，Symbol() 每次唯一；JSON.stringify 忽略 Symbol 键；用 Object.getOwnPropertySymbols 获取。

## Number('123abc') 和 parseInt('123abc') 的结果分别是什么？

**追问**

> 1. `Number('')`、`Number(null)`、`Number(undefined)` 分别是什么？
> 2. `parseInt('12.8px', 10)` 和 `parseFloat('12.8px')` 有什么区别？
> 3. 为什么 `isNaN('abc')` 和 `Number.isNaN('abc')` 结果不同？
> 4. 表单金额输入为什么不能简单使用 `parseFloat` 后提交？

**追问参考**

Number('')=0、Number(null)=0、Number(undefined)=NaN；parseInt 解析整数前缀，parseFloat 解析浮点前缀；金额不要用 parseFloat 直接提交，按最小单位整数处理。

## Object.prototype.toString.call() 方法的作用是什么？

**追问**

> 1. 为什么 `Array.prototype.toString.call([1,2])` 和 `Object.prototype.toString.call([1,2])` 结果不同？
> 2. `Symbol.toStringTag` 会如何影响结果？
> 3. 如何封装一个 `getType(value)` 工具函数？

**追问参考**

Array.prototype.toString 会调用 join，Object.prototype.toString 返回 [object Array]；Symbol.toStringTag 可自定义标签；getType 用 toString.call 并切片。

## typeof null 返回什么值？为什么？

**追问**

> `typeof` 操作符能区分哪些类型？对于它无法区分的类型（如null、数组、日期），有哪些更精确的检测方法？

**追问参考**

typeof 能区分 undefined、boolean、number、string、symbol、bigint、function 与 object，但 null、数组、日期都返回 object。精确检测用 Array.isArray、instanceof，或 Object.prototype.toString.call(x) 得到 `[object Date]` 这类标签。

## 如何使用Symbol创建对象的私有属性？

**追问**

> 1. Symbol 私有和 `#` 私有字段在枚举性上有什么不同？
> 2. 如何用 Proxy 拦截 `Object.getOwnPropertySymbols` 来增强 Symbol 私有？
> 3. 为什么说 `#` 私有字段是 JavaScript 第一个真正意义上的私有机制？

**追问参考**

Symbol 属性可被 getOwnPropertySymbols 枚举，不是真私有；# 字段是语言级私有，外部无法访问；Proxy 可拦截但仍受语言限制。

## 内置Symbol有哪些？举例说明

**追问**

> 1. `Symbol.species` 有什么实际应用场景？
> 2. `Symbol.toPrimitive` 和 `valueOf/toString` 的优先级关系是什么？
> 3. 如果同时定义了 `Symbol.toPrimitive` 和 `valueOf`，哪个优先？
> 4. `Symbol.unscopables` 在现代 JavaScript 中还有意义吗？

**追问参考**

species 控制派生对象构造；toPrimitive 优先于 valueOf/toString；unscopables 用于 with 兼容，现代代码基本不用。

## 如何准确地比较两个浮点数是否相等？

**追问**

> 1. 固定 epsilon 和相对误差有什么区别？
> 2. 为什么 `toFixed` 不适合作为通用精度计算方案？
> 3. 前端金额计算为什么常用“分”而不是“元”？

**追问参考**

固定 epsilon 适合同量级的小数比较；相对误差按 `|a-b|/max(|a|,|b|)` 缩放，适合跨量级。工程上可用 `|a-b| <= max(eps, rel*max(|a|,|b|))`；toFixed 只用于展示，不用于判定相等。

## 如何创建Symbol？Symbol的用途有哪些？

**追问**

> 1. `Symbol.for('key')` 的全局注册表在跨 iframe/realm 中是否共享？
> 2. 如果意外用 `Symbol.for` 覆盖了内置 Symbol 会发生什么？
> 3. `description` 和 `key` 有什么区别？

**追问参考**

Symbol.for 的注册表跨 realm 共享；覆盖内置 Symbol 不会改变语言内部行为，只会影响按名字查找的代码；description 是描述，key 是注册表键。

## 如何判断一个变量是否为数组？

**追问**

> 类数组对象（如NodeList、arguments、HTMLCollection）和真正的数组有什么区别？如何将类数组转换为数组？

**追问参考**

类数组有 length 和索引但没有数组方法；Array.from、展开或 slice.call 可转真数组；Array.isArray 跨 realm 可靠。

## 为什么标题不能作为检查项唯一键？

**追问**

> 旧数据如何补 ID？

**追问参考**

标题会变且可重复；用稳定 ID（服务端生成或 UUID），旧数据按内容哈希加迁移脚本补 ID 并保留映射。

## 如何检测一个变量的数据类型？

**追问**

> 1. `typeof null` 为什么是 object？
> 2. `instanceof` 的判断原理是什么？
> 3. `Symbol.toStringTag` 如何影响 `Object.prototype.toString.call`？

**追问参考**

typeof null 为 object 是历史遗留；instanceof 沿原型链判断；Symbol.toStringTag 影响 toString.call 的标签。

## 什么是类型转换？隐式转换和显式转换有什么区别？

**追问**

> JavaScript中的 `==` 比较时，两个不同类型的值是按什么规则进行转换的？能否画出完整的转换流程？

**追问参考**

显式用 Number/String/Boolean，隐式发生在运算符与比较；== 按 ToPrimitive/ToNumber 规则转换，建议优先用 ===，并用规范流程图辅助记忆。

## 自动发送消息如何防双发？

**追问**

> React Strict Mode 下如何验证？

**追问参考**

用请求 id 或幂等键加提交锁；StrictMode 下 effect 会双调用，确保清理与幂等，并用测试验证只提交一次。

## 输入长度为什么不能只看 length？

**追问**

> 如何统计 grapheme？

**追问参考**

length 是 UTF-16 码元数，emoji 和组合字符会偏大；用 Intl.Segmenter 按 grapheme 统计。

# 是语言级私有，TS private 仅编译期；Proxy 不能拦截 # 字段；#field in obj 可检测；JSON.stringify 忽略私有字段。

## ES6中如何定义一个类？

**追问**

> 1. class 和普通构造函数在 `typeof` 和调用方式上有什么区别？
> 2. class 内部为什么默认是严格模式？
> 3. class 方法为什么不可枚举？这对 `for...in` 有什么影响？
> 4. 如何用 ES5 完整模拟一个 ES6 class？

**追问参考**

class 是构造函数的语法糖，必须用 new 调用，typeof 仍为 function；类体默认严格模式；原型方法不可枚举；ES5 模拟要组合构造函数、原型链与属性描述符。

## 解释JavaScript 中的继承机制

**追问**

> 1. 原型链继承有什么问题？
> 2. class extends 底层做了什么？
> 3. 为什么子类 constructor 里要先调用 `super()`？
> 4. 组合和继承如何取舍？
> 5. 方法放在构造函数里和原型上有什么区别？

**追问参考**

原型链继承会共享引用属性；class extends 建立 constructor 与 prototype 两条链；子类 constructor 必须先 super() 初始化 this；组合通常优于继承；方法放原型避免每实例复制。

## Object.create() 方法的作用和用法

**追问**

> 1. `Object.create()` 和 `new` 有什么区别？
> 2. `Object.create(null)` 有什么优缺点？
> 3. 如何判断 `Object.create` 创建对象的原型？
> 4. 第二个参数里的 `enumerable`、`writable` 是什么？

**追问参考**

Object.create 直接指定原型，new 还会执行构造函数；Object.create(null) 无原型适合字典；getPrototypeOf 可查原型；第二参数是属性描述符，默认不可枚举、不可写。

## Object.keys() 、 Object.values() 、 Object.entries() 的区别

**追问**

> 1. `Object.entries()` 和 `for...in` 的遍历范围有什么区别？
> 2. 如何把 entries 数组转回对象？
> 3. Symbol 属性为什么不会出现在 `Object.keys()` 中？
> 4. 如何获取不可枚举属性？

**追问参考**

entries 只遍历自有可枚举字符串键，for...in 含继承可枚举；Object.fromEntries 转回对象；Symbol 键不在 keys；不可枚举用 getOwnPropertyNames 或 Descriptors。

## proto 和 prototype 的区别是什么？

**追问**

> 1. 为什么箭头函数没有 `prototype`？
> 2. `Object.getPrototypeOf()` 和 `__proto__` 有什么关系？
> 3. `constructor` 属性一定可靠吗？
> 4. `new` 如何连接实例和构造函数的 `prototype`？

**追问参考**

prototype 是函数属性，__proto__ 是实例的原型访问器；箭头函数没有 prototype；getPrototypeOf 与 __proto__ 等价；constructor 可被改写，不可靠；new 把实例 __proto__ 指向 prototype。

## hasOwnProperty 和 in 操作符的区别

**追问**

> 1. `for...in` 和 `Object.keys()` 有什么区别？
> 2. 为什么 `Object.hasOwn()` 比 `obj.hasOwnProperty()` 更稳？
> 3. 原型链属性会影响哪些判断？
> 4. 如何处理 `Object.create(null)` 创建的对象？

**追问参考**

in 含原型链，hasOwnProperty 只查自有；for...in 含继承可枚举；Object.hasOwn 不受对象覆盖影响；Object.create(null) 没有 hasOwnProperty；原型污染会让 in 误判。

## new 操作符的执行过程是什么？

**追问**

> 1. 如何手写一个简单的 `new`？
> 2. 构造函数返回对象会发生什么？
> 3. `new` 和 `call/apply` 的区别是什么？
> 4. 为什么箭头函数不能用 `new`？

**追问参考**

new 创建对象、连原型、执行构造函数、返回对象或原实例；手写用 Object.create(fn.prototype) 加 apply；构造函数返回对象会替换实例；箭头函数无 prototype 不能 new。

## super关键字的作用和用法

**追问**

> 1. `super()` 为什么必须在 `this` 之前调用？它和 `this` 初始化的关系是什么？
> 2. 为什么 `super` 在箭头函数中不可用？
> 3. `super` 在对象字面量中和在 class 中的行为完全一致吗？
> 4. 多级继承（A → B → C）中，C 的实例方法中 `super.method()` 查找的是哪个 prototype？

**追问参考**

super() 调用父构造函数并初始化 this，所以必须先于 this；super 在箭头函数中不可用；对象字面量的 super 指向原型；多级继承中 super.method 找父类原型。

## 如何冻结一个对象？

**追问**

> 1. `freeze`、`seal`、`preventExtensions` 有什么区别？
> 2. 如何判断对象是否被冻结？
> 3. 如何实现支持循环引用的深冻结？
> 4. 冻结数组后会发生什么？

**追问参考**

freeze 不可增删改，seal 可改不可增删，preventExtensions 只禁新增；isFrozen 判断；深冻结要递归并处理循环；冻结数组后不能改元素。

## 如何创建一个对象？有几种方式？

**追问**

> 1. 工厂函数和构造函数有什么区别？
> 2. class 和构造函数是什么关系？
> 3. `Object.create(null)` 适合什么场景？
> 4. 方法写在实例上和原型上有什么区别？

**追问参考**

可用字面量、构造函数、class、Object.create、工厂函数；工厂返回普通对象，构造函数用 new；class 是构造函数的语法糖；Object.create(null) 适合无原型字典；方法放原型共享。

## 什么是原型链？

**追问**

> 1. `prototype` 和 `__proto__` 有什么区别？
> 2. `new` 如何影响原型链？
> 3. 为什么方法通常放在原型上？
> 4. `Object.create()` 如何创建原型链？

**追问参考**

prototype 是函数属性，__proto__ 是对象原型；new 连接实例与 prototype；方法放原型共享；Object.create 可直接指定原型。

## 如何在类中定义getter和setter？

**追问**

> 1. getter/setter 和 `Proxy` 在拦截属性操作上有什么不同？
> 2. 为什么字段声明（`count = 0`）会覆盖原型上的 getter？
> 3. getter 中可以做异步操作吗？如果不能，怎么替代？

**追问参考**

getter/setter 在属性访问时执行，Proxy 可拦截更多操作；类字段会定义自有属性覆盖原型 getter；getter 不应异步，异步逻辑改用方法或状态。

## 如何实现一个简单的 new 操作符？

**追问**

> 1. `new` 操作符具体执行哪几步？
> 2. 构造函数返回对象和基本类型有什么区别？
> 3. 为什么 class 不能用 `apply` 调用？
> 4. `Object.create` 在手写 `new` 中起什么作用？

**追问参考**

new 四步：创建对象、连原型、执行构造函数、返回对象或实例；返回对象替换实例，返回基本类型忽略；class 只能用 new 调用；Object.create 用于连原型。

## 如何实现对象的深拷贝？

**追问**

> 1. 浅拷贝和深拷贝有什么区别？
> 2. JSON 深拷贝会丢失哪些信息？
> 3. 如何处理循环引用？
> 4. `structuredClone` 有哪些限制？
> 5. 状态管理里为什么不总是深拷贝？

**追问参考**

浅拷贝只复制第一层；JSON 会丢函数、Symbol、undefined、Date 与循环；循环用 WeakMap；structuredClone 不支持函数和 DOM；状态管理用不可变更新而非全量深拷贝。

## 如何实现类的继承？

**追问**

> 1. `class Child extends Parent` 在底层创建了哪几条原型链？
> 2. `super` 关键字在静态方法和实例方法中的 `this` 指向分别是什么？
> 3. 什么情况下不适合用 class 继承而该用组合？
> 4. 内置类（Array、Error）继承后，返回的实例类型是否正确？为什么？

**追问参考**

extends 建立 constructor 与 prototype 两条链；super 在静态方法指向父类，在实例方法指向父原型；组合优于继承；内置类继承要正确设置原型与 new.target。

## 什么是属性描述符？如何使用？

**追问**

> 1. 数据描述符和访问器描述符有什么区别？
> 2. 为什么 `defineProperty` 默认不可枚举？
> 3. Vue 2 为什么使用 `Object.defineProperty` 做响应式？
> 4. `configurable: false` 后还能改什么？

**追问参考**

数据描述符有 value/writable，访问器有 get/set；defineProperty 默认不可枚举、不可写、不可配置；Vue 2 用 defineProperty 劫持；configurable false 后不能改配置或删除。

## 抽象类在JavaScript中如何模拟？

**追问**

> 1. `new.target` 和 `this.constructor` 在抽象类检查中有什么不同？
> 2. 抽象类模拟能否在实例化时检查子类是否实现了所有抽象方法？如何实现？
> 3. TypeScript 的 `abstract` 关键字和 JS 模拟在行为上有什么区别？

**追问参考**

用 new.target 判断是否直接实例化；this.constructor 可被子类改写，不如 new.target 可靠；可在构造时检查抽象方法是否实现；TS abstract 只在编译期。

## 服务端字段错误如何映射回前端，而不耦合实现细节？

**追问**

> 如何为嵌套数组字段设计稳定路径？

**追问参考**

服务端返回字段路径（如 items[0].name），前端用稳定 path 映射到表单；嵌套数组用索引或稳定 id，避免依赖展示顺序。

## 构造函数和普通函数的区别

**追问**

> 1. `new` 操作符具体做了什么？
> 2. 构造函数返回基本类型和对象有什么区别？
> 3. 为什么箭头函数不能被 `new` 调用？
> 4. class 和构造函数有什么关系？

**追问参考**

构造函数用 new 创建实例，普通函数直接调用；new 四步；返回对象会替换实例；箭头函数不能 new；class 是构造函数的语法糖。

## 标签总汇为什么应从当前树派生而非重复存储

**追问**

> 怎样用属性测试证明所有 tag count 之和与当前树一致？

**追问参考**

从当前树派生可避免重复存储；用属性测试生成随机树，断言各 tag 计数之和等于节点总数。

## 如何检查对象是否具有某个属性？

**追问**

> 1. `in` 和 `hasOwnProperty` 有什么区别？
> 2. `Object.create(null)` 为什么没有 `hasOwnProperty`？
> 3. 如何判断一个字段存在但值为 `undefined`？
> 4. 什么是原型污染，它和属性检测有什么关系？

**追问参考**

in 含原型，hasOwnProperty 只查自有；Object.create(null) 没有 hasOwnProperty；判断存在但值为 undefined 用 'key' in obj；原型污染会让 in 误判。

## 类中的静态方法如何定义和使用？

**追问**

> 1. 静态方法和实例方法在原型链上的位置有什么不同？
> 2. 子类如何重写父类的静态方法？
> 3. `static` 块（`static {}`）的用途是什么？

**追问参考**

static 方法挂在构造函数上，不在 prototype；子类可重写；static 块用于类定义时的初始化。

## 类的实例方法和原型方法的区别

**追问**

> 1. 原型方法和实例方法在 `this` 绑定上有什么不同？
> 2. 为什么 class 的原型方法默认不可枚举？这对 `for...in` 有什么好处？
> 3. 原型方法在子类继承中如何被覆写？

**追问参考**

原型方法共享、this 指向调用者；class 原型方法不可枚举，for...in 不会遍历；子类通过原型链覆写。

## 类的构造函数如何定义？

**追问**

> 1. 子类不写 constructor 时引擎会自动添加什么？
> 2. constructor 为什么不能是 async 函数？异步初始化如何实现？
> 3. constructor 返回一个不同的对象会有什么后果？

**追问参考**

子类不写 constructor 时自动 constructor(...args){super(...args)}；constructor 不能是 async；返回不同对象会替换实例。

## 类的继承如何实现方法重写？

**追问**

> 1. 方法重写和原型链的关系是什么？
> 2. `super.method()` 中的 `this` 指向子类实例还是父类实例？
> 3. 如何在重写时部分保留父类逻辑？
> 4. 箭头函数可以作为重写的方法吗？为什么？

**追问参考**

重写是在子类原型上定义同名方法；super.method() 的 this 是子类实例；可调用 super 保留父逻辑；箭头函数无自己的 this，不适合作为重写方法。

## 类的装饰器（decorator）概念及用法

**追问**

> 1. 装饰器的执行时机是什么时候？类实例化时还是类定义时？
> 2. 多个装饰器叠加时，执行顺序是怎样的？
> 3. 装饰器和 HOC（高阶组件）在 React 中的关系是什么？
> 4. 原生装饰器提案和 TypeScript 的 `experimentalDecorators` 有什么不同？

**追问参考**

装饰器在类定义时执行，不是实例化时；多个装饰器由下到上应用；与 HOC 类似但作用于类或方法；原生提案与 TS experimentalDecorators 语义不同。

## 类表达式和类声明的区别

**追问**

> 1. 类声明在块级作用域中的行为是什么？
> 2. 命名类表达式的内部名称可以在外部访问吗？
> 3. 类表达式在混入模式中为什么比类声明更合适？

**追问参考**

类声明有 TDZ，处于块级作用域；命名类表达式的内部名只在该类内可见；混入模式用表达式更灵活。

## 如何遍历对象的属性？

**追问**

> 1. `for...in` 和 `Object.keys()` 有什么区别？
> 2. 如何遍历 Symbol 属性？
> 3. 不可枚举属性如何获取？
> 4. 为什么不建议用 `for...in` 遍历数组？

**追问参考**

for...in 含继承可枚举；Object.keys 只自有可枚举；Symbol 用 getOwnPropertySymbols；不可枚举用 getOwnPropertyNames；数组用 for...of 或索引，不用 for...in。

# 作用域、闭包与 this

## 解释ES6中函数声明在块级作用域中的行为

**追问**

> 为什么在团队规范里常常禁止块级函数声明？
> 参考答案：因为它同时受严格模式、非严格模式、转译结果和运行环境影响，读者需要额外推理。用函数表达式或提前声明函数可以让作用域和初始化时机更明确。

**追问参考**

因为它同时受严格模式、非严格模式、转译结果和运行环境影响；用函数表达式或提前声明函数可以让作用域和初始化时机更明确。

## ES6函数参数默认值的用法

**追问**

> 1. `function f(a = b, b = 1) {}` 调用 `f()` 会怎样？为什么？
> 2. 默认参数和 `arguments` 对象的关系是什么？`arguments.length` 会受默认值影响吗？
> 3. 如何用默认参数实现"必需参数"校验？
> 4. `function f({ a = 1 } = {})` 和 `function f({ a } = { a: 1 })` 的区别是什么？
> 5. 默认参数表达式有副作用时（如修改外部变量），调用行为是怎样的？

**追问参考**

f() 中 a=b 先求值，b 尚未初始化，抛 ReferenceError；默认参数不改变 arguments.length；用 required() 抛错；{a=1}={} 与 {a}={a:1} 的默认层级不同；默认表达式每次调用求值，副作用会执行。

## 解释JavaScript 中的作用域链

**追问**

> 1. 作用域链和原型链分别解决什么问题？
> 2. 闭包为什么能访问外层函数已经执行完的变量？
> 3. ES Module 的模块作用域和浏览器全局作用域有什么区别？

**追问参考**

作用域链找变量，原型链找属性；闭包保留外层词法环境；ESM 是模块作用域，不挂到全局。

## call 、 apply 、 bind 方法的区别和用法

**追问**

> 1. 如何手写简化版 `call`？
> 2. `bind` 返回的函数被 `new` 调用时，`thisArg` 还生效吗？
> 3. `Object.prototype.toString.call(value)` 为什么能判断类型？
> 4. `apply` 和展开运算符 `...` 有什么关系？
> 5. 为什么箭头函数不能用 `call` 改变 `this`？

**追问参考**

call/apply 立即调用，bind 返回新函数；手写 call 用临时属性；bind 后 new 会忽略 thisArg；toString.call 用内部 [[Class]]；apply 与展开类似；箭头函数无自己的 this。

## const 声明的对象可以修改吗？

**追问**

> 1. `const` 和 `Object.freeze` 有什么区别？
> 2. 如何实现深冻结？
> 3. 为什么 React 状态不建议原地修改？
> 4. `const arr = []` 后能不能 `push`？

**追问参考**

const 只锁绑定，不锁内容；freeze 是浅冻结；深冻结需递归；React 需要新引用触发更新；const arr 可以 push。

## let 、 const 和 var 的区别

**追问**

> 1. 什么是暂时性死区？
> 2. `const` 对象为什么还能修改属性？
> 3. `var` 在 for 循环闭包中有什么问题？
> 4. 全局 `var` 和全局 `let` 有什么区别？

**追问参考**

TDZ 是声明前不可访问；const 对象属性可改；var 在 for 中共享绑定导致闭包问题；全局 var 挂 window，let 不挂。

## this 关键字在不同情况下指向什么？

**追问**

> 1. 箭头函数为什么不能作为构造函数？
> 2. `bind` 返回的函数再被 `new` 调用时发生什么？
> 3. DOM 事件里普通函数和箭头函数的 `this` 有什么差异？
> 4. 为什么 Vue 3 `setup` 不推荐使用 `this`？
> 5. `obj.method.call(other)` 中隐式绑定和显式绑定谁优先？

**追问参考**

箭头函数无自己的 this/arguments，不能 new；bind 后 new 忽略 thisArg；DOM 普通函数 this 指向元素，箭头指向外层；Vue 3 setup 不用 this；显式绑定优先于隐式。

## for循环中使用 let 和 var 的区别

**追问**

> 为什么 `for (let i = 0; i < 3; i++)` 中的 `i++` 仍然能影响下一轮？
> 参考答案：每轮迭代会基于上一轮结束后的值创建新的绑定。不是三轮互不相关的变量，而是每轮都有独立绑定，同时迭代更新会把值传递到下一轮。

**追问参考**

每轮迭代会基于上一轮结束后的值创建新的绑定；三轮不是互不相关的变量，而是每轮独立绑定，迭代更新会传递到下一轮。

## 什么时候不应该使用箭头函数？

**追问**

> React 类组件里为什么常见箭头函数类字段？
> 参考答案：它能让事件回调稳定绑定组件实例，避免在构造函数里手动 `bind`。代价是函数挂在实例上，而不是原型上。

**追问参考**

它能让事件回调稳定绑定组件实例，避免在构造函数里手动 bind；代价是函数挂在实例上，而不是原型上。

## 如何使用参数默认值实现必需参数检查？

**追问**

> 1. 如果用 `required()` 但传入 `null`，会发生什么？如何处理？
> 2. 默认值表达式中可以引用后面的参数吗？为什么？
> 3. 解构参数中如何使用 `required()` 模式？
> 4. 这种模式和 TypeScript 的必需参数有什么本质区别？

**追问参考**

传 null 不会触发默认值，需要显式判断；默认表达式不能引用后面的参数（TDZ）；解构中同样用 required()；TS 只在编译期检查。

## 如何使用扩展运算符合并数组？

**追问**

> 1. `[...arr]` 和 `arr.slice()` 有什么区别？哪种更通用？
> 2. 扩展运算符在对象中（`{...obj}`）和在数组中（`[...arr]`）的行为有什么不同？
> 3. 如何对包含引用类型的数组做深拷贝合并？
> 4. `Array.from()` 和 `[...iterable]` 有什么区别？
> 5. 为什么 `Math.max(...hugeArray)` 在数组很大时会报错？

**追问参考**

[...arr] 与 slice 都是浅拷贝，slice 更通用（类数组、旧环境）；对象 spread 与数组 spread 机制不同；深拷贝用 structuredClone；Array.from 可映射类数组；Math.max(...huge) 会栈溢出。

## 函数声明和函数表达式有什么区别？

**追问**

> 1. 函数声明和 `var` 声明同名时，提升顺序如何影响结果？
> 2. 命名函数表达式和匿名函数表达式在递归、调试时有什么差异？
> 3. 箭头函数和普通函数表达式在 `this`、`arguments`、`new` 上有什么区别？

**追问参考**

函数声明提升且可在定义前调用；表达式按赋值时机；同名时提升顺序影响结果；命名表达式便于递归和调试；箭头函数在 this、arguments、new 上不同。

## 解释函数式编程中的纯函数概念

**追问**

> 1. 纯函数和幂等函数有什么区别？
> 2. 为什么 reducer 通常要求是纯函数？
> 3. `Array.prototype.sort` 为什么容易破坏纯函数？
> 4. 如何测试包含副作用的业务流程？
> 5. 纯函数为什么更容易做缓存？

**追问参考**

纯函数无副作用且同输入同输出；幂等是多次执行结果相同；reducer 需可预测；sort 会原地修改；副作用流程用集成测试；纯函数易缓存。

## 什么是函数提升（hoisting）？

**追问**

> 1. 为什么 `typeof undeclared` 不报错，但 `typeof letVar` 在 TDZ 中会报错？
> 2. 函数声明和变量声明同名时，最终访问到的是什么？
> 3. ES Module 顶层作用域和普通脚本顶层作用域有什么区别？

**追问参考**

typeof 未声明变量不报错，TDZ 中 typeof 会抛错；同名函数声明通常覆盖 var；ESM 顶层是模块作用域。

## 函数的 length 属性表示什么？

**追问**

> 1. 默认参数为什么会影响函数 `length`？
> 2. `bind` 之后函数 `length` 如何变化？
> 3. `fn.length` 和 `arguments.length` 有什么区别？
> 4. 手写 curry 时依赖 `fn.length` 有什么问题？
> 5. 解构参数在 `length` 中如何统计？

**追问参考**

length 是第一个默认值之前的形参个数；bind 后 length 可能变化；fn.length 与 arguments.length 不同；curry 依赖 length 遇默认参数会失效；解构参数计为 1。

## 函数的 name 属性在ES6中的变化

**追问**

> 1. `const f = function g() {}` 中，`f.name` 是 `'f'` 还是 `'g'`？为什么？
> 2. 经过 `bind` 两次的函数，`name` 是什么？
> 3. 为什么不能依赖 `name` 属性做运行时分支判断？
> 4. 如何让装饰器包装后的函数保留原函数名？

**追问参考**

const f=function g(){} 的 f.name 是 'f'（推断名）；bind 后为 'bound f'；不要依赖 name 做分支；装饰器可用 defineProperty 保留 name。

## 剩余参数与arguments对象的区别

**追问**

> 1. `arguments` 在严格模式和非严格模式下有什么行为差异？
> 2. `function f(a, ...b) {}` 中 `f.length` 是多少？为什么？
> 3. 如何在箭头函数中获取所有参数？
> 4. rest 参数和解构赋值能同时使用吗？怎么写？

**追问参考**

arguments 是类数组，严格模式不与形参联动；f(a,...b) 的 length 是 1；箭头函数用 rest 获取参数；rest 可与解构组合。

## 剩余参数（rest parameters）和扩展运算符的区别

**追问**

> 1. rest 参数为什么不计入 `function.length`？
> 2. `Object.assign()` 和对象 spread 有什么区别？
> 3. spread 展开字符串 `[...'abc']` 的结果是什么？为什么？
> 4. 如何用 rest + spread 实现一个简单的函数柯里化？
> 5. TypeScript 中 rest 参数的类型标注怎么写？

**追问参考**

rest 不计入 length；Object.assign 触发 setter，spread 定义属性；[...'abc'] 按码点展开；rest+spread 可实现 curry；TS 用 ...args: T[]。

## 什么是回调函数？

**追问**

> 1. 同步回调和异步回调有什么区别？
> 2. 为什么回调地狱难维护？
> 3. Node.js 的 error-first callback 是什么？
> 4. 异步回调里的异常为什么外层捕获不到？
> 5. Promise 如何改善回调的错误处理？

**追问参考**

同步回调立即执行，异步回调稍后；回调地狱难在错误与顺序；Node 用 error-first；异步回调的异常外层 try 捕获不到；Promise 统一错误链。

## 在什么情况下使用 let 、 const 、 var ？

**追问**

> 为什么很多团队 ESLint 会同时开启 `prefer-const` 和 `no-var`？
> 参考答案：`prefer-const` 强制把不会重新赋值的变量声明成 `const`，让变量意图更清晰；`no-var` 避免函数作用域、变量提升和重复声明带来的历史问题。两者一起用，本质上是在让声明方式承担“代码说明书”的作用。

**追问参考**

prefer-const 强制把不重新赋值的变量声明成 const，让意图更清晰；no-var 消除函数作用域与提升带来的问题。

## 如何在箭头函数中访问 arguments 对象？

**追问**

> 为什么不建议在箭头函数里读取外层 `arguments`？
> 参考答案：它读到的不是当前箭头函数的参数，而是外层普通函数的参数。代码一旦移动位置，含义就变，维护风险高。

**追问参考**

它读到的不是当前箭头函数的参数，而是外层普通函数的参数；代码一旦移动位置含义就变，维护风险高。

## 什么是块级作用域？

**追问**

> 1. `let` 在 for 循环中为什么能解决闭包问题？
> 2. 块级作用域和函数作用域有什么区别？
> 3. TDZ 和块级作用域有什么关系？
> 4. 块级函数声明为什么不建议依赖？

**追问参考**

let 每轮迭代新绑定，解决闭包共享；块级作用域限于 {}，函数作用域是整个函数；TDZ 是块级绑定的初始化前状态；块级函数声明行为受严格模式与转译影响。

## 如何实现函数的柯里化（currying）？

**追问**

> 1. 柯里化和偏函数有什么区别？
> 2. `fn.length` 遇到默认参数会发生什么？
> 3. 如何让 curry 支持占位符？
> 4. 柯里化在 Redux 中间件或函数组合里有什么应用？
> 5. 什么时候对象参数比柯里化更合适？

**追问参考**

柯里化一次一个参数，偏函数固定部分参数；fn.length 遇默认参数会变小；占位符需自定义；Redux 中间件用柯里化组合；参数多时对象更清晰。

## 什么是尾调用优化？JavaScript支持吗？

**追问**

> 1. 尾调用和尾递归有什么区别？
> 2. 为什么 `return fn() + 1` 不是尾调用？
> 3. JavaScript 中深度遍历树如何避免栈溢出？
> 4. Trampoline 的核心思想是什么？
> 5. 为什么主流 JS 引擎没有普遍启用 proper tail calls？

**追问参考**

尾调用是函数最后一步调用另一个函数；return fn()+1 不是尾调用；深遍历用显式栈或迭代；trampoline 用循环展开；主流引擎没有普遍启用 proper tail calls。

## 扩展运算符在对象中的应用

**追问**

> 1. `{...obj}` 和 `Object.assign({}, obj)` 在什么场景下行为不同？
> 2. 为什么 Redux reducer 中用扩展运算符而不是直接修改 state？
> 3. 嵌套超过三层时，手动展开有什么替代方案？
> 4. `{...null}`、`{...undefined}`、`{...123}` 分别返回什么？
> 5. 如何用解构剩余属性实现"从对象中删除某个 key"？

**追问参考**

spread 定义属性，Object.assign 触发 setter；Redux 用新对象避免原地修改；深层用结构共享或 immer；{...null} 等返回 {}；解构剩余可删除 key。

## 扩展运算符的实际应用场景

**追问**

> 1. `{...arr}` 和 `[...obj]` 分别会发生什么？
> 2. 为什么 `Math.max(...largeArray)` 可能报错？上限是多少？
> 3. 对象 spread 和数组 spread 在底层机制上有什么不同？
> 4. 如何用 spread 实现数组的深拷贝？
> 5. `[...str]` 和 `str.split('')` 在处理 emoji 时有什么区别？

**追问参考**

{...arr} 得到索引对象，[...obj] 会报错（不可迭代）；Math.max 参数上限会栈溢出；对象与数组 spread 机制不同；深拷贝用 structuredClone；[...str] 按码点，split('') 按码元。

## 什么是暂时性死区（TDZ）？

**追问**

> 1. 为什么说 `let/const` 也有提升？
> 2. `typeof` 为什么会在 TDZ 中报错？
> 3. 默认参数中有什么 TDZ 场景？
> 4. TDZ 和变量提升有什么关系？

**追问参考**

let/const 有提升但未初始化；typeof 在 TDZ 抛错；默认参数中引用后方参数会 TDZ；TDZ 是提升后的未初始化阶段。

## 如何理解变量提升在ES6中的变化？

**追问**

> 为什么 TDZ 中的变量不会去外层作用域查找同名变量？
> 参考答案：词法作用域在代码结构上已经确定。当前块中存在同名声明时，该名字会绑定到当前块的词法环境；即使还处于 TDZ，也不会跳过当前绑定去读取外层变量。

**追问参考**

词法作用域在代码结构上已经确定；当前块存在同名声明时，该名字会绑定到当前块；即使处于 TDZ，也不会跳过当前绑定去读外层变量。

## 什么是立即执行函数表达式（IIFE）？

**追问**

> 1. IIFE 为什么要用括号包起来？
> 2. IIFE 和闭包有什么关系？
> 3. ESM 出现后 IIFE 为什么变少了？
> 4. async IIFE 适合解决什么问题？
> 5. IIFE 前面为什么常加分号？

**追问参考**

括号让函数表达式被解析；IIFE 可形成闭包；ESM 提供模块作用域后变少；async IIFE 可替代顶层 await；前置分号避免 ASI。

## 箭头函数中的 this 指向问题

**追问**

> 为什么 `call` 不能改变箭头函数的 `this`？
> 参考答案：箭头函数创建时就没有自己的 `this` 绑定，内部 `this` 是词法捕获的外层值。`call` 只能影响有自身 `this` 绑定的普通函数。

**追问参考**

箭头函数创建时没有自己的 this 绑定，内部 this 是词法捕获的外层值；call 只能影响有自身 this 绑定的普通函数。

## 箭头函数可以作为构造函数吗？

**追问**

> 为什么工厂函数可以用箭头函数，而构造函数不可以？
> 参考答案：工厂函数只是普通调用并返回对象，不需要 `new`、`prototype` 或实例 `this`。构造函数依赖 `new` 创建实例，箭头函数不支持这个机制。

**追问参考**

工厂函数只是普通调用并返回对象，不需要 new、prototype 或实例 this；构造函数依赖 new 创建实例，箭头函数不支持这个机制。

## 箭头函数和普通函数的区别

**追问**

> 为什么对象方法里不建议写箭头函数？
> 参考答案：对象方法通常希望 `this` 指向调用对象。箭头函数没有自己的 `this`，它继承定义处外层 `this`，所以 `obj.method()` 也不会把 `this` 绑定到 `obj`。

**追问参考**

对象方法通常希望 this 指向调用对象；箭头函数没有自己的 this，它继承定义处外层 this，所以 obj.method() 也不会绑定到 obj。

## 箭头函数在事件处理中的注意事项

**追问**

> 为什么匿名箭头函数不方便移除事件监听？
> 参考答案：`removeEventListener` 需要传入和添加时完全相同的函数引用。每次写 `() => {}` 都会创建新函数，引用不同，无法匹配旧监听器。

**追问参考**

removeEventListener 需要与添加时完全相同的函数引用；每次写 () => {} 都会创建新函数，无法匹配旧监听器。

## 箭头函数没有哪些特性？

**追问**

> 为什么 rest 参数比 `arguments` 更适合现代代码？
> 参考答案：rest 参数是真数组，可以直接使用 `map/reduce/filter`；它还能和命名参数组合，语义比类数组 `arguments` 更清楚。

**追问参考**

rest 参数是真数组，可直接用 map/reduce/filter；它还能与命名参数组合，语义比类数组 arguments 更清晰。

## 箭头函数的基本语法是什么？

**追问**

> 为什么 `const fn = () => ({ id: 1 })` 要给对象加括号？
> 参考答案：箭头后面的 `{}` 默认按函数体解析。加括号后，解析器才会把它当作表达式里的对象字面量。

**追问参考**

箭头后面的 {} 默认按函数体解析；加括号后，解析器才会把它当作表达式里的对象字面量。

## 如何设计可测试的 PRD 创建门禁？

**追问**

> 若主 PRD 创建中，子 PRD 入口如何表现？

**追问参考**

子 PRD 入口在创建中禁用并给出原因；用状态机映射 allow/disabled/reason，服务端复核权限。

## 如何避免回调地狱（callback hell）？

**追问**

> 1. `.then` 链里为什么必须 return？
> 2. async/await 如何处理并行请求？
> 3. `Promise.all` 和 `Promise.allSettled` 有什么区别？
> 4. 如何把 Node 风格回调包装成 Promise？
> 5. async/await 是否完全替代回调？

**追问参考**

.then 必须 return 才可链式；async/await 用 Promise.all 并行；all 快速失败，allSettled 收集结果；Node 回调用 promisify；async/await 仍需回调场景（事件、流）。

## 解释闭包可能导致的内存泄漏问题

**追问**

> 1. 为什么匿名事件监听函数难以清理？
> 2. `WeakMap` 为什么能降低某些缓存泄漏风险？
> 3. React/Vue 组件卸载时哪些闭包需要清理？
> 4. 如何用 Chrome DevTools 定位闭包持有的大对象？
> 5. Promise 回调引用组件状态会不会造成泄漏？

**追问参考**

匿名监听难移除；WeakMap 不阻止回收；组件卸载要清监听、定时器与请求；DevTools 用 heap snapshot 查闭包引用；Promise 回调持有状态需取消。

## 闭包的实际应用场景有哪些？

**追问**

> 1. 闭包为什么可能导致内存泄漏？
> 2. 循环中 `var` 和 `let` 对闭包有什么影响？
> 3. 防抖和节流分别用闭包保存什么？
> 4. 闭包和 class 私有字段如何取舍？
> 	1. 在现代前端开发中，绝大多数面向对象的场景下，优先选择“类私有字段”。而闭包更适合纯函数式编程、模块级作用域封装和高阶函数。
> 5. React Hooks 中闭包为什么会产生 stale closure？

**追问参考**

闭包导致泄漏是持有大对象；var 共享、let 独立；防抖节流保存 timer 与上次时间；闭包与 class 私有按场景选择；React stale closure 用 ref 或正确依赖修复。

## 什么是闭包？请举一个简单的例子

**追问**

> 1. 闭包和作用域链是什么关系？
> 2. 如何解释 `for` 循环中 `var` 和 `let` 捕获变量的差异？
> 3. 防抖、节流为什么通常会用到闭包？
> 4. React Hook 中 stale closure 是什么，如何避免？

**追问参考**

闭包是函数加词法环境；作用域链提供查找；var/let 捕获差异；防抖节流保存状态；stale closure 用 ref 或正确依赖。

# 数组、字符串与正则

## React/Vue 列表为什么不能用数组下标作为稳定 key？

**追问**

> 服务端临时 ID 与提交后正式 ID 切换时如何避免组件重建？

**追问参考**

下标在插入或删除时会错位，导致状态错乱；用稳定 id；临时 id 切换时保留 key 映射或复用组件状态。

## UTF-8 和 JSON 跨 chunk 如何增量解析

**追问**

> 恶意超长无换行输入如何防内存攻击？

**追问参考**

按字节缓冲并增量解码 UTF-8，JSON 用流式 parser；限制单行与总长度，超限断开防内存攻击。

## 如何交换两个变量的值（使用解构）？

**追问**

> 1. 解构交换的右侧临时数组会被 V8 优化掉吗？在什么条件下？
> 2. XOR 交换为什么不能用于同一引用？请举例说明。
> 3. 解构赋值的求值顺序是怎样的？如果右侧元素有副作用呢？
> 4. TypeScript 中解构交换需要注意什么类型约束？
> 5. `[a, b] = [b, a]` 能交换对象引用吗？交换后两个变量指向的对象会怎样？

**追问参考**

解构交换用临时数组，V8 可优化；XOR 交换同一引用会归零；求值顺序从左到右，右侧副作用按序执行；TS 需类型兼容；对象引用交换只交换引用。

## 如何在模板字符串中执行函数？

**追问**

> 1. 标签模板字符串（tagged template）里的函数调用和 `${}` 插值有什么关系？
> 2. `${}` 中的表达式求值顺序是从左到右吗？多个 `${}` 之间有依赖时表现如何？
> 3. 模板字符串的性能和字符串拼接（`+`）相比有差异吗？
> 4. 如何在模板字符串中安全地插入 HTML（防 XSS）？
> 5. React JSX 的 `{}` 和模板字符串的 `${}` 在表达式限制上有什么异同？

**追问参考**

标签模板把 strings 与插值分开；${} 从左到右求值；性能与 + 接近；插入 HTML 要转义；JSX 的 {} 是表达式，不是字符串插值。

## 字符串解构赋值的用法

**追问**

> 1. 为什么字符串可以用数组解构语法？背后的迭代协议是什么？
> 2. `[...str]` 和 `Array.from(str)` 有什么区别？
> 3. 如何正确按 grapheme cluster 拆分字符串？
> 4. 对象解构 `const { length } = str` 能拿到什么？和数组解构有什么关系？
> 5. 自定义对象如何实现 `Symbol.iterator` 以支持解构？

**追问参考**

字符串可迭代，解构按码点；[...str] 与 Array.from 类似；grapheme 用 Intl.Segmenter；{length} 取长度；自定义对象实现 Symbol.iterator 即可解构。

## 如何实现一个简单的模板字符串处理函数？

**追问**

> 1. 如何让正则替换方案支持管道过滤器（如 `${name | uppercase}`）？
> 2. `new Function` 和 `eval` 的区别是什么？哪个更安全？
> 3. 标签模板函数的 `strings.raw` 属性有什么用途？
> 4. 如何实现模板的预编译（compile 一次，render 多次）以提升性能？
> 5. Vue / React 的模板编译和这里的模板字符串处理有什么本质区别？

**追问参考**

正则替换加过滤器需解析表达式；new Function 动态编译，eval 作用域更危险；strings.raw 取原始转义；预编译缓存 AST 或函数；Vue/React 编译到渲染函数，本质不同。

## 对象解构赋值如何设置默认值？

**追问**

> 1. 解构默认值和 `??`（空值合并）在处理 `null` 时有什么区别？
> 2. 嵌套解构超过几层时应该考虑重构？有什么替代方案？
> 3. TypeScript 中解构默认值和类型注解如何配合？
> 4. 解构默认值中的计算表达式会被提前求值还是惰性求值？
> 5. `{ a = 1 } = { a: undefined }` 和 `{ a = 1 } = {}` 的结果一样吗？为什么？

**追问参考**

默认值只在 undefined 时生效，null 不触发；嵌套过深应重构；TS 用类型注解加默认值；默认表达式惰性求值；{a:undefined} 与 {} 都会触发默认值。

## 数组解构赋值的常见用法

**追问**

> 1. 数组解构和对象解构在匹配机制上有什么本质区别？
> 2. 为什么 `[a = 1] = [null]` 中默认值不生效？
> 3. 解构赋值的右侧除了数组还能是什么？背后依赖哪个协议？
> 4. 在函数参数中使用数组解构时，如何同时设置整个参数的默认值？
> 5. `[...rest, last] = arr` 为什么是语法错误？有没有替代写法？

**追问参考**

数组按迭代器位置，对象按键名；null 不触发默认值；右侧可为任意可迭代；参数解构可给整个参数默认值；rest 必须在最后。

## 什么是标签模板字符串？

**追问**

> 1. `String.raw` 的实现原理是什么？如何自己写一个？
> 2. styled-components 的 `css` 和 `styled.div` 标签函数内部是怎么解析 CSS 的？
> 3. 标签模板字符串能否返回非字符串类型？有哪些实际库这样做？
> 4. 如果标签函数是 async 函数，返回的是什么？
> 5. `strings.raw` 在什么场景下和 `strings` 的值不同？

**追问参考**

String.raw 返回原始字符串；styled-components 解析 CSS 片段；标签函数可返回任意类型；async 标签返回 Promise；raw 保留反斜杠。

## 为什么标题事件总线可能死循环？

**追问**

> 怎样证明循环已消失？

**追问参考**

监听里再次触发同一事件会递归；用去重或防重入标记；用测试断言事件次数与调用栈。

## 模板字符串与字符串拼接的性能比较

**追问**

> 1. V8 的 TurboFan 如何优化连续字符串 `+` 操作？
> 2. 为什么循环中 `+=` 大量字符串比 `push` + `join` 慢？底层内存分配有什么区别？
> 3. Tagged template literals 的性能开销来自哪里？
> 4. `String.prototype.concat()` 和 `+` 操作符有性能差异吗？
> 5. 在 SSR 场景下生成大量 HTML 字符串，应该用什么拼接策略？

**追问参考**

TurboFan 会优化连续 +；循环 += 反复分配，push+join 更稳；标签模板有解析开销；concat 与 + 接近；SSR 用数组 join。

## 模板字符串支持多行吗？

**追问**

> 1. 模板字符串中的换行在 Windows（`\r\n`）和 Unix（`\n`）环境下有区别吗？
> 2. 标签模板函数（tagged template）如何拿到原始的多行字符串片段？
> 3. `String.raw` 对换行符有什么特殊处理？
> 4. 如何实现一个 `dedent` 函数来自动去除公共缩进？
> 5. 模板字符串和普通字符串在性能上有可测量的差异吗？

**追问参考**

模板字符串保留换行，Windows 与 Unix 源文件换行不同；标签函数拿 raw 片段；String.raw 不处理换行；dedent 去公共缩进；性能差异可忽略。

## 什么是模板字符串？如何使用？

**追问**

> 1. 标签模板（tagged template）的参数分别是什么？如何用它实现 SQL 防注入？
> 2. 模板字符串内的换行和缩进如何影响最终输出？有哪些去缩进方案？
> 3. `String.raw` 标签的作用是什么？什么场景下使用？
> 4. 模板字符串和 `+` 拼接在现代引擎中的性能差异有多大？
> 5. 在 React JSX 中，模板字符串和 JSX 表达式的使用边界是什么？

**追问参考**

标签参数是 strings 与插值；SQL 防注入用参数化而非拼接；换行缩进影响输出，用 dedent；String.raw 保留转义；现代引擎性能接近；JSX 用表达式。

## 如何约束必须提及伙伴的输入？

**追问**

> 如何兼容纯文本降级？

**追问参考**

解析 @mention 并校验伙伴 id；纯文本降级为 @name 文本并保留可读性。

## 如何解构嵌套对象？

**追问**

> 1. `const { a: { b } } = obj` 之后能访问 `a` 吗？为什么？
> 2. 嵌套解构中 `= {}` 和 `= { key: default }` 分别防御什么场景？
> 3. 如果中间层是 `null` 而不是 `undefined`，解构会怎样？如何防御？
> 4. 函数参数 `function f({ a: { b } = {} } = {})` 中两个 `= {}` 分别防御什么？
> 5. 嵌套解构和可选链 `?.` 在什么场景下各有优势？

**追问参考**

解构不保留父变量 a；= {} 防御 undefined，= {key:default} 防御缺键；null 会抛错，用 ?. 或默认值；参数两个 = {} 分别防御整个参数与内层；?. 适合可选读取。

## 解构赋值在React props中的应用

**追问**

> 1. React 19 移除 `defaultProps` 后，函数组件的默认值应该怎么写？
> 2. `...rest` 透传到 DOM 元素时，如何过滤掉自定义属性避免 React warning？
> 3. TypeScript 中如何给解构的 props 标注类型？`React.FC<Props>` 和参数标注有什么区别？
> 4. 嵌套解构超过几层时应该放弃，改用什么写法？
> 5. 为什么 `{ value: v = 0 }` 中 `value` 不是变量名而 `v` 才是？

**追问参考**

React 19 用参数默认值；...rest 过滤自定义属性；TS 用 Props 类型标注；嵌套过深改传扁平 props；{value:v=0} 中 v 是变量。

## 解构赋值在函数参数中的应用

**追问**

> 1. 解构参数的默认值表达式何时求值？每次调用都会重新求值吗？
> 2. `function f({ a } = {})` 和 `function f({ a = 1 })` 在不传参时行为有什么区别？
> 3. TypeScript 中解构参数如何标注类型？和 JavaScript 的默认值写法如何配合？
> 4. 解构参数对函数的 `length` 属性有什么影响？
> 5. 在 Vue 3 的 `defineProps` 解构中为什么需要特殊处理响应性？

**追问参考**

默认表达式每次调用求值；{a}={} 防御不传参，{a=1} 防御缺键；TS 标注参数类型；解构参数使 length 为 1 或 0；Vue defineProps 解构需 toRefs 保持响应。

## 如何解构赋值并重命名变量？

**追问**

> 1. 解构重命名和 TypeScript 类型注解 `{ a: Type }` 在语法上如何区分？
> 2. 在函数参数中同时使用解构重命名和默认参数时，求值顺序是什么？
> 3. 嵌套解构重命名中，如果中间层是 `null` 或 `undefined` 会怎样？
> 4. `import { foo as bar }` 和解构重命名 `{ foo: bar }` 在语义上有什么异同？
> 5. 解构重命名在 `for...of` 循环中如何使用？

**追问参考**

解构重命名用 {a: b}，TS 类型注解在冒号后；参数中默认值在重命名后；嵌套 null 会抛错；import as 与解构重命名语义类似但绑定不同；for...of 可直接解构。

## 解构赋值的剩余模式（rest pattern）

**追问**

> 1. 对象 rest 和 `Object.assign({}, obj)` 在拷贝范围上有什么区别？
> 2. rest pattern 在 TypeScript 中如何标注类型？（`Omit<T, K>` 的关系）
> 3. 为什么规范要求 rest 必须在最后位置？如果允许在中间会有什么问题？
> 4. 嵌套解构中多层 rest 的性能开销是否值得关注？
> 5. 对象 rest 和 `structuredClone` 在深拷贝场景下如何选择？

**追问参考**

对象 rest 复制自有可枚举属性，assign 触发 setter；TS 用 Omit；rest 必须最后；多层 rest 有浅拷贝开销；深拷贝用 structuredClone。

## 什么是解构赋值？基本语法是什么？

**追问**

> 1. 解构赋值的默认值可以是表达式吗？什么时候求值？
> 2. 对象解构在 `for...of` 循环中如何使用？
> 3. 解构赋值和 `Object.assign` 有什么区别？
> 4. TypeScript 中解构赋值如何标注类型？
> 5. 解构赋值在性能上和逐个属性访问有差异吗？

**追问参考**

默认值可为表达式，惰性求值；for...of 可解构；与 assign 区别在原型和 setter；TS 标注类型；性能与逐个访问接近。

# 事件循环与异步

## JavaScript的事件循环机制是什么？

**追问**

> 1. 为什么 Promise 回调通常比 `setTimeout(..., 0)` 先执行？
> 2. `requestAnimationFrame` 和微任务、宏任务的关系是什么？
> 3. Vue 的 `nextTick` 为什么能等到 DOM 更新后再执行回调？
> 4. 长任务如何影响页面交互和渲染？

**追问参考**

微任务先于宏任务；rAF 在渲染前；Vue 的 nextTick 在 DOM 更新后；长任务阻塞输入与渲染。

## Promise有哪几种状态？

**追问**

> 1. `resolve(Promise.reject(err))` 后外层 Promise 是什么状态？
> 2. 为什么 `then` 回调总是异步执行？
> 3. `finally` 返回 Promise 时会如何影响后续链？

**追问参考**

resolve(Promise.reject) 使外层 rejected；then 回调总是异步；finally 返回 Promise 会等待，并保留原值或错误。

## Promise的链式调用如何工作？

**追问**

> 1. `then` 里返回一个 rejected Promise，下一步会发生什么？
> 2. `catch` 后面继续 `then` 为什么还能执行？
> 3. `finally` 如何影响 Promise 链的值和错误？

**追问参考**

then 返回 rejected 会跳过后续 then 到 catch；catch 后 then 可恢复；finally 不改变值或错误，除非抛错。

## 什么是Promise？它解决了什么问题？

**追问**

> 1. Promise 的执行器和 `then` 回调分别什么时候执行？
> 2. Promise 为什么能解决回调地狱，但不能完全解决异步复杂度？
> 3. 如何用 `AbortController` 取消基于 fetch 的异步请求？

**追问参考**

执行器同步执行，then 回调异步（微任务）；Promise 统一错误与链式，但并发、取消、重试仍需额外设计；fetch 取消用 AbortController 并把 signal 传到整条请求链。

## queueMicrotask 、 Promise.then 、 setTimeout 如何选？

**追问**

> 为什么 `requestAnimationFrame` 更适合绘制前视觉读写？

**追问参考**

queueMicrotask 与 then 都在当前宏任务末尾执行，前者没有 Promise 开销；setTimeout 进入下一宏任务；rAF 在渲染前，适合视觉读写。

## async/await的基本用法

**追问**

> 1. `await 1` 会发生什么？
> 2. 为什么 `async` 函数里的异常会变成 rejected Promise？
> 3. 如何在 async/await 中实现请求并行和错误兜底？

**追问参考**

await 1 仍会异步恢复（微任务）；async 函数抛错会自动变成 rejected Promise；并行用 Promise.all，错误用 try/catch 或 allSettled 兜底。

## fake timers 为什么仍会留下异步竞态

**追问**

> Vitest 中 `queueMicrotask` 默认是否被 fake？

**追问参考**

fake timers 通常不接管微任务；Vitest 默认不 fake queueMicrotask，需要显式 flush 微任务或改用真实等待。

## 事件循环、微任务与浏览器渲染时机

**追问**

> 如何让一段重计算既保持响应性又不产生大量定时器？

**追问参考**

用分片或时间切片（requestIdleCallback、scheduler）把重计算拆开，必要时放 Worker；不要用大量 setTimeout 制造假并行。

## 宏任务和微任务的区别

**追问**

> 1. 为什么微任务过多会导致页面无法及时渲染？
> 2. `queueMicrotask` 和 `Promise.resolve().then` 有什么区别？
> 3. `setTimeout(fn, 0)` 为什么不是精确 0ms？
> 4. 框架为什么常用微任务批量刷新状态？

**追问参考**

微任务在宏任务末尾清空，过多会阻塞渲染；queueMicrotask 与 then 都是微任务，前者更轻；setTimeout 0 受最小延迟与调度影响；框架用微任务批量刷新状态。

## 怎样延迟隐藏推荐 badge？

**追问**

> 无痕模式怎么办？

**追问参考**

用定时器加 Page Visibility 延迟显示，页面隐藏时取消；无痕模式下存储不可用，降级为内存标记。

## 异步 payload/current user 应何时读取？

**追问**

> 执行中用户切换怎么办？ 来源：curated+local/primary

**追问参考**

读取时快照 user id，响应回来与当前 user 比对；切换用户时取消旧请求或直接丢弃结果。

## 异步完成计数为什么要用函数式 updater

**追问**

> 请求重复回调怎样保证只结算一次？

**追问参考**

用函数式 updater 避免闭包旧值；请求带唯一 id，结算前检查是否已处理，保证只结算一次。

## 异步构建 payload 如何避免 selection 竞态

**追问**

> 重复点击、切页和请求取消如何处理？

**追问参考**

记录请求代次与 selection，响应后校验仍是最新；重复点击禁用按钮并取消旧请求。

## 异步选项加载要处理哪些状态？

**追问**

> 如何区分无数据与无权限？ 来源：curated+local/primary

**追问参考**

状态区分 loading、empty、error、forbidden；无权限与无数据用不同文案和操作，避免把 403 显示成空列表。

# Promise 与并发控制

## AbortController 能否撤销服务端写操作？

**追问**

> 如何设计“结果未知”状态？

**追问参考**

abort 只通知客户端停止等待，不能回滚服务端已执行的写；写操作要幂等键与结果查询，前端保留 unknown 状态。

## Promise.all 失败后其他请求发生什么？

**追问**

> 聚合接口怎样区分可降级依赖和必须失败？

**追问参考**

all 快速失败，其他请求仍在进行；可降级依赖用 allSettled 或单独 catch，只有必须一起成功时才用 all。

## await 已完成的 Promise 时为何仍会让出当前栈？

**追问**

> 如何用它解释 React handler 中 state 快照？

**追问参考**

await 总是让出当前栈，恢复在微任务；这解释了 React handler 中 state 快照仍是旧值。

## blur 与 Enter 同时触发时如何防重复提交？

**追问**

> Escape 应如何恢复？

**追问参考**

blur 与 Enter 共享同一提交入口并加提交锁或幂等键；Escape 恢复原值并取消编辑。

## 切任务时为什么可能保留 SSE？

**追问**

> 如何决定 LRU 淘汰？

**追问参考**

按任务或会话区分连接，切换时取消旧订阅；LRU 按最近访问与资源成本淘汰，保留活跃会话。

## 判别联合（discriminated union）怎样让 UI 状态穷尽且可演进？

**追问**

> 如何表示“显示旧数据但正在刷新”？——单列 `refreshing` 状态，或 `success` 携带 freshness/refreshing，不能复用错误语义。

**追问参考**

用 status 判别联合穷尽 UI；刷新态单独用 refreshing 或 success.freshness，不能复用错误语义。

## 响应式请求如何用 AbortController 消除旧结果竞态

**追问**

> 如何组合用户取消、超时和组件卸载三个 signal？

**追问参考**

用 AbortSignal.any 组合用户取消、超时、卸载；超时用 AbortSignal.timeout；卸载时 abort。

## 如何设计搜索联想的状态、错误与可观测性？

**追问**

> 离线/缓存命中如何表达可信度而非“最新”？

**追问参考**

状态含 idle、loading、success、empty、error；离线或缓存命中标注 lastSyncAt 与来源，不伪装最新。

# 集合与迭代器

## Map和Object的区别是什么？

**追问**

> 1. 什么时候用 Map 代替 Object？
> 2. `Object.create(null)` 和 Map 有什么区别？
> 3. WeakMap 与 Map 有什么区别？

**追问参考**

Map 键可为任意类型、保持插入顺序、size 方便；Object 适合字符串键与 JSON；Object.create(null) 无原型但仍是对象；WeakMap 弱引用且不可枚举。

## Map的键可以是什么类型？

**追问**

> 1. Proxy 的 `receiver` 参数是什么，什么时候需要用？
> 2. Proxy 和 `Reflect` 有什么关系？
> 3. 如何用 Proxy 实现一个只读对象？

**追问参考**

Map 键可为对象、函数、NaN；Proxy 的 receiver 用于继承场景下的 this；Reflect 提供默认行为；只读对象拦截 set/delete 并返回 false 或抛错。

## Mutation 以后何时用乐观更新、 setQueryData ，何时 targeted invalidation？

**追问**

> 删除当前详情页资源时，如何避免重渲染又发起 404？

**追问参考**

低冲突用乐观更新加回滚；确定影响范围用 setQueryData；跨多个查询用 targeted invalidate；删除详情页先导航再失效，避免 404 重渲染。

## Set数据结构的特点和基本用法

**追问**

> 1. Set 内部是用什么数据结构实现的？
> 2. 如何实现两个 Set 的并集/交集/差集？
> 3. WeakSet 和 Set 有什么区别？

**追问参考**

Set 基于哈希表，平均 O(1)；并集、交集、差集用遍历构造新 Set；WeakSet 弱引用且不可枚举。

## WeakSet和WeakMap的特点和用途

**追问**

> 1. WeakMap 为什么没有 `size`？
> 2. WeakRef 和 WeakMap 的关系是什么？

**追问参考**

弱引用不阻止回收，所以 WeakMap 没有 size、不可遍历；WeakRef 提供可回收引用，需配合 FinalizationRegistry 做清理。

## Object 、 Map 、 Set 怎样按语义选择？

**追问**

> 为什么权限表的运行时索引可用 `Map`，接口响应却仍输出对象数组？

**追问参考**

需要任意键、频繁增删、有序用 Map；去重和集合运算用 Set；接口输出用对象数组便于序列化；运行时索引用 Map。

## 什么情况下使用WeakMap比Map更合适？

**追问**

> 1. WeakMap 在 Vue 3 响应式系统中怎么用的？
> 2. WeakRef 和 WeakMap 的关系？

**追问参考**

键对象的生命周期由外部决定、需要附属数据时用 WeakMap；Vue 3 用 WeakMap 缓存响应式代理；WeakRef 是单值弱引用。

## 如何使用Set进行数组去重？

**追问**

> 1. 如何实现深嵌套对象的去重？
> 2. Set 去重的时间复杂度是多少？
> 3. 除了 Set，还有哪些方式可以做数组去重？

**追问参考**

Set 去重 O(n)，按 SameValueZero 判等；深嵌套对象要先规范成稳定键或序列化；其他方式有 Map 标记、filter+indexOf（O(n²)）。

## 如何使用生成器实现无限序列？

**追问**

> 1. 如何实现惰性 `map/filter/reduce` 作用于无限序列？
> 2. 无限序列能实现 `zip` 操作吗？

**追问参考**

用 while(true) 配合 yield 产生无限序列；惰性 map/filter 用生成器组合；zip 用两个迭代器同步 next。

## 如何将Map转换为数组？

**追问**

> 1. Vue 3 的 `reactive` 如何用 Proxy 实现深度响应式？
> 2. 如何用 Proxy 实现一个负索引数组？
> 3. Proxy 能拦截函数的 `call/apply/bind` 吗？`apply` trap 能否处理所有情况？

**追问参考**

Array.from(map) 或 [...map.entries()] 转数组；Vue 3 用 Proxy 深层拦截 get/set；负索引在 get/set 中换算；函数调用用 apply trap，但 bound 函数等边界要单独处理。

## 生成器函数的语法和特点

**追问**

> 1. Generator 和 async/await 的关系？
> 2. `next()` 传参时第一个 yield 如何接收？

**追问参考**

function* 加 yield 定义生成器；生成器是迭代器工厂；async/await 可视为生成器加 Promise 的语法糖；next(v) 的值传给上一个 yield。

## 生成器的实际应用场景有哪些？

**追问**

> 1. co 库是如何自动执行 Generator 的？
> 2. Generator 和 async/await 在错误处理上有什么区别？

**追问参考**

生成器适合惰性序列、状态机与异步流程（co）；co 自动 next 并用 Promise.resolve 包裹；错误用 try/catch 或 generator.throw。

## 什么是迭代器？如何自定义迭代器？

**追问**

> 1. 迭代器和生成器有什么关系？
> 2. 为什么普通对象不默认可迭代？
> 3. 如何让普通对象支持 `for...of`？

**追问参考**

实现 next() 返回 {value,done} 与 [Symbol.iterator]；生成器是快捷方式；普通对象默认不可迭代；加上 Symbol.iterator 就能 for...of。

## 如何遍历Set和Map？

**追问**

> 1. WeakMap 在 Vue 3 的 reactivity 系统中扮演什么角色？
> 2. 除了 WeakMap，还有哪些方案可以防止 DOM 节点的内存泄漏？
> 3. `FinalizationRegistry` 和 WeakMap 有什么区别？

**追问参考**

Set/Map 用 for...of、forEach、entries/keys/values 遍历；Vue 3 用 WeakMap 做依赖收集与代理缓存；DOM 泄漏还可用事件委托、销毁时置空；FinalizationRegistry 用于清理回调。

# 模块化

## Tree-shaking的原理是什么？

**追问**

> 1. 为什么 ESM 比 CommonJS 更适合 tree-shaking？
> 2. `sideEffects: false` 写错会造成什么问题？
> 3. Tree-shaking 和 code splitting 有什么区别？
> 4. 为什么默认导出一个工具对象会影响 tree-shaking？
> 5. 如何验证某个依赖是否被成功 tree-shaking？

**追问参考**

tree-shaking 基于 ESM 静态分析与副作用标记；ESM 可静态分析，CJS 困难；sideEffects 写错会误删代码；它与 code splitting 不同；默认导出大对象难以摇掉；用 bundle 分析验证。

## 动态import()的用法和应用场景

**追问**

> 1. 动态 `import()` 和静态 `import` 在执行时机上有什么区别？
> 2. 为什么动态路径会影响构建工具的 tree-shaking 和 chunk 拆分？
> 3. Vue Router 或 React Router 的路由懒加载如何处理加载失败？
> 4. 什么情况下不应该做组件懒加载？
> 5. chunk load error 通常由哪些部署或缓存问题引起？

**追问参考**

动态 import 运行时加载并返回 Promise；动态路径影响静态分析与 chunk 拆分；路由懒加载要处理加载失败重试；首屏关键路径不宜懒加载；chunk load error 多由部署与缓存不一致引起。

## 模块的循环依赖问题如何解决？

**追问**

> 1. ESM 循环依赖为什么可能触发 TDZ？
> 2. CommonJS 循环依赖为什么会拿到不完整的 `exports`？
> 3. 如何用依赖图定位间接循环依赖？
> 4. `import type` 能解决什么类型的循环依赖？
> 5. 为什么 `export default new XxxService()` 在大型项目里容易出问题？

**追问参考**

ESM 用 live binding，循环时可能触发 TDZ；CJS 循环会拿到未完成的 exports；用依赖图或工具定位间接循环；import type 只保留类型、不产生运行时依赖；默认导出实例容易在初始化阶段被提前引用。

# 内存与性能

## 大树统计何时放 Worker，消息所有权如何设计

**追问**

> 如何测出“主线程算”与“clone+worker+message”交叉点？

**追问参考**

用基准测试比较主线程计算与 clone+worker+message 的总耗时，考虑数据大小与调用频率；超过帧预算且可并行时再用 Worker。
