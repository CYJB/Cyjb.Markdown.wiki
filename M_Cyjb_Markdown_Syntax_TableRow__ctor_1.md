# TableRow 构造函数 (IEnumerable(TableCell), TextSpan)
 

使用指定的单元格集合和文本范围初始化 <a href="T_Cyjb_Markdown_Syntax_TableRow">TableRow</a> 类的新实例。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public TableRow(
	IEnumerable<TableCell> cells,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span = default
)
```


#### 参数
&nbsp;<dl><dt>cells</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank" rel="noopener noreferrer">System.Collections.Generic.IEnumerable</a>(<a href="T_Cyjb_Markdown_Syntax_TableCell">TableCell</a>)<br />单元格集合。</dd><dt>span (Optional)</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />文本范围。</dd></dl>

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentnullexception" target="_blank" rel="noopener noreferrer">ArgumentNullException</a></td><td>*cells* 为 `null`。</td></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentexception" target="_blank" rel="noopener noreferrer">ArgumentException</a></td><td>*cells* 是空的。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_TableRow">TableRow 类</a><br /><a href="Overload_Cyjb_Markdown_Syntax_TableRow__ctor">TableRow 重载</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />