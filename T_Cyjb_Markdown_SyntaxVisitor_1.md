# SyntaxVisitor(*TResult*) 类
 

Markdown 语法节点的访问器，可以返回指定类型的结果。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;Cyjb.Markdown.SyntaxVisitor(TResult)<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Markdown">Cyjb.Markdown</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public abstract class SyntaxVisitor<TResult>

```


#### 类型参数
&nbsp;<dl><dt>TResult</dt><dd>Visit 方法返回值的类型。</dd></dl>&nbsp;
The SyntaxVisitor(TResult) type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![受保护的方法](media/protmethod.gif "受保护的方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1__ctor">SyntaxVisitor(TResult)</a></td><td>
初始化 SyntaxVisitor(TResult) 类的新实例。</td></tr></table>&nbsp;
<a href="#syntaxvisitor(*tresult*)-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_DefaultVisit">DefaultVisit</a></td><td>
提供默认的访问行为。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Equals</a></td><td>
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
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_Visit">Visit</a></td><td>
访问指定的 Markdown 节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitBlockquote">VisitBlockquote</a></td><td>
访问指定的引用节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitBreak">VisitBreak</a></td><td>
访问指定的换行节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitCodeBlock">VisitCodeBlock</a></td><td>
访问指定的代码块节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitCodeSpan">VisitCodeSpan</a></td><td>
访问指定的行内代码段节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitCustomContainer">VisitCustomContainer</a></td><td>
访问指定的自定义容器节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitDocument">VisitDocument</a></td><td>
访问指定的文档节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitEmoji">VisitEmoji</a></td><td>
访问指定的表情符号节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitEmphasis">VisitEmphasis</a></td><td>
访问指定的强调节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitFootnote">VisitFootnote</a></td><td>
访问指定的脚注节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitFootnoteRef">VisitFootnoteRef</a></td><td>
访问指定的脚注引用节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitHeading">VisitHeading</a></td><td>
访问指定的标题节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitHtml">VisitHtml</a></td><td>
访问指定的行内 HTML 节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitHtmlBlock">VisitHtmlBlock</a></td><td>
访问指定的 HTML 块节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitLink">VisitLink</a></td><td>
访问指定的链接节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitLinkDefinition">VisitLinkDefinition</a></td><td>
访问指定的链接定义节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitList">VisitList</a></td><td>
访问指定的列表节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitListItem">VisitListItem</a></td><td>
访问指定的列表项节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitLiteral">VisitLiteral</a></td><td>
访问指定的文本节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitMathBlock">VisitMathBlock</a></td><td>
访问指定的数学公式块节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitMathSpan">VisitMathSpan</a></td><td>
访问指定的行内数学公式节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitParagraph">VisitParagraph</a></td><td>
访问指定的段落节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitStrikethrough">VisitStrikethrough</a></td><td>
访问指定的删除节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitStrong">VisitStrong</a></td><td>
访问指定的加粗节点。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitTable">VisitTable</a></td><td>
访问指定的表格。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitTableCell">VisitTableCell</a></td><td>
访问指定的表格单元格。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitTableRow">VisitTableRow</a></td><td>
访问指定的表格行。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_SyntaxVisitor_1_VisitThematicBreak">VisitThematicBreak</a></td><td>
访问指定的分割线节点。</td></tr></table>&nbsp;
<a href="#syntaxvisitor(*tresult*)-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown">Cyjb.Markdown 命名空间</a><br />