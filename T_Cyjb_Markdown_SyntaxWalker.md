# SyntaxWalker 类
 

深度优先遍历所有 Markdown 语法节点的访问器。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Markdown_SyntaxVisitor">Cyjb.Markdown.SyntaxVisitor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Markdown.SyntaxWalker<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Markdown_Renderer_BaseRenderer">Cyjb.Markdown.Renderer.BaseRenderer</a><br />
**Namespace:**&nbsp;<a href="N_Cyjb_Markdown">Cyjb.Markdown</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public abstract class SyntaxWalker : SyntaxVisitor
```

The SyntaxWalker type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_SyntaxWalker__ctor">SyntaxWalker</a></td><td>
使用指定的遍历深度初始化 SyntaxWalker 类的新实例。</td></tr></table>&nbsp;
<a href="#syntaxwalker-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxWalker_DefaultVisit">DefaultVisit</a></td><td>
提供默认的访问行为。
 (重写 <a href="M_Cyjb_Markdown_SyntaxVisitor_DefaultVisit">SyntaxVisitor.DefaultVisit(Node)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">GetHashCode</a></td><td>
Serves as the default hash function.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">ToString</a></td><td>
Returns a string that represents the current object.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_Visit">Visit</a></td><td>
访问指定的 Markdown 节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitBlockquote">VisitBlockquote</a></td><td>
访问指定的引用节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitBreak">VisitBreak</a></td><td>
访问指定的换行节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitCodeBlock">VisitCodeBlock</a></td><td>
访问指定的代码块节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitCodeSpan">VisitCodeSpan</a></td><td>
访问指定的行内代码段节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitCustomContainer">VisitCustomContainer</a></td><td>
访问指定的自定义容器节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitDocument">VisitDocument</a></td><td>
访问指定的文档节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitEmoji">VisitEmoji</a></td><td>
访问指定的表情符号节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitEmphasis">VisitEmphasis</a></td><td>
访问指定的强调节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitFootnote">VisitFootnote</a></td><td>
访问指定的脚注节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitFootnoteRef">VisitFootnoteRef</a></td><td>
访问指定的脚注引用节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHeading">VisitHeading</a></td><td>
访问指定的标题节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHtml">VisitHtml</a></td><td>
访问指定的行内 HTML 节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitHtmlBlock">VisitHtmlBlock</a></td><td>
访问指定的 HTML 块节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLink">VisitLink</a></td><td>
访问指定的链接节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLinkDefinition">VisitLinkDefinition</a></td><td>
访问指定的链接定义节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitList">VisitList</a></td><td>
访问指定的列表节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitListItem">VisitListItem</a></td><td>
访问指定的列表项节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitLiteral">VisitLiteral</a></td><td>
访问指定的文本节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitMathBlock">VisitMathBlock</a></td><td>
访问指定的数学公式块节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitMathSpan">VisitMathSpan</a></td><td>
访问指定的行内数学公式节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitParagraph">VisitParagraph</a></td><td>
访问指定的段落节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitStrikethrough">VisitStrikethrough</a></td><td>
访问指定的删除节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitStrong">VisitStrong</a></td><td>
访问指定的加粗节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitTable">VisitTable</a></td><td>
访问指定的表格。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitTableCell">VisitTableCell</a></td><td>
访问指定的表格单元格。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitTableRow">VisitTableRow</a></td><td>
访问指定的表格行。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_VisitThematicBreak">VisitThematicBreak</a></td><td>
访问指定的分割线节点。
 (继承自 <a href="T_Cyjb_Markdown_SyntaxVisitor">SyntaxVisitor</a>。)</td></tr></table>&nbsp;
<a href="#syntaxwalker-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown">Cyjb.Markdown 命名空间</a><br />