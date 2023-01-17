# IAttributeModifier.UpdateAttributes 方法 
 

更新 HTML 标签的属性。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
void UpdateAttributes(
	Node node,
	string tagName,
	Dictionary<string, string> attributes
)
```


#### 参数
&nbsp;<dl><dt>node</dt><dd>Type: <a href="T_Cyjb_Markdown_Node">Cyjb.Markdown.Node</a><br />当前节点。</dd><dt>tagName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">System.String</a><br />当前标签名。</dd><dt>attributes</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">System.Collections.Generic.Dictionary</a>(<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>)<br />当前属性字典。</dd></dl>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Renderer_IAttributeModifier">IAttributeModifier 接口</a><br /><a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />