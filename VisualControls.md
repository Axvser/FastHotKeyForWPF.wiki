## 可视化控件

#### 步骤1. 创建用户控件并为其使用源生成器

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

#### 步骤2. 自定义外观并完成关键的数据绑定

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

#### 现在，这个控件已经可以用于动态设定全局热键了，你可以在其他地方使用它们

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

#### 接着，让我们进入高级议题，这能让你的控件具备更好的细节

##### 议题1. 我不喜欢它的文本生成规则，例如我喜欢 Ctrl > F1 而不是 Ctrl + F1

##### 议题2. 我希望每次热键发生变更时，修改控件的文本色彩以提示用户是否成功注册了热键

##### 补充. 完整的源生成内容