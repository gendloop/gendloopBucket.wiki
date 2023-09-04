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
scoop install 7zip
scoop install aria2
scoop install git
```