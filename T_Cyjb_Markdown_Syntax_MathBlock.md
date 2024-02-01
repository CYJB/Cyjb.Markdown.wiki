# MathBlock 类
 

表示 Markdown 的数学公式块。


## 继承层次
<a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">System.Object</a><br />&nbsp;&nbsp;<a href="T_Cyjb_Markdown_Syntax_Node">Cyjb.Markdown.Syntax.Node</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Cyjb_Markdown_Syntax_BlockNode">Cyjb.Markdown.Syntax.BlockNode</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cyjb.Markdown.Syntax.MathBlock<br />
**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public sealed class MathBlock : BlockNode, 
	IEquatable<MathBlock>
```

The MathBlock type exposes the following members.


## 构造函数
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock__ctor">MathBlock</a></td><td>
使用指定的数学公式内容和文本范围初始化 MathBlock 类的新实例。</td></tr></table>&nbsp;
<a href="#mathblock-类">Back to Top</a>

## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_MathBlock_Attributes">Attributes</a></td><td>
获取数学公式的属性列表。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_MathBlock_Content">Content</a></td><td>
获取或设置数学公式的内容。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_FirstChild">FirstChild</a></td><td>
获取第一个子节点，如果不存在则返回 `null`。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_MathBlock_Info">Info</a></td><td>
获取或设置数学公式的信息。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_IsHtml">IsHtml</a></td><td>
获取节点是否是 HTML 节点。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_Kind">Kind</a></td><td>
获取节点的类型。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_LastChild">LastChild</a></td><td>
获取最后一个子节点，如果不存在则返回 `null`。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_LinePositionSpan">LinePositionSpan</a></td><td>
获取节点的行列位置范围。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_Locator">Locator</a></td><td>
获取或设置关联到的行定位器。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_BlockNode_Next">Next</a></td><td>
获取后继兄弟节点。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_BlockNode">BlockNode</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_Parent">Parent</a></td><td>
获取所属父节点。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_BlockNode_Prev">Prev</a></td><td>
获取前驱兄弟节点。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_BlockNode">BlockNode</a>。)</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_Node_Span">Span</a></td><td>
获取或设置节点的文本范围。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr></table>&nbsp;
<a href="#mathblock-类">Back to Top</a>

## 方法
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_Accept">Accept(SyntaxVisitor)</a></td><td>
应用指定的访问器。
 (重写 <a href="M_Cyjb_Markdown_Syntax_Node_Accept">Node.Accept(SyntaxVisitor)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_Accept__1">Accept(TResult)(SyntaxVisitor(TResult))</a></td><td>
应用指定的访问器。
 (重写 <a href="M_Cyjb_Markdown_Syntax_Node_Accept__1">Node.Accept(TResult)(SyntaxVisitor(TResult))</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_Node_Accept__1">Accept(TResult)(SyntaxVisitor(TResult))</a></td><td>
应用指定的访问器。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_Equals">Equals(MathBlock)</a></td><td>
返回当前对象是否等于同一类型的另一对象。</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_Equals_1">Equals(Object)</a></td><td>
返回当前对象是否等于另一对象。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.equals#system-object-equals(system-object)" target="_blank" rel="noopener noreferrer">Object.Equals(Object)</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_GetHashCode">GetHashCode</a></td><td>
返回当前对象的哈希值。
 (重写 <a href="https://docs.microsoft.com/dotnet/api/system.object.gethashcode#system-object-gethashcode" target="_blank" rel="noopener noreferrer">Object.GetHashCode()</a>.)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="https://docs.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td><td>
Gets the <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.
 (继承自 <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_Node_Remove">Remove</a></td><td>
将当前节点从父节点中移除。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr><tr><td>![公共方法](media/pubmethod.gif "公共方法")</td><td><a href="M_Cyjb_Markdown_Syntax_Node_ToString">ToString</a></td><td>
返回当前对象的字符串表示形式。
 (继承自 <a href="T_Cyjb_Markdown_Syntax_Node">Node</a>。)</td></tr></table>&nbsp;
<a href="#mathblock-类">Back to Top</a>

## 运算符
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_op_Equality">Equality</a></td><td>
返回指定的 MathBlock 是否相等。</td></tr><tr><td>![公共运算符](media/puboperator.gif "公共运算符")![静态成员](media/static.gif "静态成员")</td><td><a href="M_Cyjb_Markdown_Syntax_MathBlock_op_Inequality">Inequality</a></td><td>
返回指定的 MathBlock 是否不相等。</td></tr></table>&nbsp;
<a href="#mathblock-类">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />