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

#### 代码示例
```csharp
// 注册 Alt+Shift+T 全局热键
GlobalHotKey.Register(
    VirtualModifiers.Alt | VirtualModifiers.Shift,
    VirtualKeys.T,
    (sender, e) => MessageBox.Show("Alt+Shift+T pressed!")
);

// 唤醒热键系统（通常在Window.Loaded事件中调用）
GlobalHotKey.Awake();

// 注销热键
GlobalHotKey.Unregister(VirtualModifiers.Alt | VirtualModifiers.Shift, VirtualKeys.T);
```

---

### 2. `LocalHotKey` 类
#### 函数原型
```csharp
public static class LocalHotKey
{
    // 为UI元素注册热键
    public static void Register(IInputElement target, KeyEventHandler keyevent, params Key[] keys);
    public static void Register(IInputElement target, HashSet<Key> keys, KeyEventHandler keyevent);
    
    // 为UI元素注销热键
    public static int Unregister(IInputElement target, params Key[] keys);
    public static int Unregister(IInputElement target, HashSet<Key> keys);
    public static int Unregister(IInputElement target);
    
    // 主窗口快捷方法
    public static void RegisterMainWindow(KeyEventHandler keyevent, params Key[] keys);
    public static int UnregisterMainWindow();
}
```

#### 代码示例
```csharp
// 为TextBox注册Ctrl+Enter热键
var textBox = new TextBox();
LocalHotKey.Register(
    textBox,
    (sender, e) => { if (e.Key == Key.Enter) textBox.Clear(); },
    Key.LeftCtrl, Key.Enter
);

// 为主窗口注册Esc关闭功能
LocalHotKey.RegisterMainWindow(
    (sender, e) => { if (e.Key == Key.Escape) Application.Current.MainWindow.Close(); },
    Key.Escape
);
```
