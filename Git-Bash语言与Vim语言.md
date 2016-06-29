#### Git Bash语言与Vim语言

[上一章](https://github.com/steam-maker/EHS-CN/wiki/vim)是一个将Git Bash与Vim结合在一起的综合应用，也许你们会有这样的困惑：**这两者的关系在哪里？什么时候运用Git Bash命令，什么时候又运用Vim命令？**

这里我想打一个不恰当、但又通俗易懂的比方：

为了做个合格而称职的主人，想要深入了解你的野生Git Bash，我们就得进入它们的世界，学习它们的语言。Git Bash命令行就像我们现在使用的**普通话**，是它们世界里的官方语言，主要在Git Bash主界面流通；相对来说Vim就像**方言**，想要深入了解一个地区只掌握官方语言是不够的，方言可以让你很快融入当地社会，自然而然会提升办事效率。因此，学习Git Bash命令行和Vim都是缺一不可的。

* **那么如何区分官方语言和方言呢？**Git Bash的世界和我们相比简单明了得多：

打开我们的Git Bash，你会看见：

![official language](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/official%20language.png)

这个`$`后面输入的就是官方语言，我们在[热身](https://github.com/steam-maker/EHS-CN/wiki/%E7%83%AD%E8%BA%AB)里已经接触到几条了。

而方言我们在[上一章](https://github.com/steam-maker/EHS-CN/wiki/vim)中接触到了`:q`，`:w`，`:wq`和`i`。从中我们可以大概总结出方言的特性：**带：的字母抑或纯字母**。

* **何时用官方语言，何时用方言？**

语言的使用需要讲究场合，现实生活中如此，Git Bash的世界里亦复如是。官方语言，顾名思义，Git Bash命令行需要在让Git Bash执行命令的时候使用（就是你们打开Git Bash时看见的主页面）。

而何时使用方言，我需要向你们介绍一个新的Git Bash命令行：

```
vi
```
![vi](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/vi.png)

按下回车以后我们可以看见一个新的页面：

![vim](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/vim.png)

这个页面就是需要使用方言的地方。（`vi`这个指令大家可以联系一下[Vim与Vi](https://github.com/steam-maker/EHS-CN/wiki/vim)）

进入这个页面以后，我们可以温习一下[上一章](https://github.com/steam-maker/EHS-CN/wiki/vim)中介绍过的方言：

打下`i`，你会看见：

![i](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/i.png)

此时你可以任意输入一些语句。

想要结束输入你可以按一下`esc`键退出输入。

想要退出这个界面你需要打下`:q`：

![q](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/q.png)

然后你会发现你又回到了Git Bash主页面：

![afterq](https://com.tritry.net/public/VeroniqueSoleil/2016/04/08/afterq.png)

最后让我们来温习一句官方语言：`exit`，Git Bash世界的初探就可以告一段落了。