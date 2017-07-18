## HTML
* HTML：Hyper Text Markup Language，超文本标记语言，不是编程语言。
## HTML基本语法
* 常规标记：<标记 属性=“属性值” 属性=“属性值”></标记>
* 空标记：<标记 属性=“属性值” />
## HTML常用标记
1. 文本标题（从大到小）
> `<h1>一级标题</h1>`  
> `<h2>二级标题</h2>`  
......  
> `<h6>六级标题</h6>`  
2. 段落标记  
> `<p>段落文本内容</p>`
3. 加粗    
> `<strong>加粗内容</strong>`   
> `<b>加粗内容</b>`（弃用）   
4. 倾斜
> `<em>强调段落中的某些内容</em>`  
> `<i>倾斜内容</i>`（弃用）  
5. 下划线  
> `<ins>下划线内容</ins>`  
> `<u>下划线内容</u>`（弃用）  
6. 删除线  
> `<del>删除线内容</del>`  
> `<s>删除线内容</s>`（弃用）  
7. 强制转行  
> `<br/>`  
8. 水平线  
> `<hr/>`  
9. 定义上标字
> `<p>2<sup>3</sup></p>` 为2的3次方  
10. 定义下标字
> `<p>Ca(OH)<sub>2</sub></p>` 为氢氧化钙  
11. 预格式
> `<pre>这里的内容保留原本的结构，包括空行和空格</pre>`  
12. 无序列表（unordered list）
> `<ul><li></li></ul>`  
13. 有序列表（ordered list）
> `<ol><li></li></ol>`  
14. 自定义列表（definition list）
> `<dl><dt><dd></dd></dt></dl>`  
15. 插入图片
> `<img src="目标文件路径及全称" alt="图片替换文本" title="图片标题" />`  
16. 超链接
> `<a href="目标文件路径及全称/连接地址">链接文本/图片</a>`  
* 锚链接a（a标签）的属性为href和target  
* target：页面打开方式，分为_self：在当前页面进行跳转（默认）和_blank：保留原始页面，再进行跳转  
* 补充：`<base target=“blank”>`为页面上所有a标签设置跳转方式（一般放在titile标签下面）
17. 插入图片
> `<img src="目标文件路径及全称" alt="图片替换文本" title="图片标题" />`  
* alt：若图片加载不出来显示的文字
* title：鼠标停放在图片上显示出的文字（介绍图片）  
18. 表格table（作用为显示数据）  
> `<table>`  
      `<tr>`  
         `<td></td>`  
         `<td></td>`  
      `</tr>`  
  `</table>`  
* 表格的相关属性：
width="表格的宽度"  
height="表格的高度"  
border="表格的边框"  
bgcolor="表格的背景色"  
cellspacing="单元格与单元格之间的间距"  
cellpadding="单元格与内容之间的空隙"  
水平对齐方式：align="left/center/right"  
19. 表单form（用于收集用户的信息）
> `<form name="表单名称" method="post/get" action=""><input ...></form>`
* input 元素：  
文本框 `<input type="text" value="默认值"/>`  
密码框 `<input type="password" />`  
提交按钮 `<input type="submit" value="按钮内容" />`  
重置按钮 `<input type="reset" value="按钮内容" />`  
单选框/单选按钮  
`<input type="radio" name="ral"/>`  
`<input type="radio" name="ral" />`单选按钮里的name属性必须写，同一组单选按钮的name属性值必须一样。  
复选框  
`<input type="checkbox" name="like" />`  
`<input type="checkbox" name="like" disabled="disabled" />`(disabled="disabled" :禁用),(checked="checked" :默认选中)  
下拉菜单  
`<select name=""><option>菜单内容</option></select>`  
多行文本框（文本域）`<textarea name="textarea" cols="字符宽度" rows="行数"></textarea>`  
按钮`<input name="'" type="button" value=“按钮内容” />`  
（它和submit的区别是 ，submit是提交按钮 起到提交信息的作用，button只起到跳转的作用，不进行提交。）
20. 块级元素div
`<div id="id名"/class="class名"></div>` 文档区域，文档布局对象   
特点：1.独占一行； 2.可以设置宽高； 3默认宽度一整行
21. 行内元素span  
`<span></span>` 文本结点（某一小段文本，或是某一个字）  
特点：1.一行里面可以显示多个； 2.无法设置宽高； 3宽高由内容来决定  


