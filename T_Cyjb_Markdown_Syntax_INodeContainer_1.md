# INodeContainer(*TNode*) 接口
 

表示 Markdown 的容器节点。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public interface INodeContainer<TNode>
where TNode : Node

```


#### 类型参数
&nbsp;<dl><dt>TNode</dt><dd>子节点类型。</dd></dl>&nbsp;
The INodeContainer(TNode) type exposes the following members.


## 属性
&nbsp;<table><tr><th></th><th>名称</th><th>说明</th></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_INodeContainer_1_Children">Children</a></td><td>
获取子节点列表。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_INodeContainer_1_FirstChild">FirstChild</a></td><td>
获取第一个子节点，如果不存在则返回 `null`。</td></tr><tr><td>![公共属性](media/pubproperty.gif "公共属性")</td><td><a href="P_Cyjb_Markdown_Syntax_INodeContainer_1_LastChild">LastChild</a></td><td>
获取最后一个子节点，如果不存在则返回 `null`。</td></tr></table>&nbsp;
<a href="#inodecontainer(*tnode*)-接口">Back to Top</a>

## 参见


#### Reference
<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />