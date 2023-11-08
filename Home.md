汇总个人需要用到的 windows下的 免费|破解 软件, 有条件请支持正版. 
> 以下所有命令在 powershell 下执行

## 一. 设置代理 (没有可跳过)

1. 方式一: 使用v2rayN
    1. 下载 [v2rayN](https://github.com/gendloop/v2rayN), 打开 v2rayN.exe
    2. ~~下载 scoop 后设置 `scoop config proxy localhost:10809`~~ 
  
2. 方式二: 使用其他代理
    1. win10|win11: win => 设置 => 网络和 Internet => 代理 => 手动设置代理 => `<ip>:<port>`  => 保存
    2. ~~下载 scoop 后设置 `scoop config proxy <ip>:<port>`~~ 

## 二. 安装 Scoop

```powershell
# 设置安装位置
$env:SCOOP='E:\UserApps' 
[Environment]::SetEnvironmentVariable('SCOOP', $env:SCOOP, 'User')

# 安装 scoop
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
(iwr -useb get.scoop.sh | iex) -or (iwr -useb get.scoop.sh -outfile 'install.ps1' .\install.ps1 -RunAsAdmin)

# 添加排除路径
Start-Process powershell.exe -Verb RunAs -ArgumentList "-Command", `
"Add-MpPreference -ExclusionPath `"$($env:programdata)\Scoop`", `"$($env:SCOOP)`""

# 安装基本软件
scoop install main/7zip
scoop install main/git
scoop install main/sudo
scoop install main/aria2

# 设置aria2
scoop config aria2-enabled true
scoop config aria2-split 32
scoop config aria2-max-connection-per-server 16
scoop config aria2-min-split-size 4M

# 或报错取消aria2
# scoop config aria2-enabled false

```

## 三. 添加 Buckets

```powershell
scoop bucket add gendloopBucket https://github.com/gendloop/gendloopBucket
scoop bucket add extras https://github.com/lukesampson/scoop-extras
scoop bucket add games https://github.com/Calinou/scoop-games
scoop bucket add java https://github.com/ScoopInstaller/Java
scoop bucket add main https://github.com/ScoopInstaller/Main
scoop bucket add nerd-fonts https://github.com/matthewjberger/scoop-nerd-fonts
scoop bucket add nirsoft https://github.com/kodybrown/scoop-nirsoft
scoop bucket add nonportable https://github.com/ScoopInstaller/Nonportable
scoop bucket add php https://github.com/ScoopInstaller/PHP
scoop bucket add versions https://github.com/ScoopInstaller/Versions

```

## 四. 安装 Apps

> 根据个人需要安装

### gendloopBucket

```powershell
# gendloopBucket
scoop uninstall 7zip
scoop install gendloopBucket/7zip
scoop install gendloopBucket/v2rayN
scoop install gendloopBucket/fastgithub
scoop install gendloopBucket/geek
scoop install gendloopBucket/IObitUnlocker
scoop install gendloopBucket/KMS
scoop install gendloopBucket/NeatDM
scoop install gendloopBucket/steamcommunity
scoop install gendloopBucket/Typora
scoop install gendloopBucket/YuQue
scoop install gendloopBucket/ALiCloudDisk
scoop install gendloopBucket/EdgeGo
scoop install gendloopBucket/BeyondCompare
scoop install gendloopBucket/glink
scoop install gendloopBucket/Umi-OCR
scoop install gendloopBucket/sublime_text
scoop install gendloopBucket/ListaryPro

```

### extras

```powershell
# extras
scoop install extras/everything
scoop install extras/fastcopy
scoop install extras/imageglass
# scoop install extras/listary
scoop install extras/motrix
scoop install extras/ndm
scoop install extras/nsis
scoop install extras/qt-creator
scoop install extras/quicklook
scoop install extras/scoop-completion
scoop install extras/screentogif
scoop install extras/sharex
scoop install extras/switchhosts
scoop install extras/vscode
scoop install extras/wechat
# scoop install extras/wpsoffice
scoop install extras/shadowsocks
scoop install extras/spacesniffer
scoop install extras/musescore
scoop install extras/cloudcompare
scoop install extras/putty
scoop install extras/draw.io
scoop install extras/digikam
scoop install extras/deskpins
scoop install extras/rufus
scoop install extras/openshot
scoop install extras/blender
scoop install extras/inkscape
scoop install extras/rustdesk
scoop install extras/keepass
scoop install extras/keepass-plugin-keetraytotp
scoop install extras/keepass-plugin-keepasshttp
scoop install extras/keepass-plugin-webautotype


```

### games

```powershell
# games

```

### java

```powershell
# java
scoop install java/oraclejre8
scoop install java/openjdk11

```

### main

```powershell
# main
scoop install main/aliyun
scoop install main/aria2
scoop install main/cmake
scoop install main/cygwin
scoop install main/dark
scoop install main/innounp
scoop install main/mysql
scoop install main/nodejs
scoop install main/perl@5.32.1.1
scoop install main/python
scoop install main/jenkins
scoop install main/docker
scoop install main/syncthing
scoop install main/tesseract
sudo scoop install tesseract-languages
scoop reset tesseract-languages
scoop install main/ffmpeg
scoop install main/doxygen

```

### nerd-fonts

```powershell
# nerd-fonts

```

### nirsoft

```powershell
# nirsoft

```

### nonportable

```powershell 
# nonportable
sudo scoop install nonportable/notepadplusplus-np
sudo scoop install nonportable/winrar-np

```

### php

```powershell
# php

```

### versions

```powershell
# versions
scoop install versions/googlechrome-beta
scoop install versions/snipaste-beta

```

## 五. 安装 Installers

> 根据个人需要安装

```powershell
scoop install gendloopBucket/sogouwubi

```
```powershell
scoop install gendloopBucket/chatbox

```
```powershell
scoop install gendloopBucket/VS_2017_Community

```
```powershell
scoop install gendloopBucket/synergy

```
```powershell
scoop install gendloopBucket/PotPlayer

```
```powershell
scoop install gendloopBucket/Quicker

```
```powershell
scoop install gendloopBucket/TencentMeeting

```
```powershell
scoop install gendloopBucket/AnLink

```
```powershell
scoop install gendloopBucket/Xshell

```
```powershell
scoop install gendloopBucket/DingTalk

```
```powershell
scoop install gendloopBucket/FileConverter

```
```powershell
scoop install gendloopBucket/WeGame

```
```powershell
scoop install gendloopBucket/HuoRong

```
```powershell
scoop install gendloopBucket/LeidianSimulator

```
```powershell
scoop install gendloopBucket/Sun

```
```powershell
scoop install gendloopBucket/BaiduNetDisk

```
```powershell
scoop install gendloopBucket/wps

```

## 六. 其他

> 配置等

```powershell
# vscode
reg import "E:\UserApps\apps\vscode\current\install-context.reg"
reg import "E:\UserApps\apps\vscode\current\install-associations.reg"

# git
reg import "E:\UserApps\apps\git\current\install-context.reg"
reg import "E:\UserApps\apps\git\current\install-file-associations.reg"
git config --global user.name gendloop # change to yours
git config --global user.email gendloop@163.com # change to yours
git config --global http.sslVerify false
git config --global http.https://github.com.proxy localhost:10809 # change to yours
git config --global https.https://github.com.proxy localhost:10809 # change to yours
git config --global credential.helper manager
git config --global pull.rebase true

# scoop
scoop cache rm *


```