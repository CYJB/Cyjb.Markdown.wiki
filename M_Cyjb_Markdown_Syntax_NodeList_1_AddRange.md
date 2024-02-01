# NodeList(*T*).AddRange 方法 
 

将指定范围的节点添加到当前列表中。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public void AddRange(
	T start,
	T end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_NodeList_1">*T*</a><br />要添加的起始节点（包含）。</dd><dt>end</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_NodeList_1">*T*</a><br />要添加的结束节点（不含）。</dd></dl>

## Remarks
如果 *start* 为 `null`，那么什么都不做。如果 *end* 为 `null`，那么将从 *start* 开始的所有节点都添加到当前列表。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_NodeList_1">NodeList(T) 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />