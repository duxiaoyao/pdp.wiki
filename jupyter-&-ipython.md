Jupyter notebook 是一个很强大的交互式和展示数据科学项目的工具，它可以作为一个开发文档，包含代码、解释说明文字、代码运行结果、数学公式等等，功能非常强大，也是现在非常流行的工具。

## ipython
terminal ipython, ipython kernel  

## jupyter
start: jupyter notebook  
notebook: kernel, cell  

### cell
code cell: 左侧会有一个标签 In [1] ，这里的数字表示该代码块运行的次序，即在该 notebook 中，如果没有执行，显示的是 In [ ]  
markdown cell: 左侧没有标签 In [ ]  
对于一个单元，如果正在编辑，其边界框显示的是绿色，而运行时候则显示蓝色。这里展示的就是两种模式，即绿色表示编辑模式，蓝色表示命令模式。  
Markdown 的使用方法可以参考其发明者 John Gruber 的官方教程：https://daringfireball.net/projects/markdown/syntax  

### 快捷键
可以通过菜单中的 Help->Keyboard Shortcuts 查看，也可以直接用快捷键 Ctrl+Shift+P 查看。  
编辑模式和命令模式可以通过 Esc 和 Enter 进行转换，一般是按 Esc 进入命令模式，Enter 进入编辑模式。  
Ctrl + Enter: run the cell, Shift + Enter: run the cell and insert a new cell below  
Ctrl + Shift + -, in edit mode, will split the active cell at the cursor.  
You can also click and Shift + Click in the margin to the left of your cells to select them.  

在命令模式下：
* 在 cell 之间上下浏览采用上下箭头，或者 Up 和 Down 键
* A 表示在当前 cell 上方插入一个新的 cell ，而 B 则是下方插入新的cell
* M 表示变为 Markdown cell ，而 Y 是表示变为 code cell
* 连续按两次 D 是删除当前 cell
* Z 是撤销操作
* Shift 加上 Up 或者 Down 可以一次选择多个 cells ，接着采用 Shift + M 可以合并多个 cells  

## 更多
查看 下面的参考文章

## References
1. [Jupyter Notebook for Beginners: A Tutorial](https://www.dataquest.io/blog/jupyter-notebook-tutorial/)  
1. [Advanced Jupyter Notebook Tutorial](https://www.dataquest.io/blog/advanced-jupyter-notebooks-tutorial/)  
1. [28 Jupyter Notebook Tips, Tricks, and Shortcuts for Data Science](https://www.dataquest.io/blog/jupyter-notebook-tips-tricks-shortcuts/)  