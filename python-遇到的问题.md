1. locust装不上，使用 pip3 install -e git://github.com/locustio/locust.git@master#egg=locust
2. No module named 'win32api' 解决办法：pip install pypiwin32 还有问题，单独卸载安装pywin32
3. WARNING: Ignoring invalid distribution -ip (c:\python39\lib\site-packages)   对应目录下删除 ~ip 文件夹