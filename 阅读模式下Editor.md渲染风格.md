Wiz.Editor.md 可以支持替换为知阅读模式下默认的**Markdown**渲染：

![](http://img.bbs.csdn.net/upload/201612/21/1482284059_699205.png)

这是通过拦截为知的js文件方法实现的，Wiz.Editor.md 设置了替换为知渲染的话，会自动修改这个js文件，但是若遇到系统开启UAC控制，就无法修改，这时候可以手动修改这个文件。

方法：
 
1. 到为知笔记安装目录下；
2. 打开`WizTools/htmleditor/utils.js`文件；
3. 找到方法`function WizIsMarkdown(doc) {`；
4. 在其后面添加`return false;`即可。

这样就可以拦截掉默认的**Markdown**渲染。