> 此内容已过时 需要更新. 有关方法的变动 您可以查看其它命令作为参考.
> 有关命令注解的变动可以查看提交 [532e9fc](https://github.com/CatMoe/MoeFilter/commit/532e9fc2a464eae6a179355c86b1d0289ed5c99d)``

## 1. 实现 ICommand 接口.
  
 > 通过
[ICommand](https://github.com/CatMoe/MoeFilter/blob/main/src/main/java/catmoe/fallencrystal/moefilter/api/command/ICommand.kt)
接口. 您可以快速在MoeFilter上轻松创建一个子命令.

在您的项目中新建一个项目

```
public class TestCommand implements ICommand {}
```

如果您使用的是Kotlin 则更加简单.

```
class TestCommand : ICommand
```

然后根据您的编辑器提示 实现所有的成员方法.

Java : 

```
package catmoe.anonymous.test;

import catmoe.fallencrystal.moefilter.api.command.ICommand;
import net.md_5.bungee.api.CommandSender;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.util.List;
import java.util.Map;

public class TestCommand implements ICommand {
    @NotNull
    @Override
    public String command() { return "test"; }

    @Override
    public boolean allowedConsole() { return true; }

    @NotNull
    @Override
    public String description() { return "只是一个测试命令"; }

    @NotNull
    @Override
    public String permission() { return "moefilter.test"; }

    @Override
    public void execute(@NotNull CommandSender sender, @Nullable String[] args) {
        // 你的代码
    }

    @NotNull
    @Override
    public Map<Integer, List<String>> tabComplete() {
        return new HashMap<>();
    }
}
```

Kotlin : 

```
package catmoe.anonymous.test

import catmoe.fallencrystal.moefilter.api.command.ICommand
import net.md_5.bungee.api.CommandSender

class TestCommand : ICommand {
    override fun command(): String { TODO() }
    override fun allowedConsole(): Boolean { TODO() }
    override fun description(): String { TODO() }
    override fun permission(): String { TODO() }
    override fun execute(sender: CommandSender, args: Array<out String>?) { TODO() }
    override fun tabComplete(): MutableMap<Int, List<String>> { TODO() }
}
```

 > 对于Java而言 由于Kotlin本身的一些特性 @NotNull注解是有必要的

 > 在直接复制时您也应该注意包名以及依赖正确填入并导入 不要做傻孩子.

## 2. 逐个填入内容.

此实现需要您返回以下值:

  - `command()` : 您的子命令应该叫什么 `/moefilter <?>` `String`
  - `allowedConsole()` : 是否允许控制台执行您的命令 `Boolean`
  - `description()` : 您的命令的描述 在执行例如 `/moefilter help` 时返回的命令描述`*1`. `String`
  - `permission()` : 执行您的命令需要什么权限 如果您想不需要权限即可执行您的命令 请返回`""`. `String`
  - `tabComplete()` : 返回命令补全 如果您不需要命令补全 您可以直接返回空HashMap`*2`. `Map<Integer, List<String>>`

 > *1: 您也可以从别的方法获取到您的命令描述. `TestCommand().description()` 这取决于您有哪些东西会获取到它. 默认情况下 help命令会 ——是的 这是预期行为.

 > *2.1: 您不能直接返回null. 如果您正在使用Java 请`return new HashMap<>();` 如果是Kotlin 则为`return mutableMapOf()`.  
 > *2.2: 不要返回太大的Map 除非您知道您自己在做什么. 如果您的命令需要包含非常多个特定参数 您应使用别的方法实现.


逐个填写完了之后 您可以查看第3步了.

这是一个可以直接使用的例子:

```
package catmoe.fallencrystal.test

import catmoe.fallencrystal.moefilter.api.command.ICommand
import catmoe.fallencrystal.moefilter.util.MessageUtil
import net.md_5.bungee.api.CommandSender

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

## 3. 注册命令

注册命令非常简单. 您只需要调用OCommand的register方法.  

TestCommand只是作为举例 您可以根据您的需要填入您的class

Java : 
`OCommand.INSTANCE.register(new TestCommand());`

Kotlin:
`OCommand.register(TestCommand())`

不过您需要注意的是 如果您已经注册了命令 再次注册就会抛出ConcurrentModificationException.
因此 您可以使用if检查 如果已经注册 则先卸载 再尝试注册.

```
if (OCommand.INSTANCE.isRegistered(new TestCommand())) {
    OCommand.INSTANCE.unregister(new TestCommand());
}
OCommand.INSTANCE.register(new TestCommand());
```

 > 对于Kotlin. 您甚至不需要指定INSTANCE和插入new. `OCommand.register(TestCommand())`

如需卸载命令 只需要调用unregister方法即可. `OCommand.unregister(TestCommand())`

## 附加信息
OCommand也有一些别的用法 例如:

  - `iCommandList()` : 返回已经注册的命令class列表. `List<ICommand>`
  - `commandList()` : 返回已经注册的子命令列表. `List<String>`
  - `getICommand(String)` : 根据命令返回对应的ICommand对象. `Class<ICommand>`