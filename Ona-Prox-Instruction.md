## Pixiv Image 反向代理
将 i.pximg.net 替换为本项目绑定的域名 (如 prox.spacetimee.xyz) 即可

> 如: 将 https://i.pximg.net/img-original/img/2022/03/27/16/18/39/97211676_p0.png 修改为 https://prox.spacetimee.xyz/img-original/img/2022/03/27/16/18/39/97211676_p0.png

## 其他静态资源 反?向代理
在本项目绑定的域名 (如 prox.spacetimee.xyz) 后添加 /~ 再添加 去掉协议头之后的 需要反?向代理的 URL 即可

> 如: 将 https://www.google.com/favicon.ico 修改为 https://prox.spacetimee.xyz/~www.google.com/favicon.ico