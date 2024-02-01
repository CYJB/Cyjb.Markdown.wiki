# ParseOptions 结构
 

Markdown 的解析选项。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown">Cyjb.Markdown</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public readonly struct ParseOptions
```

The ParseOptions type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_ParseOptions__ctor">ParseOptions</a></td><td>
初始化 ParseOptions 结构的新实例。</td></tr></table>&nbsp;
<a href="#parseoptions-结构">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_AttributesPrefix">AttributesPrefix</a></td><td>
属性的前缀，用于指定标题、代码或链接属性的前缀。默认为 `null`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseAutoIdentifier">UseAutoIdentifier</a></td><td>
是否支持为标题自动生成标识符，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseCodeAttributes">UseCodeAttributes</a></td><td>
是否支持代码的属性，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseCustomContainerAttributes">UseCustomContainerAttributes</a></td><td>
是否支持自定义容器的属性，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseCustomContainers">UseCustomContainers</a></td><td>
是否支持自定义容器，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseEmoji">UseEmoji</a></td><td>
是否解析表情符号，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseExtAutolink">UseExtAutolink</a></td><td>
是否支持扩展自动链接，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseExtraListStyleType">UseExtraListStyleType</a></td><td>
是否解析额外的列表样式类型（英文字母、罗马数字、希腊字母），默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseFootnotes">UseFootnotes</a></td><td>
是否支持脚注，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseHeaderAttributes">UseHeaderAttributes</a></td><td>
是否支持标题的属性，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseHeaderReferences">UseHeaderReferences</a></td><td>
是否支持将标题作为链接引用使用，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseLineLocator">UseLineLocator</a></td><td>
是否填充节点的行定位器，默认为 `false`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseLinkAttributes">UseLinkAttributes</a></td><td>
是否支持链接的属性，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseMath">UseMath</a></td><td>
是否解析数学公式，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseMathAttributes">UseMathAttributes</a></td><td>
是否支持数学公式的属性，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseStrikethrough">UseStrikethrough</a></td><td>
是否解析删除线，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseTable">UseTable</a></td><td>
是否解析表格，默认为 `true`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_ParseOptions_UseTaskListItem">UseTaskListItem</a></td><td>
是否解析任务列表项，默认为 `true`。</td></tr></table>&nbsp;
<a href="#parseoptions-结构">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.equals#system-valuetype-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.gethashcode#system-valuetype-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.valuetype.tostring#system-valuetype-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.valuetype" target="_blank" rel="noopener noreferrer">ValueType</a>。)</td></tr></table>&nbsp;
<a href="#parseoptions-结构">Back to Top</a>

## 字段
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Markdown_ParseOptions_CommonMark">CommonMark</a></td><td>
CommonMark 的解析选项。</td></tr><tr><td>![公共字段](media/pubfield.gif "公共字段")![静态成员](media/static.gif "静态成员")</td><td><a href="F_Cyjb_Markdown_ParseOptions_Default">Default</a></td><td>
默认的解析选项。</td></tr></table>&nbsp;
<a href="#parseoptions-结构">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown">Cyjb.Markdown 命名空间</a><br />