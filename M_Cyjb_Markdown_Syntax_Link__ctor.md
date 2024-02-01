# Link 构造函数 (Boolean, LinkDefinition, TextSpan)
 

使用指定的链接定义和文本范围初始化 <a href="T_Cyjb_Markdown_Syntax_Link">Link</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public Link(
	bool isImage,
	LinkDefinition definition,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span = default
)
```


#### 参数
&nbsp;<dl><dt>isImage</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />是否是图片。</dd><dt>definition</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_LinkDefinition">Cyjb.Markdown.Syntax.LinkDefinition</a><br />链接的定义。</dd><dt>span (Optional)</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />文本的范围。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*definition* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_Link">Link 类</a><br /><a href="Overload_Cyjb_Markdown_Syntax_Link__ctor">Link 重载</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />