# git-note

跟着廖雪峰学 git，总的来说相当于跟着项目的思路来的

## 创建版本库

1. `cd 文件目录` 到想要去的目录
2. `git init` 就把仓库建立好了
3. 随便写一个什么东西建立一个文件
4. `git add` 把东西放在暂存区
5. `git commit -m"注释"` 这样就是正式放进仓库里面了

> `add` 还有 `commit` 是可以一次性提交多个文件的  
> 找文件可以用到 ls 和 dir


## 时光机穿梭

要我说应该叫时间管理局比较合适

### 1. 时空监控系统 `git status`

可以监控整个仓库的状态看出来哪些提交，哪些暂存什么的

> Changes not staged for commit：已修改未进入暂存区  
> Changes to be committed：暂存但是没进仓库

### 2. 差异检测系统 `git diff`

没 commit 就是和暂存区的比较，不然就是和仓库里面的比较

> 怎么可能就结束了  
> 1. `git diff --staged` 暂存区和最新 commit 比较  
> 2. `git diff HEAD` 工作区和上次 commit 比较  
> 3. `git diff "一个节点" "另一个节点"` 比较两个节点[^1]的不同

[^1]: 把仓库提交记录抽象成节点，节点就代表了提交一次的记录

### 3. 版本回退（这不是我们 jojo 的败者食尘吗）

你在用 git 但是做错事了，你~~无耻的~~使用了 sl 大法

> 1. 用 `git log` 可以看出来历史记录，总要找到对的时间穿越吧，不然不就超时空辉夜姬了。可以找到正确的哈希值或者版本相对位置
>> 嫌弃不好看就用 plus 版本 `git log --pretty=oneline`
>
> 2. 输的吃土 `git reset --hard HEAD^`[^2]
>> 其实想回退到哪里都可以把  
>> 回去错了可以到 `git reflog` 里面找哈希值

[^2]: HEAD 节点，顾名思义头结点，固定指向最新一次提交的节点

### 4. 撤销修改（这个是真的 sl 大法来的）

> `git checkout -- 文件名` 把文件在工作区的修改全部撤销。回退到版本库或者暂存区的状态。不加 `--` 会变成切换分支的指令  
> `git reset HEAD 文件` 可以撤销暂存区放回去工作区

### 5. 删除文件（不是我喜欢的修改直接丢掉）

> `git rm` 直接把文件删除掉，删除的是文件不是节点，还是可以回退到上个节点的，直接 `git checkout -- 文件` 就好了，毕竟上一个版本库里面还有

## 远程仓库

### 1. 推过去

> 关联远程库 `git remote add origin git@github.com:仓库地址.git`  
> 正式推送 `git push -u origin 分支`[^3]  
> 删除远程库的关联 `git remote rm origin`

### 2. 拉过来

> `git clone git@github.com:路径.git`（git clone 然后直接去右上角 code 找就好了）

[^3]: 这里的 `-u` 是追踪分支的作用，第一次使用之后后面就可以直接 push pull 了

## 分支管理

玩 rts 的都知道多线作战的重要性，脖子右拧，多分支最后合并，所以很明显这里是重中之重

### 1. 创建分支

多线作战总的有多线吧

> `git checkout -b dev` 创建分支并且切换二合一的操作不过我估计我记不住，不过我会拆开的操作  
> `git branch` 查看分支，当前分支会有 *

### 2. 合并分支

多线作战最后总要会师吧

> `git merge 分支` 把一个分支合并到当前分支下面（不用担心冲突会问你的）

### 3. 解决分支冲突

不想写这一块，没什么好写的，就是告诉你有冲突去解决

### 4. 管理分支

**--no-ff**

`git merge --no-ff -m "" dev` 禁用 Fast forward 会让提交历史呈现网状结构（main 指针不会转移到 dev 分支）

不加就会让最后的提交记录变成线性结构（直接把 main 分支指针转移到 dev）

### 5. bug 分支

这一章是 stash 操作指南

`git stash` 就是临时保存，把你手上在干的事情放进小黑屋里面，然后返回上一次提交，然后会可以该干嘛干嘛了，就是没地方放找个地方放一下而已

`git stash pop` 就放出来了复制过来当作当前分支，适合修完 bug 把正确代码拖去现在的分支

### 6. Feature 分支

`git branch -D feature-vulcan` 就是删除强行删除一个分支

花了一页也就介绍了这个

### 7. 多人协作

就是介绍了怎么拉怎么推

> 第一次推要 `git push -u origin dev`，`-u` 是为了绑定仓库  
> 推不上去可能需要先 pull 一遍  
> `git switch -c dev origin/dev` 别人创建分支可以关联一下，不然不知道放在那个分支  
> `git fetch` 只远程下载不合并

### 8. rebase

> `rebase -i` 自己整理提交记录  
> `rebase` 把提交放在新基础上面让历史变成直线

## 标签

应该是最后一个了吧

### 1. 创建标签

在需要打标签的分支运行 `git tag <name>` 就好了

或者 `git tag 标签名 版本序号` 就好了

还可以打带说明的 tag：`git tag -a <name> -m "<explain>" 序列` 可以用 `git show <tagname>` 看见

### 2. 操作标签

本地标签打错了 `git tag -d name` 就好了

`git push origin <tagname>` 可以上传标签

还可以一次性全部上传 `git push origin --tags`

推送了还要删除要先本地删除然后 `git push origin :refs/tags/<tagname>`

## gitignore

很多不需要交的文件可以忽略掉

在仓库根目录可以对整个仓库起作用，分支就只对某个目录起作用

排除所有 `.` 开头的隐藏文件：`.*`

排除所有 `.class` 文件：`*.class`

不排除 `.gitignore`：`!.gitignore`

---

任务内容算是到此结束了
