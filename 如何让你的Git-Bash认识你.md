#### 如何让你的Git Bash认识你

进行了之前简单的热身之后，现在的首要任务是让你的Git Bash知道主人是谁。因此，此时你要设置你的账户，于是你需要：

* 查看你的用户名和邮箱：
 
  ```
  $ cat ~/.gitconfig
  ```
  回车（enter）
  
  ![checkyourname](https://com.tritry.net/public/VeroniqueSoleil/2016/04/01/checkyourname.png)
  

* 设置你的用户名（你在GitHub上的用户名），把`YourName`替换成你自己的用户名：

  ```
  git config --global user.name "YourName"
  ```
  回车（enter）
  
* 设置你的邮箱（你在GitHub上的邮箱），把`YourEmail`替换成你自己的邮箱：

 ```
 git config --global user.email YourEmial
 ```
 回车（enter）


##### *注意：*

* *仔细核对你的用户名和邮箱，确保正确*

* *以上任何一个步骤都要注意空格和符号*