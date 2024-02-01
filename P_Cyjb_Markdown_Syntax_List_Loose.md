# List.Loose 属性 
 

获取或设置当前列表是否是松散的。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public bool Loose { get; set; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>

## Remarks
松散的列表表示任一列表项间使用了空行进行分割， 或者某个列表项包含了使用空行分割的两个块节点。一般来说， 松散列表中的段落在输出 HTML 时会使用 `<p>` 标签包裹， 但非松散列表不需要包裹。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_List">List 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />