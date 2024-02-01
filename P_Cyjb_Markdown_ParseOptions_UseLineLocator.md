# ParseOptions.UseLineLocator 属性 
 

是否填充节点的行定位器，默认为 `false`。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown">Cyjb.Markdown</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public bool UseLineLocator { get; set; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>

## Remarks
填充行定位器后，可以支持通过 <a href="P_Cyjb_Markdown_Syntax_Node_LinePositionSpan">LinePositionSpan</a> 获取节点的行列位置。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_ParseOptions">ParseOptions 结构</a><br /><a href="N_Cyjb_Markdown">Cyjb.Markdown 命名空间</a><br />