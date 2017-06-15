scope
- maven dependency 的 scope 可以取 compile(默认值)，取 test 取 provided。

compile 表示在 project 编译，调试测试，运行时，都把这些依赖添加在 classpath 中。
test 表示 dependency 只有在 project 测试时，才会添加到 classpath 中。
provided 表示 dependency 只有在 compile 的时候才会被添加到 classpath 中。

系统本身是有 classpath ， 系统的 classpath 中的依赖，程序在应用的时候都是可以使用的。我举个例子：

spark-core-XXX.jar 经常被写成 provided scope, 这导致你可以使用
