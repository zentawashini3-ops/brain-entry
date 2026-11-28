# brain-entry

大脑 App 的公网入口。`current.txt` 保存当前 Cloudflare Quick Tunnel 地址，`index.html` 读取后跳转。服务器上的 cloudflared 守护脚本在隧道地址变化时自动更新本仓库。
