# Table 构造函数 
 

使用指定的标题行和文本范围初始化 <a href="T_Cyjb_Markdown_Syntax_Table">Table</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public Table(
	TableRow heading,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span = default
)
```


#### 参数
&nbsp;<dl><dt>heading</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_TableRow">Cyjb.Markdown.Syntax.TableRow</a><br />标题行。</dd><dt>span (Optional)</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />文本范围。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*heading* 为 `null`。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_Table">Table 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />