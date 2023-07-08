> 此页面所有内容不再展示示例Java代码 如果有使用Java的需求 请自行翻译.

## 1. 实现 ICommand 接口.
  
 > 通过
[ICommand](https://github.com/CatMoe/MoeFilter/blob/main/src/main/java/catmoe/fallencrystal/moefilter/api/command/ICommand.kt)
接口. 您可以快速在MoeFilter上轻松创建一个子命令.

在您的项目中新建一个项目

```
class TestCommand : ICommand
```

然后根据您的编辑器提示 实现所有的成员方法.

```
package catmoe.anonymous.test

import catmoe.fallencrystal.moefilter.api.command.ICommand
import net.md_5.bungee.api.CommandSender

class TestCommand : ICommand {
    override fun execute(sender: CommandSender, args: Array<out String>?) { TODO() }
    override fun tabComplete(): MutableMap<Int, List<String>> { TODO() }
}
```

 > 在直接复制时您也应该注意包名以及依赖正确填入并导入 不要做傻孩子.

## 2. 逐个填入内容.

此实现需要需要两个超类方法:

  - `execute()` : 执行的内容
  - `tabComplete()` : 返回命令补全 如果您不需要命令补全 您可以直接返回空HashMap`*2`. `Map<Integer, List<String>>`

 > *1.1: 您不能直接返回null. 如果您正在使用Java 请`return new HashMap<>();` 如果是Kotlin 则为`return mutableMapOf()`.  
 > *1.2: 不要返回太大的Map 除非您知道您自己在做什么. 如果您的命令需要包含非常多个特定参数 您应使用别的方法实现.

对于命令的描述 请查看此列表:

  - `@Command("命令")` `可空` - 命令应该叫什么 如果没有此注解 将会将类名自动转换为小写的string并替换掉command `(e.x TestCommand -> /moefilter test)`
  - `@CommandDescription(DescriptionFrom.<?>, "注释")` `不可空` - 命令的注释应该为什么. 如果`DiscriptionFrom`为`STRING`, 则会返回字符串中的内容. 如果为`MESSAGE_PATH` 则会根据字符串中的消息路径获取`messages.conf`中的特定字符串.
  - `@CommandPermission("permission")` `可空` - 执行命令所需的权限. 如果没有此注解 将会使用 `moefilter.$命令名` 作为使用权限.
  - `@CommandUsage(["/moefilter test"])` `不可空` - 命令的用法. 在帮助命令中展示的用法. 如果不想填 可以选择`[]`. 如果想添加多个用法 您可以这么做. `["/moefilter test", "/moefilter test ?", ...]`
  - `@ConsoleCanExecute` `可空` - 拥有此注解的命令类可以由控制台触发`execute()`方法. 如果没有此注解 控制台的命令列表将不返回此命令. 执行也将显示`"此命令只能由在线玩家执行" (可修改)`

逐个填写完了之后 您可以查看第3步了.

这是一个可以直接使用的例子:

```
package catmoe.fallencrystal.test

import catmoe.fallencrystal.moefilter.api.command.ICommand
import catmoe.fallencrystal.moefilter.util.v2.MessageUtil
import net.md_5.bungee.api.CommandSender

@Command("test")
@CommandDescription(DescriptionFrom.STRING, "只是一个测试命令")
@CommandPermission("moefilter.test")
@CommandUsage(["/moefilter test"])
@ConsoleCanExecute
class TestCommand : ICommand {
    override fun command(): String { return "test" }

    override fun allowedConsole(): Boolean { return true }

    override fun description(): String { return "只是一个会发送Test的命令" }

    override fun permission(): String { return "" }

    override fun execute(sender: CommandSender, args: Array<out String>?) {
        MessageUtil.sendMessage(sender, "This is test command!")
    }

    override fun tabComplete(): MutableMap<Int, List<String>> { return mutableMapOf() }
}
```

您也可以像这样省略部分注释:
> 强烈建议查看可空注释会导致什么操作 再针对情况进行省略

```
@CommandDescription(DescriptionFrom.STRING, "只是一个测试命令")
@CommandUsage(["/moefilter test"])
@ConsoleCanExecute
class TestCommand : ICommand {
```

如果您不想控制台执行此命令 则移除`@ConsoleCanExecute`注解即可


## 3. 注册命令

注册命令非常简单. 您只需要调用`CommandManager`的`register(ICommand)`方法.  

TestCommand只是作为举例 您可以根据您的需要填入您的class

> `CommandManager.register(TestCommand())`

如果您重新注册了相同的类 则之后的类不会被注册 直到您将之前注册的命令注销.

如需卸载命令 只需要调用unregister方法即可. `CommandManager.unregister(TestCommand())`