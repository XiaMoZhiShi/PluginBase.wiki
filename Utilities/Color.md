# 颜色工具
[ColorUtils](https://github.com/XiaMoZhiShi/PluginBase/blob/master/src/main/java/xiamomc/pluginbase/Utilities/ColorUtils.java)提供了一些和颜色有关的用法，主要是`ChatColor`和`TextColor`互相转换。

### `fromChatColor(ChatColor color)`
将传入的ChatColor转换为对应的TextColor，为null则代表未找到（[ChatColor不仅提供颜色，还提供样式](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html#MAGIC)，但TextColor只提供颜色）

### `toChatColor(TextColor color)`
将传入的TextColor转换为对应的ChatColor，当传入的TextColor为null时返回null，未找到时会返回默认值(ChatColor.WHITE)

<br>

### `fromString(String colorStr)`
此方法会根据传入的颜色名称返回对应的`TextColor`，为null则代表未找到。

### `fromInt(int color)`
通过传入的颜色获取对应的`TextColor`

### `fromStringAuto(String colorStr)`
尝试通过传入的字符串自动判断使用`fromInt`还是`fromString`获取颜色，为null则代表未找到