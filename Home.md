Welcome to the gendloopBucket wiki!

## 一. 安装 Scoop

```powershell
# 设置安装位置
$env:SCOOP='E:\UserApps' 
[Environment]::SetEnvironmentVariable('SCOOP', $env:SCOOP, 'User')

# 安装 scoop
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
iwr -useb get.scoop.sh | iex

# 添加排除路径
Start-Process powershell.exe -Verb RunAs -ArgumentList "-Command", `
"Add-MpPreference -ExclusionPath `"$($env:programdata)\Scoop`", `"$($env:SCOOP)`""

# 设置代理
scoop config proxy 127.0.0.1:10809

# 安装基本软件
scoop install gendloopBucket/7zip
scoop install main/aria2
scoop install main/git
scoop install extras/windowsdesktop-runtime@6.0.15
scoop install extras/v2rayn

```

## 二. 添加 Buckets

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

## 三. 安装 Apps

### gendloopBucket

```powershell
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

```

### extras

```powershell
scoop install extras/everything
scoop install extras/fastcopy
scoop install extras/imageglass
scoop install extras/listary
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
scoop install extras/wpsoffice
scoop install extras/shadowsocks
scoop install extras/spacesniffer
scoop install extras/musescore
scoop install extras/cloudcompare
scoop install extras/putty

```

### games

```powershell

```

### java

```powershell
scoop install java/openjdk11
scoop install java/oraclejre8

```

### main

```powershell
scoop install main/aliyun
scoop install main/aria2
scoop install main/cmake
scoop install main/cygwin
scoop install main/dark
scoop install main/innounp
scoop install main/mysql
scoop install main/nodejs
scoop install main/perl
scoop install main/python
scoop install main/jenkins
scoop install main/docker
scoop install main/syncthing

```

### nerd-fonts

```powershell

```

### nirsoft

```powershell

```

### nonportable

```powershell
scoop install nonportable/notepadplusplus-np
scoop install nonportable/winrar-np

```

### php

```powershell

```

### versions

```powershell
scoop install versions/googlechrome-beta
scoop install versions/snipaste-beta

```

## 四. 安装 Installers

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
