# Html.Value 属性 
 

获取 HTML 节点的值。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public string Value { get; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>

## Remarks
对于 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlStartTag</a> 和 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlEndTag</a>， 返回其标签名；对于其它 Html 类型，返回其内容（不包含起始和结束分隔符）

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_Html">Html 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />