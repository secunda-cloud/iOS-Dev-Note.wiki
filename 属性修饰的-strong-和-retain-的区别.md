没有区别。两者是等价的。

由于 OC 经历过 非 ARC 时代到 ARC 的过渡，非 ARC 时代用的修饰词是 retain，而 retain 和 release 是成一对的。

到了 ARC 时代已经不需要手工执行 release 了，所以用 retain 这个词稍显不妥，所以改为了 strong 。而事实上写 retain 效果也是一样的。
