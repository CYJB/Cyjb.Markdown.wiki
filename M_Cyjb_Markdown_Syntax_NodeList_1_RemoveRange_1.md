# NodeList(*T*).RemoveRange 方法 (*T*, *T*)
 

移除指定范围的子节点。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public void RemoveRange(
	T start,
	T end
)
```


#### 参数
&nbsp;<dl><dt>start</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_NodeList_1">*T*</a><br />要移除的起始节点（包含）。</dd><dt>end</dt><dd>Type: <a href="T_Cyjb_Markdown_Syntax_NodeList_1">*T*</a><br />要移除的结束节点（不含）。</dd></dl>

## Remarks
如果 *start* 为 `null`，或者并非当前列表内的子节点， 那么什么都不做。如果 *end* 为 `null`，那么将移除 *start* 开始的所有子节点。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_NodeList_1">NodeList(T) 类</a><br /><a href="Overload_Cyjb_Markdown_Syntax_NodeList_1_RemoveRange">RemoveRange 重载</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />