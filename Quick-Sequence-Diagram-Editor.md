
该文档翻译自sdedit的官方教程[http://sdedit.sourceforge.net/index.html](http://sdedit.sourceforge.net/index.html)

# 综述
Quick Sequence Diagram Editor 是一个使用对象和消息文本来创建UML序列图的工具。关于对象和消息的描述遵循一套简单的[语法](http://sdedit.sourceforge.net/enter_text/index.html)。  

该工具支持活动者(actor)，构造器(constructors)，析构器(destructors)， 线程和可用于表达条件与循环的注释(见[示例](http://sdedit.sourceforge.net/example/index.html))。  

感谢[FreeHEP Vectorgraphics](http://java.freehep.org/vectorgraphics)库，序列图可以导出成多种格式，包括PDF， (E)PS， SVC, SWF, EMF, GIF, JPEG。 

Quick Sequence Diagram Editor会自动布局生命线和消息，无需在画布上拖拽任何对象。因此用户能够用花在一个复杂的UML工具上的时间的很小一段就可以创建一个漂亮的序列图。  

该工具的目标是以牺牲很小的弹性将你从WYSISYG(所见即所得)工具的无数愚蠢的工作中解放出来。目前它通过插入或者移除一行文字来插入或者移除对象将那些工具击败。