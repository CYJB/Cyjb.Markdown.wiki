# HtmlRenderer.WriteStartTag 方法 
 

写入指定起始标签。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
protected void WriteStartTag(
	Node node,
	string tagName,
	HtmlAttributeList? attrs = null,
	bool closed = false
)
```


#### 参数
&nbsp;<dl><dt>node</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_Node">Cyjb.Markdown.Syntax.Node</a><br />当前节点。</dd><dt>tagName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />标签名。</dd><dt>attrs (Optional)</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_HtmlAttributeList">Cyjb.Markdown.Syntax.HtmlAttributeList</a><br />标签的属性。</dd><dt>closed (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">System.Boolean</a><br />标签是否是闭合的。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Renderer_HtmlRenderer">HtmlRenderer 类</a><br /><a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />