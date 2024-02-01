# BaseRenderer.GenerateFootnoteId 方法 
 

生成指定脚注的标识符。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
protected virtual void GenerateFootnoteId(
	Footnote footnote,
	out string id,
	out string refId
)
```


#### 参数
&nbsp;<dl><dt>footnote</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_Footnote">Cyjb.Markdown.Syntax.Footnote</a><br />要检查的脚注。</dd><dt>id</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />脚注的标识符。</dd><dt>refId</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />脚注引用的标识符。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Renderer_BaseRenderer">BaseRenderer 类</a><br /><a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />