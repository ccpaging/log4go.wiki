## 方便易用的全局函数

大多数时候，只不过是写一个简单的测试程序。例如：

```Go
package main

import (
    "log"
)

func main(){
    log.Fatal("Come with fatal,exit with 1 \n")
}
```

这是Go语言标准log库的用法。

无须用`logger := log.New(...)`来产生一个指针。而且可以在程序的任何地方都能使用这个log。

阅读 log.go 源码：

```Go
...
var std = New(os.Stderr, "", LstdFlags)
...
// Fatal is equivalent to Print() followed by a call to os.Exit(1).
func Fatal(v ...interface{}) {
	std.Output(2, fmt.Sprint(v...))
	os.Exit(1)
}
```

奥妙就在于 log.go 申请了一个全局变量 std，并封装了全局函数 log.Fatal。

## log4go 的全局函数

这是 log4go 的一个简单例子：

```Go
package main

import (
	"time"
	log "github.com/ccpaging/log4go"
	"github.com/ccpaging/log4go/colorlog"  // Note 1
)

func main() {
	log.AddFilter("stdout", log.DEBUG, colorlog.NewColorLogWriter())  // Note 2
	log.Debug("The time is now: %s", time.Now().Format("15:04:05 MST 2006/01/02"))
	log.Info("The time is now: %s", time.Now().Format("15:04:05 MST 2006/01/02"))
	log.Warn("The time is now: %s", time.Now().Format("15:04:05 MST 2006/01/02"))

	time.Sleep(200 * time.Millisecond) // Note 3
}
```

效果如下图：

。。。