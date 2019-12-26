HDFSとYARNはClouderaのCDHを利用してインストールする。  
注:参考URL https://docs.cloudera.com/documentation/enterprise/6/6.3/topics/configure_cm_repo.html#cm_repo
1. Cloudera-managerのリポジトリを追加  
/etc/yum.repos.d/cloudera-manager  
$ sudo wget https://archive.cloudera.com/cm6/6.3.1/redhat7/yum/cloudera-manager.repo -P /etc/yum.repos.d/    
$ sudo rpm --import https://archive.cloudera.com/cm6/6.3.0/redhat7/yum/RPM-GPG-KEY-cloudera  

2. Cloudera-cdh6のリポジトリを追加  
/etc/yum.repos.d/cloudera-cdh6  
[cloudera-cdh6]  
name=Cloudera's Distribution for Hadoop  
baseurl=https://archive.cloudera.com/cdh6/6.3.2/redhat7/yum/  
gpgkey = https://archive.cloudera.com/cdh6/6.3.2/redhat7/yum/RPM-GPG-KEY-cloudera  
gpgcheck = 1  

3. cloudera-managerのインストール　　
$ sudo yum install cloudera-manager-daemons cloudera-manager-agent cloudera-manager-server

* cloudera-manager-agent.x86_64 0:6.3.1-1466458.el7
* cloudera-manager-daemons.x86_64 0:6.3.1-1466458.el7     
* cloudera-manager-server.x86_64 0:6.3.1-1466458.el7