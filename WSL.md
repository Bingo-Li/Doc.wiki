WSL：

WSL，然后wsl.exe就无法正常启动了，打开之后窗口一闪而过

解决方法

#打开powershell用命令查看目前wsl的默认distribution

wsl -l -v

#设置一下默认distribution就行了 

wsl --setdefault Ubuntu-20.04
