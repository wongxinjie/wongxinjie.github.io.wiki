* 升级python3.4 ==> python3.5
```
sudo add-apt-repository ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install python3.5
sudo rm /usr/bin/python3
sudo ln -s /usr/bin/python3.5  /usr/bin/python3
```