git tag 0.0.1
git push origin 0.0.1

git pull --rebase origin stable
vim conflict.c
git add .
git rebase --continue

git 对比两个分支差异
1. 显示出branch1和branch2中差异的部分
git diff branch1 branch2 --stat

2. 显示指定文件的详细差异
git diff branch1 branch2 具体文件路径

3. 显示出所有有差异的文件的详细差异
git diff branch1 branch2

4. 查看branch1分支有，而branch2中没有的log
git log branch1 ^branch2

5. 查看branch2中比branch1中多提交了哪些内容
git log branch1..branch2
注意，列出来的是两个点后边（此处即dev）多提交的内容。

6. 不知道谁提交的多谁提交的少，单纯想知道有什么不一样
git log branch1...branch2

7. 在上述情况下，在显示出每个提交是在哪个分支上
git log -lefg-right branch1...branch2
注意 commit 后面的箭头，根据我们在 –left-right branch1…branch2 的顺序，左箭头 < 表示是 branch1 的，右箭头 > 表示是branch2的。

git merge --squash featuregit merge origin/featuregit commit -m "feature and stable merged"



配置不同的远端仓库https://www.pianshen.com/article/2710418276/
https://git-scm.com/docsgit revertgit log --statgit 删除本地提交
git reset --mixed [提交id]：此为默认方式，不带任何参数的git reset，即时这种方式，它回退到某个版本，只保留源码，回退commit和index信息
git reset --soft [提交id]：回退到某个版本，只回退了commit的信息，不会恢复到index file一级。如果还要提交，直接commit即可
git reset --hard [提交id]：彻底回退到某个版本，本地的源码也会变为上一个版本的内容



git 删除分支

1 先切换到别的分支: git checkout dev_20180927

2 删除本地分支： git branch -d dev_20181018

3 如果删除不了可以强制删除，git branch -D dev_20181018

4 有必要的情况下，删除远程分支：git push origin --delete dev_20181018

5 在从公用的仓库fetch代码：git fetch origin dev20181018:dev_20181018

6 然后切换分支即可：git checkout dev_20181018



作者：追逐繁星D孩子
链接：https://www.jianshu.com/p/9fbe77ad1058
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

rebase 解决冲突
https://www.cnblogs.com/cyqx/p/11718257.html

对比两个分支差异
git diff A2SD-2072 A2SD-2072_merge --stat
对比两个分支文件差异
git diff A2SD-2072 A2SD-2072_merge boards/common4/examples/graphics/nemagfx_gauge/src/nemagfx_gauge.c

设置多个远程仓
https://blog.csdn.net/ly695908698/article/details/49006155

git fetch && git checkout stable_nemagfx_4layer

git reset --hard HEAD~1
git push -f origin OA4-37_nemagfx_tsc_fb:OA4-37_nemagfx_tsc_fb

git submodule update --init --recursive 

删除远程分支
git push origin --delete A2SD-1905

修改最后一次的提交
git commit --amend
git push --force-with-lease origin stable:stable

git add
git reset
git revert HEAD[commit ID]

git reflog                // 显示更多信息

// 不显示merge信息
git log --no-merges

假如要删除备注为add c.txt commit为0fb295fe0e0276f0c81df61c4fd853b7a000bb5c的这次提交

首先找到此次提交之前的一次提交的commit7753f40d892a8e0d14176a42f6e12ae0179a3210
执行如下命令
git rebase -i  7753f40
弹出如下界面(原图丢失，下图类似)

将0fb295f这一行前面的pick改为drop，然后按照提示保存退出
至此已经删除了指定的commit，可以使用git log查看下

// 查看文件修改历史
git log -- main.c

//git删除远程提交（确保还没其他人提交之前，进行强制回滚） //(数字代表回退几个版本) git reset --hard HEAD~2 //强制覆盖 git push -f

  511  git remote -v
  512  git remote remove origin
  513  git remote rename github origin


 500  git init --bare
  501  cd /cygdrive/r/lvgl/
  502  git init --bare
  503  ls
  504  cd /cygdrive/c/reyno/git/lvgl_dev/
  505  ls
  506  cd ambiqsuite/third_party/lvgl/
  507  cd lv_core/
  508  ls
  509  'git remote ambiq add R:\lvgl
  510  'git remote ambiq add R:\lvgl\
  511  git remote ambiq add R:\lvgl
  512  git remote add ambiq R:\lvgl
  513  git remote -v
  514  git status
  515  git push ambiq
  516  git remote -v
  517  git remote remove ambiq
  518  git remote add github https://github.com/ewarrior77/lv_gui.git
  519  git status
  520  git remote github push
  521  git push github master
  522  git push github master
  523  gitk
  524  git log
  525  history


git rebase
https://blog.csdn.net/nrsc272420199/article/details/85555911

gitk 安装
Run the Cygwin installer again (download the relevant setup-*.exe again if you need to).
At the package list, select to install "xinit" under the X11 category. Click next, accept all the dependencies, and install.
In the Windows Start menu, you should have a new group: Cygwin-X. From there, run XWin Server.
edit /etc/profile In your Cygwin shell, run export DISPLAY=:0.0.
修改启动目录
~/.bashrc 添加命令

origin 的一些理解
https://blog.csdn.net/niexia_/article/details/79422859

git 保存密码
https://blog.csdn.net/gao454917848/article/details/82977349
git config --global credential.helper store

git 丢弃未跟踪的本地修改
# 删除 untracked files
git clean -f
# 连 untracked 的目录也一起删掉
git clean -fd
# 连 gitignore 的untrack 文件/目录也一起删掉 （慎用，一般这个是用来删掉编译出来的 .o之类的文件用的）
git clean -xfd
# 在用上述 git clean 前，墙裂建议加上 -n 参数来先看看会删掉哪些文件，防止重要文件被误删
git clean -nxfd
git clean -nf
git clean -nfd

git pull origin master             // 恢复到最新版本
//忽略 windows linux 格式
vim /etc/bash.bashrc 
添加
git config --global core.autocrlf true

// git branch 的操作
1. git branch new              // 新建 new 分支
2. git checkout new           // 切换到 new 分支
3. git push origin new:new       // push 本地分支到远程分支
4. git push --set-upstream origin new
// 创建并切换分支
git checkout -b a2sd-1624

git rm JBJ/ -r

1.在~/下， touch创建文件 .git-credentials, 用vim编辑此文件，输入内容格式：

touch .git-credentials
vim .git-credentials
在里面按“i”然后输入： https://{username}:{password}@github.com 

https://reyno123456:Sandisk89!@github.com 

2. 在终端下执行

git config --global credential.helper store
3. 可以看到~/.gitconfig文件，会多了一项：

[credential]
helper = store
4.重启终端


git stash
git stash pop
git stash list
git stash apply stash@{0}
git push origin v0.2
git config --global color.ui true
删除分支
git reset --hard commit_id
git push origin develop --force

创建远程分支
git branch develop
git checkout develop
git push origin develop:develop

git remote rm origin
git remote add origin git@github.com:reyno123456/wireless_soc.git
git clone git@github.com:reyno123456/wireless_soc.git
git clone -b develop git@github.com:reyno123456/wireless_soc.git
git log --graph --pretty=oneline --abbrev-commit

查看分支：git branch
创建分支：git branch <name>
切换分支：git checkout <name>
创建+切换分支：git checkout -b <name>
合并某分支到当前分支：git merge <name>
删除分支：git branch -d <name>
git branch -d feature-vulcan // 删除未合并的分支
git push origin -d a2sd-1057-fb   // 删除远程分支

添加 .gitignore 文件
*.o
*.ao
*.a
*.bin
*.dis
*.elf
*.map
*.mif
*.depend
.nfs*
Output/
.APPLICATION_SCENARIO

// git 更换仓库
git clone -b develop git@github.com:reyno123456/wireless_soc.git
git remote set-url origin git@github.com:reyno123456/test.git
git remote rm origin
git remote add origin git@github.com:reyno123456/test.git

// git 查看远程提交历史
git fetch
git fetch origin
git log remotes/origin/master
// git 查看远程分支
git remote show origin
// 同步代码
git pull origin master

git rm -r --cached .
git add --all // 添加问价和目录
git config --global color.ui true // securecrt 终端显示颜色
git log origin/master
I]