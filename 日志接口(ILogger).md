> 为了解决BungeeCord上的日志接口冲突. MoeFilter有一个自己的Filter类.

用法非常简单. 我不会过多介绍什么.

## 实现

下面是一个例子

```
package catmoe.anonymous.test

import catmoe.fallencrystal.moefilter.api.logger.ILogger
import java.util.logging.LogRecord

class LogFilter : ILogger {
    
    override fun isLoggable(record: LogRecord?, isCancelled: Boolean): Boolean { 
        /* 实现你自己的日志过滤器逻辑. 如想取消记录 return false即可 */ 
        return true
    }
}
```

## 注册 & 取消注册

Manager包: catmoe.fallencrystal.moefilter.api.logger.LoggerManager

注册: `LoggerManager.register(LogFilter())`
取消注册: `LoggerManager.unregister(LogFilter())`

## 注意事项:

 - BungeeCord大多数日志记录都是在内部类完成的 `toString()`. 例如玩家连接到服务器 `InitialHandler`, 日志记录器只会显示指定的占位符 在配置文件内的语言没什么两样.
 - MoeFilter打印的日志不会被记录
 - 避免抛出错误或在其实现太过繁琐的逻辑. 如果只是监听日志 建议自己创建一个异步线程调度器完成额外的处理操作.