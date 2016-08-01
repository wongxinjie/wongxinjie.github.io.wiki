#### 升级python3.4 ==> python3.5
```
sudo add-apt-repository ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install python3.5
sudo rm /usr/bin/python3
sudo ln -s /usr/bin/python3.5  /usr/bin/python3
```
#### 机器集群存在的坑
1. 时间同步, CST/HKT等等, ntpdate asia.pool.ntp.org

##### dpkg安装提示缺少依赖
sudo apt-get -f install

#### Diff file one from another
join -v 1 file1 file2 > file3