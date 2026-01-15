[go back context](../context.md)

module和namespace都是组织代码的机制  

当前官网推荐使用module组织代码

## module

TypeScript与ECMAScript 2015一样，任何包含顶级`import`或者`export`的文件都被当成一个模块。相反地，如果一个文件不带有顶级的`import`或者`export`声明，那么它的内容被视为全局可见的（因此对模块也是可见的）。

(import 和export关键字只能在module或者namespace的顶层使用)

模块是自声明的；两个模块之间的关系是通过在文件级别上使用imports和exports建立的。

只有ECMAScript的export支持default关键字（是语言本身机制）

commonjs的export其实是一个object，require是一个函数（不是语言本身机制）



引用其他module的模块或者导出模块的模块不能再引用namespace

## namespace

通过npx将ts文件编译为js文件时，可以使用***--outFile***参数可以把属于同一个namespace的多个ts源文件编译为一个目标js文件（但是要注意ts文件的依赖顺序），

手动指定

```cmd
npx tsc --outFile target.js src_1.ts src_2.ts src_3.ts
```

在src_3.ts文件加入reference标记可以达到相同效果，编译器会根据源码里的引用标签自动地对输出进行排序

```typescript
/// <reference path="src_1.ts" />
/// <reference path="src_2.ts" />
```

