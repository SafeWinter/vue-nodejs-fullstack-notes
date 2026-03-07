# L03：Node.js 语法基础

---



利用 `console.time` 计时：

```js
// test.js:
console.time('total time');

console.time('time1');
for(var i =0; i< 10000; i++) {

}
console.timeEnd('time1');

console.time('time2');
for(var i =0; i< 100000; i++) {

}
console.timeEnd('time2');

console.timeEnd('total time');
```

实测结果：

![](../assets/3.1.png)



用 `console.trace()` 输出当前位置的栈信息。与 `console.time()` 类似，可向该函数传入任意字符串作为标记：

```js
console.trace('trace');
```

实测结果：

![](../assets/3.2.png)
