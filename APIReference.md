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
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        protected override void OnSourceInitialized(EventArgs e)
        {
            base.OnSourceInitialized(e);

            // 当主窗口句柄生成完毕，启用此方法以激活全局热键
            GlobalHotKey.Awake();

            // 注册
            GlobalHotKey.Register(VirtualModifiers.Ctrl | VirtualModifiers.Alt, // 系统级 - Keys
                                  VirtualKeys.F1,                               // 非系统级 - Key
                                  [Test1, Test2]);                              // 事件

            // 注销
            GlobalHotKey.Unregister(VirtualModifiers.Ctrl | VirtualModifiers.Alt,
                                    VirtualKeys.F1);
        }

        protected override void OnClosed(EventArgs e)
        {
            // 当主窗口关闭，释放全局热键相关资源
            GlobalHotKey.Dispose();

            base.OnClosed(e);
        }

        private void Test1(object? sender, HotKeyEventArgs e)
        {
            // 如果您在不可见模式下管理热键，则sender将始终为空
            if (sender != null && sender is HotKeyBox hkb)
            {
                // 如果在可视模式下管理热键，则发送方可能是您的自定义用户控件
            }

            // 当然，您可以同时使用这两种模式，也可以使用不同的热键触发相同的事件
        }

        private void Test2(object? sender, HotKeyEventArgs e)
        {
            MessageBox.Show($"{e.Modifiers}");
            // 系统级别按键的单一合并值

            MessageBox.Show($"{e.GetModifierKeys().Count()}");
            // 解算单一合并值,可以具体地访问多个系统级别按键

            MessageBox.Show($"{e.GetVirtualKey()}");
            // 非系统级别按键在全局热键的注册中,只能包含一个按键
        }
    }
```

---

### 2. `LocalHotKey` 类
#### 函数原型
```csharp
public static class LocalHotKey
{
    // 注册热键
    public static void Register(IInputElement target, KeyEventHandler keyevent, params Key[] keys);
    public static void Register(IInputElement target, HashSet<Key> keys, KeyEventHandler keyevent);
    
    // 注销热键
    public static int Unregister(IInputElement target, params Key[] keys);
    public static int Unregister(IInputElement target, HashSet<Key> keys);
    public static int Unregister(IInputElement target, ICollection<HashSet<Key>> keysgroup);
    public static int Unregister(IInputElement target);

    // 主窗口可以简化参数传递
    public static void RegisterMainWindow(KeyEventHandler keyevent, params Key[] keys);
    public static void RegisterMainWindow(HashSet<Key> keys, KeyEventHandler keyevent);
    public static int UnregisterMainWindow(params Key[] keys);
    public static int UnregisterMainWindow(HashSet<Key> keys);
    public static int UnregisterMainWindow();
}
```

#### 代码示例
```csharp
            // 通常建议提前定义好所有的哈希表，然后用哈希表来执行注册和注销操作，这是最佳实践
            HashSet<Key> boxShow = [Key.LeftCtrl, Key.Enter];
            HashSet<Key> windowClose = [Key.Escape];

            // 为TextBox注册Ctrl+Enter热键
            var textBox = new TextBox();
            LocalHotKey.Register(textBox, boxShow, (sender, e) =>
            {
                MessageBox.Show("Ctrl+Enter");
            });

            // 为主窗口注册Esc关闭功能
            LocalHotKey.RegisterMainWindow(windowClose, (sender, e) =>
            {
                if (e.Key == Key.Escape) Application.Current.MainWindow.Close();
            });

            // 为主窗口注销Esc关闭功能
            LocalHotKey.UnregisterMainWindow(windowClose);

            // 如果使用这条重载，会先转换为HashSet<Key>，然后再执行注册操作
            // 此处用集合表达式会发生API冲突，其他地方不会
            LocalHotKey.UnregisterMainWindow(Key.Escape);
```
