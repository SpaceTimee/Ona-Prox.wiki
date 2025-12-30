## Pixiv Image 反向代理
将 `i.pximg.net` 替换为本项目绑定的域名 (如 `prox.spacetimee.xyz`) 即可

> 如: 将 `https://i.pximg.net/img-original/img/2022/03/27/16/18/39/97211676_p0.png` 替换为 `https://prox.spacetimee.xyz/img-original/img/2022/03/27/16/18/39/97211676_p0.png`

## 通用透明 反?向代理
在本项目绑定的域名 (如 `prox.spacetimee.xyz`) 后添加 `/https/` (简写: `/~/`，`/~`) 或 `/http/` (简写: `/-/`，`/-`) 再添加去掉协议头的 URL 即可

> 如: 将 `https://www.google.com/favicon.ico` 替换为 `https://prox.spacetimee.xyz/https/www.google.com/favicon.ico` 或 `https://prox.spacetimee.xyz/~/www.google.com/favicon.ico` 或 `https://prox.spacetimee.xyz/~www.google.com/favicon.ico`，http 协议同理