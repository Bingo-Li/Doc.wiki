* site.py 设置安装路径

Linux 修改源
```
cd ~/.pip   # 运行此命令切换目录
mkdir ~/.pip
cd ~/.pip
touch pip.conf #创建文件
sudo vi ~/.pip/pip.conf

[global] 
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
[install]
trusted-host = https://pypi.tuna.tsinghua.edu.cn  # trusted-host 此参数是为了避免麻烦，否则使用的时候可能会提示不受信任
```

Windows修改源
* 新建 pip 配置文件夹，直接在user用户目录中创建一个名为 pip 的文件夹( 即%HOMEPATH%\pip)
* 增加文件pip.ini
```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
[install]
trusted-host = https://pypi.tuna.tsinghua.edu.cn  # trusted-host 此参数是为了避免麻烦，否则使用的时候可能会提示不受信任
```

setup.py 安装

打开cmd

到达安装目录

python setup.py build

python setup.py install

或者：

打开cmd

到达安装目录

pip install .

pycharm 破解： ide-eval-resetter



