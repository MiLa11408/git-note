# git-note

跟着廖雪峰学git，总的来说相当于跟着项目的思路来的   

## 创建版本库
1. `cd 文件目录` 到想要去的目录
2. `git init` 就把仓库建立好了
3. 随便写一个什么东西建立一个文件
4. `git add` 把东西放在暂存区
5. `git commit -m"注释"` 这样就是正式放进仓库里面了<br>
> `add`还有`commit`是可以一次性提交多个文件的
> 找文件可以用到 is 和dir


## 时光机穿梭
要我说应该叫时间管理局比较合适
1. 时空监控系统 `git status` 可以监控整个仓库的状态看出来哪些提交，哪些暂存什么的
> Changes not staged for commit 已修改未进入暂存区
> Changes to be committed 暂存但是没进仓库

2. 差异检测系统 `git diff` 
> 没commit就是和暂存区的比较，不然就是和仓库里面的比较
> 怎么可能就结束了
> 1.git diff --stage 暂存区和最新commit比较
> 2. git diff HEAD 工作区和上次commit比较
> 3. git diff "一个节点" "另一个节点"比较两个节点[^1]的不同    

[^1]: 把仓库提交记录抽象成节点，节点就代表了提交一次的记录

3. 败者食尘（版本回退）
你在用git 但是做错事了，你~~无耻的~~使用了sl大法
1. 用 `git log` 可以看出来历史记录，总要找到对的时间穿越吧，不然不就超时空辉夜姬了。可以找到正确的哈希值或者版本相对位置
> 嫌弃不好看就用plus版本 `git log --pretty=oneline`
2. git reset --hard HEAD^ [^2]    

[^2]: HEAD节点，顾名思义头结点，固定指向最新一次提交的节点

3. 