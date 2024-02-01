# BaseRenderer.OutputEmptyTableHeading 属性 
 

是否输出空的表格标题，默认为 `false`。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public bool OutputEmptyTableHeading { get; set; }
```


#### 属性值
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>

## Remarks
如果表格标题的单元格全部是空的，那么若设置为 `false`， 不会输出 `<thead>`；若设置为 `true`，则会输出 `<thead>`。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Renderer_BaseRenderer">BaseRenderer 类</a><br /><a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />