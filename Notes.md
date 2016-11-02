##用Git将本地代码上传至Github

#####首次上传
1.建立git仓库 
cd到你的本地项目根目录下（或者直接找到根目录，右击Git Bash here），执行git命令

`git init`

2.将项目的所有文件添加到仓库中

`git add .`
如果想添加某个特定的文件，只需把.换成特定的文件名即可，如

`git add New.java`

3.将add的文件commit到仓库

`git commit -m "注释" `

4.去github上创建自己的Repository，拿到创建的仓库的https地址

5.将本地的仓库关联到github上

`git remote add origin https://github.com/你的仓库地址url`

这一步可能会出现一个错误
> fatal: remote origin already exists.

解决方法是先执行下面这条命令

`git remote rm origin`

再执行

`git remote add origin https://github.com/你的仓库地址url`

6.上传github之前，要先pull一下，执行如下命令：

`git pull origin master`

7.上传代码到github远程仓库

`git push -u origin master`

执行完后，如果没有异常，等待执行完就上传成功了，中间可能会让你输入Username和Password，你只要输入github的账号和密码就行了

####更新代码
1.cd到你的本地项目根目录下（或者直接找到根目录，右击Git Bash here）

2.添加项目的所有文件

`git add .`

3.检测文件改动并提交改动注释

`git commit -m "commits"`

4.上传代码到github远程仓库

`git push -u origin master`
