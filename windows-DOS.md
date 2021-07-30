```
get-process -id <process_id>

wmic process where caption="node.exe" get processid,commandline # 根据进程名查看

wmic process where ProcessId="58048" get processid,commandline # 根据进程号

get-wmiobject win32_process -filter "name = 'node.exe'" | select-object commandline

taskkill /F /PID <pid> # 根据pid来kill进程

taskkill /F /IM <process_name> # 通过name来kill进程

get-wmiobject -query "select processid from win32_process where commandline like '%appium%'"
 
get-wmiobject win32_process -filter "commandline like '%appium%'" | select-object processname,processid,commandline
```