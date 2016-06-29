#### 必备官方（Git Bash）语言整理

本章整理了一些除了前面几章介绍过的Git Bash命令以外常用的命令，以供新手们进一步探索。希望大家能**入乡随俗、积极探索、合理组合**。

* **git pull**：把更新拉进你的Git Bash

  之所以再次强调这个指令，是因为在开始每次的Git Bash操作之前，我们都需要更新新的信息。因为GitHub是一个合作性质的平台，很多人为了一个项目进行不同的分工，我们无法预见谁又在什么时候有了新的贡献，为了保证及时地接收信息，建议在开始新工作前进行这一操作。
  
  同时我们要注意在什么位置运用`git pull`，感受下下图：
  
  ![gitpull](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/gitpull.png)
  
* **ls**：查看目录中内容

  ![ls](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/ls.png)
  
* **clear**：如果嫌前面的内容太冗长，你可以用该指令清空页面

* **cd ..**：退出当前文件夹（联系`cd`）

  ![cd..](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/cd1.png)

* **mkdir FolderName**：新建文件夹

* **rmdir FolderName**：删除文件夹

* **touch FileName**：新建文件

* **rm FileName**：删除文件

  ![exercise](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/exercise.png)

* **echo New line of text in the new file >> FileName**：新建一个文件里面包含内容：New line of text in the new file

  ![echo](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echo.png)
  
  ![echoresult](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echoresult.png)
  
* **echo Add this line to the file >> FileName**：文件夹中加一句内容：Add this line to the file
  
  ![echo1](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echo1.png)
  
  ![echoresult1](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echoresult1.png)
  
* **echo Replace everthing in the file with this line > FileName**： 删除这个文件中所有内容，添加新内容：Replace everything in the file with this line 

  ![echo2](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echo2.png)
  
  ![echoresult2](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/echoresult2.png)
  
* **rm -rf FolderName**：删除文件夹及文件夹中的所有内容

  ![rf](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/rf.png)

* **rm -rfv FolderName**：删除文件夹及文件夹中所有内容，并显示结果

  ![rfv](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/rfv.png)
  
  顺便讲一个关于`rm -rf`的段子：
  
  ![段子](https://com.tritry.net/public/VeroniqueSoleil/2016/04/12/段子.png)

* **git push**：将你在Git Bash上做好的文件等加到GitHub上（和`git pull`一样，再次强调）
  
**练习**：结合这几章的内容，用Git Bash在GitHub上建立一个带内容的文件夹