# BaseRenderer.VisitFootnote 方法 
 

访问指定的脚注节点。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public override void VisitFootnote(
	Footnote node
)
```


#### 参数
&nbsp;<dl><dt>node</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_Footnote">Cyjb.Markdown.Syntax.Footnote</a><br />要访问的脚注节点。</dd></dl>

## Remarks
这里只提前处理内部脚注引用，但不做输出，避免在渲染正常节点时输出脚注。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Renderer_BaseRenderer">BaseRenderer 类</a><br /><a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />