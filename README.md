# MySQLDBCHECK
## 1. 安装依赖
```bash
# 安装Python3pip
yum install -y python3-pip

# 安装Python依赖库
pip3 install pyinstaller
pip3 install pymysql paramiko openpyxl docxtpl python-docx pandas psutil==5.9.0
```

## 2. 执行脚本
```bash
python3 main.py
```


## 3. 打包命令
```bash
pyinstaller --onefile --name mysql_inspector \
    --hidden-import pymysql \
    --hidden-import docx \
    --hidden-import docxtpl \
    --hidden-import paramiko \
    --hidden-import psutil \
    --hidden-import openpyxl \
    main.py
```
## 4. 打包后执行
在dist目录下
```bash
[root@localhost dist]# ./mysql_inspector
```
<img width="572" height="359" alt="image" src="https://github.com/user-attachments/assets/26cb12e8-d943-4a34-a912-db688c026c7c" />
