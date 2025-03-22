## 可视化控件

#### 步骤1. 源生成器

```csharp
using FastHotKeyForWPF;
using System.Windows.Controls;

namespace Test_HotKey
{
    [HotKeyComponent]
    public partial class HotKeyBox : UserControl
    {
        public HotKeyBox()
        {
            InitializeComponent();
        }

        private void TextBox_MouseEnter(object sender, System.Windows.Input.MouseEventArgs e)
        {
            if (sender is TextBox box)
            {
                box.Focusable = true;
                box.Focus();
            }
        }

        private void TextBox_MouseLeave(object sender, System.Windows.Input.MouseEventArgs e)
        {
            if (sender is TextBox box)
            {
                box.Focusable = false;
                System.Windows.Input.Keyboard.ClearFocus();
            }
        }
    }
}
```

#### 步骤2. 外观 & 数据绑定

```xml
<UserControl x:Class="Test_HotKey.HotKeyBox"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:Test_HotKey"
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">
    <UserControl.Template>
        <ControlTemplate>
            <TextBox KeyDown="OnHotKeyReceived"
                     MouseEnter="TextBox_MouseEnter"
                     MouseLeave="TextBox_MouseLeave"
                     Text="{Binding Text, RelativeSource={RelativeSource AncestorType=local:HotKeyBox}}" 
                     Foreground="{TemplateBinding Foreground}" 
                     FontSize="{TemplateBinding FontSize}"
                     IsReadOnly="True"/>
        </ControlTemplate>
    </UserControl.Template>
</UserControl>
```

现在，这个控件已经可以用于动态设定全局热键了，你可以在其他地方使用它们

```xml
<Window x:Class="Test_HotKey.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:Test_HotKey"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
    <Grid>
        <local:HotKeyBox Width="400" Height="50" Handler="HotKeyBox_Handler"/>
        <local:HotKeyBox Width="400" Height="50" Handler="HotKeyBox_Handler_1" Margin="200,269,200,116"/>
    </Grid>
</Window>
```

## 高级议题

#### 议题1. 显示规则

```csharp
    [HotKeyComponent]
    public partial class HotKeyBox : UserControl
    {
        partial void OnHotKeyUpdated() // 例如你喜欢用 > 连接按键符，并且希望不显示 key 为 0x0000 时右边的文本
        {
            Text = key == 0x0000 ?
                string.Join(" > ", [.. modifiers.GetNames()]) :
                string.Join(" > ", [.. modifiers.GetNames(), key.ToString()]);
        }
    {
```

#### 议题2. 注册回调

```csharp
    [HotKeyComponent]
    public partial class HotKeyBox : UserControl
    {
        partial void OnSuccess()
        {
            Foreground = Brushes.Lime;
        }

        partial void OnFailed()
        {
            Foreground = Brushes.Red;
        }

        // 在成功or失败时修改文本色彩或执行其它操作，这能更好的提示用户当前系统的状态
        // 注意它的发生会先于文本更新
    {
```

## SuperHotKeyBox 生成内容

### 属性

| 属性名称       | 类型   | 可重写 | 描述                                                                 |
|----------------|--------|--------|----------------------------------------------------------------------|
| `IsRegistered` | `bool` | 是     | 表示热键是否成功注册，重写时可添加自定义逻辑（如日志记录）。         |
| `Text`         | `string` | 是   | 热键文本显示，重写时可自定义文本格式（如添加前缀）。                 |

### 方法

| 方法名称            | 可重写 | 描述                                                                 |
|---------------------|--------|----------------------------------------------------------------------|
| `Invoke()`          | 是     | 触发热键事件，重写时可添加自定义逻辑（如日志记录）。                 |
| `Covered()`         | 是     | 处理热键被覆盖的情况，重写时可添加自定义逻辑（如显示提示）。         |
| `OnHotKeyReceived()`| 是     | 处理键盘输入事件，重写时可过滤特定按键（如忽略 Shift 键）。          |
| `UpdateHotKey()`    | 是     | 更新热键状态，重写时可添加自定义逻辑（如日志记录）。                 |

### 部分方法

| 方法名称               | 描述                                                                 |
|------------------------|----------------------------------------------------------------------|
| `OnFailed()`           | 热键注册失败时触发，可扩展逻辑（如显示错误提示）。                   |
| `OnSuccess()`          | 热键注册成功时触发，可扩展逻辑（如显示成功提示）。                   |
| `OnModifiersChanged()` | 修饰键变化时触发，可扩展逻辑（如记录日志）。                         |
| `OnKeysChanged()`      | 触发键变化时触发，可扩展逻辑（如记录日志）。                         |
| `OnHotKeyInvoking()`   | 热键事件触发前触发，可扩展逻辑（如记录日志）。                       |
| `OnHotKeyInvoked()`    | 热键事件触发后触发，可扩展逻辑（如记录日志）。                       |
| `OnCovering()`         | 热键被覆盖前触发，可扩展逻辑（如记录日志）。                         |
| `OnCovered()`          | 热键被覆盖后触发，可扩展逻辑（如记录日志）。                         |
| `OnHotKeyUpdating()`   | 热键更新前触发，可扩展逻辑（如记录日志）。                           |
| `OnHotKeyUpdated()`    | 热键更新后触发，可扩展逻辑（如记录日志）。                           |

