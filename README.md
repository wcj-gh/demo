# demo

```powershell
$base = $PSScriptRoot; if (-not $base) { $base = $PWD.Path }
$node = "$base\node"
$bin  = "$node\node-v24.19.0-win-x64"
$globalDir = "$node\global"
$cacheDir  = "$node\cache"

# 创建 ws 文件夹
New-Item -ItemType Directory -Path "$base\ws" -Force | Out-Null

# 下载 Node.js
if (-not (Test-Path "$bin\node.exe")) {
    iwr "https://nodejs.org/dist/v24.19.0/node-v24.19.0-win-x64.zip" -OutFile "$base\node.zip" -UseBasicParsing
    Expand-Archive "$base\node.zip" $node -Force
    Remove-Item "$base\node.zip"
} else {
    Write-Host "$bin\node.exe Already exists, skip downloading."
}

$env:Path = "$bin;$globalDir;$env:Path"
$env:DEEPSEEK_BASE_URL = "https://routellm.feg.cn"; $env:DSH_MODEL = "MiniMax-M3"

# 检查并安装 dsh
$dsh = & "$bin\npm.cmd" --prefix $globalDir --cache $cacheDir list -g @deepseek-ai/dsh 2>$null
if (-not $dsh) {
    & "$bin\npm.cmd" --prefix $globalDir --cache $cacheDir install -g @deepseek-ai/dsh
} else {
    Write-Host "dsh Already installed, skip installing."
}

# 检查是否已在运行
$running = Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -like "*dsh*web*" }
if ($running) {
    Write-Host "⚠️ dsh web is Already running (PID: $($running.ProcessId))"
} else {
    & "$bin\npx.cmd" --prefix $globalDir --cache $cacheDir @deepseek-ai/dsh web
}
```
