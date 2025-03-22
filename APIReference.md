## API参考

### 1. `GlobalHotKey` 类
#### 函数原型
```csharp
public static class GlobalHotKey
{
    // 唤醒热键系统（必须在主窗口初始化后调用）
    public static void Awake();
    
    // 释放热键资源
    public static void Dispose();
    
    // 注册热键（组件方式）
    public static int Register(IHotKeyComponent component);
    
    // 注册热键（直接参数）
    public static int Register(uint modifiers, uint triggers, params HotKeyEventHandler[] handlers);
    public static int Register(VirtualModifiers modifierKeys, VirtualKeys triggerKeys, params HotKeyEventHandler[] handlers);
    
    // 注销热键
    public static bool Unregister(uint modifiers, uint triggers);
    public static bool Unregister(VirtualModifiers modifierKeys, VirtualKeys triggerKeys);
}
```