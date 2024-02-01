# Emoji.GetEmoji 方法 
 

返回指定代码表示的表情符号。

**Namespace:**&nbsp;<a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax</a><br />**Assembly:**&nbsp;Cyjb.Markdown (in Cyjb.Markdown.dll) Version: 1.0.2+f073417ab111e884603147b5dc42e8ccc863a984

## 语法

**C#**<br />
``` C#
public static Emoji? GetEmoji(
	StringView code,
	<a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a> span = default
)
```


#### 参数
&nbsp;<dl><dt>code</dt><dd>Type: StringView<br />表情符号代码。</dd><dt>span (Optional)</dt><dd>Type: <a href="https://github.com/CYJB/Cyjb/wiki/T_Cyjb_Text_TextSpan" target="_blank" rel="noopener noreferrer">Cyjb.Text.TextSpan</a><br />文本的范围。</dd></dl>

#### 返回值
Type: <a href="T_Cyjb_Markdown_Syntax_Emoji">Emoji</a><br />指定代码表示的表情符号，如果并非表情符号代码，则返回 `null`。

## Remarks
有关可用表情符号和代码的完整列表，请查看 [Emoji-Cheat-Sheet](https://github.com/ikatyang/emoji-cheat-sheet/)。

## 参见


#### Reference
<a href="T_Cyjb_Markdown_Syntax_Emoji">Emoji 类</a><br /><a href="N_Cyjb_Markdown_Syntax">Cyjb.Markdown.Syntax 命名空间</a><br />