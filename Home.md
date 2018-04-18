项目中遇到的问题以及摘抄的笔记
---
* 2017-12-28 遇到第一个难度，jsonp跨域函数的封装以及es6的使用，比如 Promise()，还有启用ESLint代码风格检查工具后，以前一些不标准的的写法就会报错，例如多分好，少空格，还有得知了js的JavaScript encodeURIComponent() 函数 把字符串作为 URI 组件进行编码。URI和URL的区别 
 
>洗牌函数__
把数组打乱 
``function getRAndomint(max, min) {
  return Math.floor(Math.random() * (max - min + 1) +min) //Math.floor向下取整
}
export function shuffle(arr) {
  for (let i = 0; i < arr.length; i++) {
    let j = getRandomInt(i, 0)
    let t = arr[i]
    arr[i] = arr[j]
    arr[j] = t
  }
  return arr
}``