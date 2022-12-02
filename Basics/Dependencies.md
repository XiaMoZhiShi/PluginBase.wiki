# 依赖管理器

## 获取依赖管理器
在继承了XiaMoJavaPlugin的插件实例中，只需要调用`this.dependencyManager`即可获取依赖管理器的实例。

在其他地方，有两种方法：

### 1. 继承PluginObject

继承了PluginObject的类通过访问`dependencies`字段即可访问依赖管理器。

### 2. 未继承PluginObject

未继承PluginObject的类可以通过一下方法获取依赖管理器：

```Java
public void someRandomMethod()
{
    //...

    var pluginNameSpace = "myAwesomePlugin";
    var morphDepMgr = DependencyManager.getInstance(pluginNameSpace);

    //...
}
```

其中`pluginNameSpace`是你插件在PluginBase中注册的命名空间，即你在`getNameSpace()`中填的内容。

## 向依赖管理器注册/缓存依赖

假设你有一个继承了`Foo`的类叫`Bar`：

```Java
//...

private DependencyManager depMgr;

//...

private void registerDepToManager()
{
    Bar randomValue = new Bar();

    depMgr.cache(randomValue);
    depMgr.cacheAs(Foo.class, randomValue);
}
```

`cache`函数将会把`randomValue`注册为类型是`Bar`的依赖，而`cacheAs`则会因指定了缓存类型而将其注册为`Foo`的依赖。

*同一个对象可以注册为多个类型，但一个类型只能注册一个对象。*

## 通过依赖管理器获取依赖

### 1. 继承PluginObject

请参考[PluginObject#Resolved和Initializer](./PluginObject#resolved和initializer)

### 2. 未继承PluginObject

未继承PluginObject的类可以通过`DependencyManager#get()`方法来获取缓存依赖：

```Java
//...

private DependencyManager depMgr;

//...

//从依赖管理器获取依赖
private void getDepFromManager()
{
    var var1000 = depMgr.get(SomeRandomClass.class);

    //第二个参数(throwOnNotFound)如果为false则在找不到依赖时返回null
    //反之抛出异常
    //不带参数默认值为true
    var var1001 = depMgr.get(SomeRandomClass2.class, false);
}
```

第一个参数为要获取的类型。<br>
第二个参数(throwOnNotFound)如果为false则会在找不到依赖时返回null，反之抛出异常，不带参数默认为true。