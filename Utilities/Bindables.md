# Bindables
你可以通过各种Bindable在多个组件之间同步或监测某个值的变化。

## Bindable

### 创建Bindable

你可以通过以下方法创建一个Bindable:

```Java
public class Foo
{
    //创建一个Boolean的Bindable，其初始值为false
    public final Bindable<Boolean> booleanBindable = new Bindable<Boolean>(false);

    public final Bindable<Bar> barBindable;

    private void someRandomMethod()
    {
        //创建一个没有初始值的Bar的Bindable
        barBindable = new Bindable<Bar>();
    }
}
```

### 获取、设置值
`Bindable#get()`可以获取某个Bindable的值，`Bindable#set()`可以获取某个Bindable的值。

如果某个Bindable没有设置初始值或把值设置为了null，则`get()`返回的结果将是null。

### 在多个组件之间同步更改
你可以通过`Bindable#bindTo()`来将某个Bindable和另一个Bindable绑定，绑定后任意一方的值发生变化后另外一方也将收到变更。

暂时不支持解绑操作；将两个类型不兼容的Bindable绑在一起可能在同步更改时发生异常。

***如果你在临时组件中使用`bindTo`或`onValueChanged`，请确保此组件在完成工作后其中的Bindable都能被判定为[弱引用](https://www.baeldung.com/java-weak-reference)，否则此Bindable将一直保持绑定的状态并仍然会触发`onValueChanged`。***

*注：Bindable虽然实现了[IBindable](https://github.com/XiaMoZhiShi/PluginBase/blob/master/src/main/java/xiamomc/pluginbase/Bindables/IBindable.java)，但目前和其他**实现IBindable但未继承Bindable**的类不兼容，尝试绑定时将会抛出IllegalArgumentException。*

### 监测值的变化
你可以通过`Bindable#onValueChanged()`来监测某个值的变化：
```Java
var bindable = new Bindable<Boolean>(false);

var logger = LoggerFactory.getLogger("logger");

//其中的语句将会在此bindable的值改变时被执行
bindable.onValueChanged((o, n) ->
{
    logger.info("NewVal is "+ n + "!");
});

//其中的语句将被立即执行一次，并也会在之后值改变时被执行
bindable.onValueChanged((o, n) ->
{
    logger.info("OldVal: " + o + " :: " + "NewVal: " + n);
}, true);

//测试一下
bindable.set(true);
```

## BindableList
和`List`一样创建并使用就好。~~（应该不会出什么意外）~~

### 在多个组件之间同步更改
请参考[在Bindable中同步更改的方法](#在多个组件之间同步更改)

*注：BindableList实现的是[IBindableList](https://github.com/XiaMoZhiShi/PluginBase/blob/master/src/main/java/xiamomc/pluginbase/Bindables/IBindableList.java)，和Bindable、IBindable不兼容。目前也和其他**实现IBindableList但未继承BindableList**的类不兼容。*

### 监测值的变化
你可以通过`BindableList#onListChanged`来监测列表的变化：
```Java
var list = new BindableList<RandomClass>();

var logger = LoggerFactory.getLogger("logger");

//其中的语句将会在此列表进行添加、删除操作时被执行
list.onListChanged((list, reason) ->
{
    logger.info(list + " changed for " + reason);
});

//其中的语句会被立即执行一次，list为当前列表的所有元素，触发理由为ADD，之后的调用将正常进行。
list.onListChanged((list, reason) ->
{
    logger.info("detected change for" + reason);
}, true);
```