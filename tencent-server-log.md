source /etc/profile.d/rvm.sh


ssh 118.24.221.219
yum install gem

-git install 
yum -y install git

二、SSH-KEY生成步骤

    1、检查SSH keys是否存在

    //查看id_rsa.pub 或 id_dsa.pub是否存在
          ls -al ~/.ssh
        1
        2

    2、生成新的ssh key














source /etc/profile.d/rvm.sh

curl -sSL https://rvm.io/mpapis.asc | sudo gpg --import -

gem

gem update --system

https://www.jianshu.com/p/5bb1e2ea4374

    ssh-keygen -t rsa
        1

        连续三次回车,即在本地生成了公钥和私钥,不设置密码,生成的公钥私钥在~/.ssh目录下，id_rsa是私钥，d_rsa.pub是公钥

    3、检查是否成功

    //查看id_rsa.pub 或 id_dsa.pub是否存在
    ls -al ~/.ssh
--------------------- 
作者：颜敏 
来源：CSDN 
原文：https://blog.csdn.net/lcyaiym/article/details/76696039?utm_source=copy 
版权声明：本文为博主原创文章，转载请附上博文链接！


RubyGems installed the following executables:
	/usr/bin/gem
	/usr/bin/bundle
RubyGems installed the following executables:
	/usr/bin/gem
	/usr/bin/bundle

Ruby Interactive (ri) documentation was installed. ri is kind of like man 
pages for Ruby libraries. You may access it like this:
  ri Classname
  ri Classname.class_method
  ri Classname#instance_method
If you do not wish to install this documentation in the future, use the
--no-document flag, or set it as the default in your ~/.gemrc file. See
'gem help env' for details.

RubyGems system software updated

Ruby Interactive (ri) documentation was installed. ri is kind of like man 
pages for Ruby libraries. You may access it like this:
  ri Classname
  ri Classname.class_method
  ri Classname#instance_method
If you do not wish to install this documentation in the future, use the
--no-document flag, or set it as the default in your ~/.gemrc file. See
'gem help env' for details.

RubyGems system software updated



bundle install
