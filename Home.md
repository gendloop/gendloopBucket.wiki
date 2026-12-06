汇总个人需要用到的 windows下的 开源|免费|破解 软件, 有条件请支持正版.
> 以下所有命令在 powershell 下执行<br/>
> Execute the following commands in PowerShell

## 一. Set Proxy

1. Install [v2rayN](https://github.com/gendloop/v2rayN), run *v2rayN.exe*

    Or install [ClashForWindows](https://github.com/gendloop/ClashForWindows), run *Clash For Windows.exe*.

2. Set scoop proxy

    ```powershell
    scoop config proxy localhost:10809  # Replace '10809' with your own port.
    ```

## 二. Install Scoop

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

# 设置 git
# scoop config gh_token <token>

# 或报错取消aria2
# scoop config aria2-enabled false

```

## 三. Add Buckets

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

## 四. Install Apps

> 根据个人需要安装 (建议逐行复制安装)<br/>
> Install according to personal needs (it is recommended to install line by line).

### gendloopBucket

[gendloopApps](https://github.com/gendloop/gendloopApps)

```powershell
scoop install gendloopBucket/ClashForWindows
scoop install gendloopBucket/ListaryPro
scoop install gendloopBucket/NeatDM
scoop install gendloopBucket/geek
scoop install gendloopBucket/EVCapture
scoop install gendloopBucket/DesktopCalendar
scoop install gendloopBucket/gInk
scoop install gendloopBucket/BeyondCompare
scoop install gendloopBucket/NutStore
scoop install gendloopBucket/FileConverter
scoop install gendloopBucket/DingTalk
scoop install gendloopBucket/AnLink
scoop install gendloopBucket/sublime_text
scoop install gendloopBucket/wps
scoop install gendloopBucket/HuoRong
scoop install gendloopBucket/FreeCAD
scoop install gendloopBucket/Sun
scoop install gendloopBucket/WeGame
scoop install gendloopBucket/Rime
scoop install gendloopBucket/ALiCloudDisk
scoop install gendloopBucket/Umi-OCR
scoop install gendloopBucket/PotPlayer
scoop install gendloopBucket/KeePass
scoop install gendloopBucket/keePass-plugins
scoop install gendloopBucket/keePass-languages
scoop install gendloopBucket/sogouwubi
scoop install gendloopBucket/LeidianSimulator
scoop install gendloopBucket/Typora
scoop install gendloopBucket/QuickLook
scoop install gendloopBucket/LANDropLatest
scoop install gendloopBucket/saladict-desktop

```

### extras

```powershell
# extras
scoop install extras/everything
scoop install extras/fastcopy
# scoop install extras/freecad => scoop install gendloopBucket/FreeCAD
scoop install extras/imageglass
# scoop install extras/listary => scoop install gendloopBucket/ListaryPro
scoop install extras/motrix
scoop install extras/ndm
scoop install extras/nsis
scoop install extras/qt-creator
# scoop install extras/quicklook => scoop install gendloopBucket/QuickLook
scoop install extras/scoop-completion
scoop install extras/screentogif
scoop install extras/sharex
scoop install extras/switchhosts
scoop install extras/vscode@v1.126.0
scoop install extras/wechat
# scoop install extras/wpsoffice => scoop install gendloopBucket/wps
scoop install extras/shadowsocks
# scoop install extras/v2rayn => scoop install gendloopBucket/v2rayN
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
# scoop install extras/keepass  => scoop install gendloopBucket/KeePass
# scoop install extras/keepass-plugin-keetraytotp
# scoop install extras/keepass-plugin-keepasshttp
# scoop install extras/keepass-plugin-webautotype => scoop install gendloopBucket/keepass-plugins
scoop install extras/obs-studio
scoop install extras/landrop
# scoop install extras/qtranslate => scoop install gendloopBucket/saladict-desktop
scoop install extras/dismplusplus
scoop install extras/hwinfo
# scoop install extras/deskreen
scoop install extras/copyq
scoop install extras/mobaxterm
# scoop install extras/musicplayer2@2.77.1 => scoop install gendloopBucket/MusicPlayer2
scoop install extras/calibre
scoop install extras/sweethome3d
scoop install extras/shotcut
scoop install extras/libreoffice
scoop install extras/ilspy
scoop install extras/libreoffice
scoop install extras/anydesk
scoop install extras/carnac
scoop install extras/clash-verge-rev
scoop install extras/cryptomator # need: sudo scoop install nonportable/winfsp-np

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
scoop install main/nodejs@22.19.0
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
scoop install main/jq
scoop install main/ruby
scoop install main/msys2
scoop install main/pandoc
scoop install main/dotnet-sdk
scoop install main/openssh
scoop install main/miktex
scoop install main/alist
scoop install main/qpdf
scoop install main/ollama
scoop install main/opencode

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
sudo scoop install nonportable/winfsp-np

```

### php

```powershell
# php

```

### versions

```powershell
# versions
scoop install versions/googlechrome-beta
# scoop install versions/snipaste-beta => scoop install gendloopBucket/snipaste

```

## 五. Config

### scoop

```bash
scoop config gh_token PUBLIC_ACCESS_TOKEN # change to yours
scoop cache rm *
```

### vscode

```bash
reg import "E:\UserApps\apps\vscode\current\install-context.reg"
reg import "E:\UserApps\apps\vscode\current\install-associations.reg"
```

### git

```bash
reg import "E:\UserApps\apps\git\current\install-context.reg"
reg import "E:\UserApps\apps\git\current\install-file-associations.reg"
git config --global user.name gendloop # change to yours
git config --global user.email gendloop@163.com # change to yours
git config --global http.sslVerify false
git config --global http.https://github.com.proxy localhost:10809 # change to yours
git config --global https.https://github.com.proxy localhost:10809 # change to yours
git config --global credential.helper manager
git config --global credential.https://github.com.username gendloop # change to yours
git config --global pull.rebase true
git config --global init.defaultBranch main
git config --global core.autocrlf true # Windows
# git config --global core.autocrlf input # Linux|Mac
git config --global core.preloadindex true
git config --global core.fscache true
```

### openssh

```bash
sudo $env:SCOOP\apps\openssh\current\install-sshd.ps1
```

### python

```bash
python -m ensurepip --upgrade
```

### ollama

```bash
ollama pull llama3.1:8b
ollama list
```
