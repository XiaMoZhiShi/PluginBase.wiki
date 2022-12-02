# PluginObject

PluginObject是一个抽象类，其中包含一些方便开发的函数、工具。

## `Resolved`和`Initializer`

带有`Resolved`注解的字段会根据传递的参数自动赋值。

带有`Initializer`注解的方法会在组件被创建的下一个游戏刻自动根据参数获取依赖并执行。

```Java
//这个字段会在组件被创建的下一个游戏刻自动赋值
@Resolved
private SomeRandomClass1 randomName1;

//这个字段会在组件被创建时立即自动赋值
@Resolved(shouldSolveImmediately = true)
private SomeRandomClass2 randomName2;

//非必须依赖，可以是null
@Nullable
@Resolved(allowNull = true)
private SomeRandomClass3 randomName3;

@Initializer
private void load(SomeRandomClass1 class1)
{
    //...
}
```

Resolved字段会被先解析，然后再执行Initializer方法。

若不允许null的Resolved字段或Initializer方法中有依赖没有注册，则会抛出`NullDependencyException`。

## 计划任务

计划任务支持以下三种用法：

```Java
private void scheduleTasks()
{
    //最基础的用法，添加的计划任务将在下个游戏刻执行
    this.addSchedule(c -> this.randomMethod1());

    //以游戏刻为单位为此计划任务添加延迟
    //注：延迟小于1的任务都将在被添加下一刻执行
    this.addSchedule(c -> this.randomMethod1(), 3);

    //延迟3刻执行此任务，并标明此计划任务要异步执行
    this.addSchedule(c -> this.randomMethod1(), 3, true);
}
```

即将推出的新版PluginBase将使用`Runnable`作为参数，更新后`c -> this.randomMethod1()`将可以简化为`this::randomMethod1`。

执行带参数的方法只需要将用法中的`c -> `替换为`() -> `。

更新后旧的用法将仍然有效。

默认情况下插件被禁用时将不会执行或添加任何计划任务，正在执行的不受影响。

### 额外用法：创建循环
目前你可以通过一下方式创建一个循环执行的计划任务，此循环会在插件禁用后自动停止：
```Java
public MyAwesomeClass1()
{
    this.addSchedule(c -> update());
}

private void update()
{
    this.addSchedule(c -> update());

    //...
}
```