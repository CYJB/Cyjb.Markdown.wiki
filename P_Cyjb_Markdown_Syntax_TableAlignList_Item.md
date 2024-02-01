# TableAlignList.Item 属性 
 

获取或设置指定列的对齐方式。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public TableAlign this[
	int index
] { get; set; }
```


#### 参数
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">System.Int32</a><br />要设置的列。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Markdown_Syntax_TableAlign">TableAlign</a><br />指定列的对齐方式。

## Exceptions
&nbsp;<table><tr><th>异常</th><th>条件</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception" target="_blank" rel="noopener noreferrer">ArgumentOutOfRangeException</a></td><td>*index* 小于零或大于等于列数。</td></tr></table>

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_TableAlignList">TableAlignList 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />