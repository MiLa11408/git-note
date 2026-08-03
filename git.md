# git-note

跟着廖雪峰学git，总的来说相当于跟着项目的思路来的   

## 创建版本库
1. `cd 文件目录` 到想要去的目录
2. `git init` 就把仓库建立好了
3. 随便写一个什么东西建立一个文件
4. `git add` 把东西放在暂存区
5. `git commit -m"注释"` 这样就是正式放进仓库里面了<br>
> `add`还有`commit`是可以一次性提交多个文件的<br>
> 找文件可以用到 ls 和dir


## 时光机穿梭
要我说应该叫时间管理局比较合适
1. 时空监控系统 `git status` 可以监控整个仓库的状态看出来哪些提交，哪些暂存什么的
> Changes not staged for commit 已修改未进入暂存区<br>
> Changes to be committed 暂存但是没进仓库

2. 差异检测系统 `git diff` 
> 没commit就是和暂存区的比较，不然就是和仓库里面的比较<br>
> 怎么可能就结束了<br>
> 1.git diff --staged 暂存区和最新commit比较<br>
> 2. git diff HEAD 工作区和上次commit比较<br>
> 3. git diff "一个节点" "另一个节点"比较两个节点[^1]的不同<br>    

[^1]: 把仓库提交记录抽象成节点，节点就代表了提交一次的记录

3. 版本回退（这不是我们jojo的败者食尘吗）
你在用git 但是做错事了，你~~无耻的~~使用了sl大法
> 1.用 `git log` 可以看出来历史记录，总要找到对的时间穿越吧，不然不就超时空辉夜姬了。可以找到正确的哈希值或者版本相对位置
>> 嫌弃不好看就用plus版本 `git log --pretty=oneline`<br>

>2.输的吃土 `git reset --hard HEAD^` [^2]    <br>
>> 其实想回退到哪里都可以把<br>
>>回去错了可以到`git reflog`里面找哈希值<br>

[^2]: HEAD节点，顾名思义头结点，固定指向最新一次提交的节点

4. 撤销修改 (这个是真的sl大法来的)
>`git checkout -- 文件名`把文件在工作区的修改全部撤销。回退到版本库或者暂存区的状态。不加--会变成切换分支的指令<br>
> `git reset HEAD 文件`可以撤销暂存区放回去工作区<br>

5. 删除文件 (不是我喜欢的修改直接丢掉)
>`git rm`直接把文件删除掉，删除的是文件不是节点，还是可以回退到上个节点的，直接`git checkout -- 文件`就好了，毕竟上一个版本库里面还有<br>

## 远程仓库
1. 推过去
> 关联远程库` git remote add origin git@github.com:仓库地址.git`<br>
> 正式推送`git push -u origin 分支`[^3]  <br>
>删除远程库的关联 `git remote rm origin`

2. 拉过来
> `git clone git@github,com:路径.git`(git clone然后直接去右上角code找就好了)
[^3]: 这里的-u是追踪分支的作用，第一次使用之后后面就可以直接push pull了<br>

##分支管理
玩rts的都知道多线作战的重要性，脖子右拧，多分支最后合并，所以很明显这里是重中之重<br>
1. 创建分支<br>
多线作战总的有多线吧<br>
> `git checkout -b dev` 创建分支并且切换二合一的操作不过我估计我记不住，不过我会拆开的操作<br>
>git branch 查看分支当前分支会有*<br>
2. 合并分支<br>
多线作战最后总要会师吧
> `git mmerge 分支`把一个分支合并到当前分支下面(不用担心冲突会问你的)

3. 解决分支冲突<br>
不想写这一块，没什么好写的，就是告诉你有冲突去解决

4. 管理分支<br>





