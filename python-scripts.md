```
#删除特定的文件
import sys
import os
import shutil
import stat
import win32api, win32con

currDir = r'c:\temp'
#currDir = sys.path[0]

def removeFile(dir,folder,postfix):
    if os.path.isdir(dir):
        for file in os.listdir(dir):
            if file == folder:
                shutil.rmtree(dir+'/'+file, True)
                if os.path.exists(dir+'/'+file):
                    win32api.MessageBox(0,"{} folder still exists".format(file))  
     
            else:
                removeFile(dir+'/'+file,folder,postfix)   #递归处理
             

    else:
        if os.path.splitext(dir)[1] == postfix:
            os.remove(dir)
        else:
            if os.path.splitext(dir)[1] == ".prop":
                if not os.path.exists(os.path.splitext(dir)[0]+".svb"):
                    os.remove(dir)

# def removeReadOnly(func, path, _):
#     os.chmod(path, stat.S_IWRITE)
#     func(path)

if __name__ == "__main__":
    os.chmod(currDir,stat.S_IWRITE)

    fileTypeList = [".bak",".lck"]  #.png
    folderList = ["GPUCache","OldVersions"]
    for fileType in fileTypeList:
        for folderName in folderList:
            removeFile(currDir, folderName, fileType)
```

```
#遍历文件替换文件中的字符串
import sys
import os
import shutil
import stat
import re


currDir = r'Q:\transcripts\UIAutomation'
#currDir = sys.path[0]

pat = r"Common_Routines.getListItem(BaseUI.getBrowserList,"
   
def ReplaceFile(dir):
    if os.path.isdir(dir):
        for file in os.listdir(dir):
            filePath = dir + '\\' + file
            if not os.path.isdir(filePath):
                # print(file)
                # print(os.path.splitext(file)[1])
                if os.path.splitext(file)[1] == ".svb":
                    if ("TC" in file):                        
                        file_change = os.path.splitext(file)[0]
                        file_change_path = dir + '\\' + file_change + ".txt"

                        with open(filePath, 'r') as scriptFile:
                            try:
                                with open(file_change_path, 'a+') as newScriptFile:
                                    for line in scriptFile.readlines():
                                        if pat in line:
                                            strNum = re.search('([0-9]{1,2})', line).group()
                                            # oldText = pat + strNum
                                            strNumInt = int(strNum)
                                            if strNumInt > 1:
                                                replaceNumInt = strNumInt + 1
                                                replaceNum =str(replaceNumInt)
                                                newScriptFile.writelines(re.sub(strNum,replaceNum,line,count=1))
                                            else:
                                                print("Index less than 2: " + filePath)
                                                newScriptFile.writelines(line)
                                        else:
                                            newScriptFile.writelines(line)
                            except:
                                    print("encode error: " + filePath)                 
                        os.remove(filePath)
                        os.rename(file_change_path,filePath)
                            
                            
                        
                        # file_change_path.encode(encoding='utf-8', errors='strict')
                                        # line.replace(strNum,replaceNum)
                             
            else:
                ReplaceFile(dir + '/'+ file)
            


if __name__ == "__main__":
    os.chmod(currDir,stat.S_IWRITE)
    ReplaceFile(currDir)
```


```
#统计一个project下的测试文件
import sys, os

matches = []
ProjectList = []
path = r"Q:\transcripts\UIAutomation"

def lister(rootpath):
    for ChildPath in os.listdir(rootpath):
            if "TestProject" in ChildPath:
                ProjectList.append(ChildPath)

    for projectName in ProjectList:
        TempList1 = []
        TempList2 = []
        with open(r"c:\Temp\Count.txt", 'a+') as CountFile:
            CountFile.write(projectName + '\n')

            for (dirname, dirshere, fileshere) in os.walk(path + "\\" + projectName):
                for filename in fileshere:
                    if filename.endswith('.prop'):
                        if "STC" in filename:
                            TempList1.append(filename)

                        if "RTC" in filename:
                            TempList2.append(filename)

                #with open(r"Q:\transcripts\UIAutomation\Count.txt", 'a+') as CountFile:
            TempList1Len = str(len(TempList1))
            CountFile.write(TempList1Len + "\n")
            CountFile.write(str(len(TempList2)) + "\n")

    # for name in matches:
    #     print(name)


if __name__ == "__main__":
    if os.path.exists(r"c:\Temp\Count.txt"):
        os.remove(r"c:\Temp\Count.txt")
    lister(path)
```

```
#遍历文件夹中的所有文件，寻找拥有特定字符串的文件
import os

path = r"C:\Program Files\Python39\Lib\site-packages\playwright"
needfindstr = "ms-playwright"


def findAllFile(base, findstr):
    for root, ds, fs in os.walk(base):
        for f in fs:
            dirf = os.path.join(root, f)
            try:
                f = open(dirf)
                file_content = f.read()
                if findstr in file_content:
                    yield dirf
                f.close()
            except:
                pass

def main():
    for i in findAllFile(path, needfindstr):
        print(i)


if __name__ == '__main__':
    main()

```

            


