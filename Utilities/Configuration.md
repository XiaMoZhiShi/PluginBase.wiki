# 配置相关

## 配置管理器
[配置管理器](https://github.com/XiaMoZhiShi/PluginBase/blob/master/src/main/java/xiamomc/pluginbase/Configuration/PluginConfigManager.java)是介于插件和底层配置(FileConfiguration)之间的一套系统，旨在简化配置相关的功能实现。

### 获取节点的值
你可以根据需求使用下面这些方法来获取和某个配置节点对应的值或Bindable：

```Java
PluginConfigManager configManager;
ConfigNode targetNode = ConfigNode.create().append("test");

private void getValues()
{
    //第一个参数为要返回的类型，第二个为要获取的配置节点
    //如果没找到则会返回null
    RandomClass1 value1 = configManager.get(RandomClass1.class, targetNode);

    //Bindable则会在未找到时返回值为null的Bindable
    Bindable<RandomClass1> bindableValue1 = configManager.getBindable(RandomClass1.class, targetNode);
}

private void getWithDefaultValue()
{
    //尝试获取目标节点的值，如果没找到则返回指定的默认值（即第三个参数）
    RandomClass2 value2 = configManager.getOrDefault(RandomClass2.class, targetNode, RandomClass2.getDefaultValue());

    //同样适用于Bindable
    Bindable<RandomClass2> bindableValue2 =  configManager.getBindable(RandomClass2.class, targetNode, RandomClass2.getDefaultValue());
}
```

通过配置获取的Bindable将会自动跟随配置更新其现有的值，并在设置新值时同步到配置中。

### 设置节点的值
你可以通过以下方法为某个配置节点设置新值：
```Java
PluginConfigManager configManager;
ConfigNode targetNode = ConfigNode.create().append("foo");

private void setValue()
{
    RandomClass3 class3NewVal = ...;

    //通过set()直接设定新值
    configManager.set(RandomClass3.class, class3NewVal);

    //通过Bindable设定新值
    var bindable = configManager.getBindable(RandomClass3.class, targetNode);
    bindable.set(class3NewVal);
}
```