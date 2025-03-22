## 添加`SourceGenerator`到`.NET framework`中

#### 步骤1. 配置`.csproj`

```xml
<LangVersion>latest</LangVersion>
```

#### 步骤2. 添加生成器

解决方案 > 引用 > 分析器 > 右键添加 > 找到项目文件中的分析器.dll

`...\packages\FastHotKeyForWPF.Generator.1.4.0\analyzers\dotnet\cs\FastHotKeyForWPF.Generator.dll`

选择并确定添加，就可以开始使用源生成器了！