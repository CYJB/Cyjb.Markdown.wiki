# HtmlRenderer 类
 

Markdown 的 HTML 渲染器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Markdown_SyntaxVisitor">Cyjb.Markdown.SyntaxVisitor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Markdown_SyntaxWalker">Cyjb.Markdown.SyntaxWalker</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Markdown.Renderer.HtmlRenderer<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.0

## 语法

**C#**<br />
``` C#
public class HtmlRenderer : SyntaxWalker
```

The HtmlRenderer type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer__ctor">HtmlRenderer</a></td><td>
初始化 HtmlRenderer 类的新实例。</td></tr></table>&nbsp;
<a href="#htmlrenderer-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Renderer_HtmlRenderer_SoftBreak">SoftBreak</a></td><td>
获取或设置软换行的字符，默认为 `\n`。</td></tr></table>&nbsp;
<a href="#htmlrenderer-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_AddAttributeModifier">AddAttributeModifier</a></td><td>
添加指定的 HTML 属性修改器。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_Clear">Clear</a></td><td>
清除已生成的 HTML 文本。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxWalker_DefaultVisit">DefaultVisit</a></td><td>
提供默认的访问行为。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxWalker">SyntaxWalker</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_Visit">Visit</a></td><td>
访问指定的 Markdown 节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitBreak">VisitBreak</a></td><td>
访问指定的换行节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitBreak">SyntaxVisitor.VisitBreak(Break)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitCodeBlock">VisitCodeBlock</a></td><td>
访问指定的代码块节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitCodeBlock">SyntaxVisitor.VisitCodeBlock(CodeBlock)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitCodeSpan">VisitCodeSpan</a></td><td>
访问指定的行内代码段节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitCodeSpan">SyntaxVisitor.VisitCodeSpan(CodeSpan)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitDocument">VisitDocument</a></td><td>
访问指定的文档节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitEmphasis">VisitEmphasis</a></td><td>
访问指定的强调节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitEmphasis">SyntaxVisitor.VisitEmphasis(Emphasis)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitHeading">VisitHeading</a></td><td>
访问指定的标题节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHeading">SyntaxVisitor.VisitHeading(Heading)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitHtml">VisitHtml</a></td><td>
访问指定的行内 HTML 节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHtml">SyntaxVisitor.VisitHtml(Html)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitHtmlBlock">VisitHtmlBlock</a></td><td>
访问指定的 HTML 块节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHtmlBlock">SyntaxVisitor.VisitHtmlBlock(HtmlBlock)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitLink">VisitLink</a></td><td>
访问指定的链接节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLink">SyntaxVisitor.VisitLink(Link)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitLinkDefinition">VisitLinkDefinition</a></td><td>
访问指定的链接定义节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLinkDefinition">SyntaxVisitor.VisitLinkDefinition(LinkDefinition)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitList">VisitList</a></td><td>
访问指定的列表节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitList">SyntaxVisitor.VisitList(List)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitListItem">VisitListItem</a></td><td>
访问指定的列表项节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitListItem">SyntaxVisitor.VisitListItem(ListItem)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitLiteral">VisitLiteral</a></td><td>
访问指定的文本节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLiteral">SyntaxVisitor.VisitLiteral(Literal)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitParagraph">VisitParagraph</a></td><td>
访问指定的段落节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitParagraph">SyntaxVisitor.VisitParagraph(Paragraph)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitQuote">VisitQuote</a></td><td>
访问指定的引用节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitQuote">SyntaxVisitor.VisitQuote(Quote)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitStrikethrough">VisitStrikethrough</a></td><td>
访问指定的删除节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitStrikethrough">SyntaxVisitor.VisitStrikethrough(Strikethrough)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitStrong">VisitStrong</a></td><td>
访问指定的加粗节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitStrong">SyntaxVisitor.VisitStrong(Strong)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_VisitThematicBreak">VisitThematicBreak</a></td><td>
访问指定的分割线节点。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_VisitThematicBreak">SyntaxVisitor.VisitThematicBreak(ThematicBreak)</a>.)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_Write">Write</a></td><td>
写入指定的文本。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_WriteEndTag">WriteEndTag</a></td><td>
写入指定结束标签。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_WriteLine">WriteLine</a></td><td>
写入一个换行，不会添加空行。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_WriteRaw">WriteRaw</a></td><td>
写入指定的文本（不做 HTML 转义）。</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_Renderer_HtmlRenderer_WriteStartTag">WriteStartTag</a></td><td>
写入指定起始标签。</td></tr></table>&nbsp;
<a href="#htmlrenderer-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown_Renderer">Cyjb.Markdown.Renderer 命名空间</a><br />