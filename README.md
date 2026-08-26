# demo

$port = 3080  
$listener = Get-NetTCPConnection -LocalPort $port -ErrorAction SilentlyContinue
if ($listener) {
    Write-Host "dsh web is Already running (PID: $($listener.OwningProcess))"
} else {
    $env:LITELLM_DROP_PARAMS = "true"
    & "$bin\npx.cmd" --prefix $globalDir --cache $cacheDir @deepseek-ai/dsh web
}
