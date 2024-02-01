# Document.Parse 方法 (String, Nullable(ParseOptions))
 

解析指定 Markdown 字符串，并返回解析后的语法树。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown">Cyjb.Markdown</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public static Document Parse(
	string text,
	ParseOptions? options = null
)
```


#### 参数
&nbsp;<dl><dt>text</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />要解析的字符串。</dd><dt>options (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank" rel="noopener noreferrer">System.Nullable</a>(<a href="T_Cyjb_Markdown_ParseOptions">ParseOptions</a>)<br />解析的选项。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Markdown_Document">Document</a><br />解析得到的 Markdown 语法树。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Document">Document 类</a><br /><a href="Overload_Cyjb_Markdown_Document_Parse">Parse 重载</a><br /><a href="N_Cyjb_Markdown">Cyjb.Markdown 命名空间</a><br />