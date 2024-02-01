# Html 构造函数 
 

使用指定的 HTML 节点类型、内容和文本范围初始化 <a href="T_Cyjb_Markdown_Syntax_Html">Html</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public Html(
	MarkdownKind kind,
	string content,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span = default
)
```


#### 参数
&nbsp;<dl><dt>kind</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">Cyjb.Markdown.Syntax.MarkdownKind</a><br />HTML 节点类型。</dd><dt>content</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />HTML 节点完整文本。</dd><dt>span (Optional)</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />文本的范围。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*kind* 不是 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlStartTag</a>、<a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlEndTag</a>、 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlComment</a>、<a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlCData</a>、 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlDeclaration</a> 或 <a href="T_Cyjb_Markdown_Syntax_MarkdownKind">HtmlProcessing</a> 之一。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*content* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_Html">Html 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />