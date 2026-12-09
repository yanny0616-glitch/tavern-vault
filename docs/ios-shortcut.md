# iOS 快捷指令：分享即上传

[← 回到首页](../README.md)

在「设置 → iPhone 小技巧」里有地址和访问令牌：

1. 新建快捷指令，打开「在共享表单中显示」，接收类型选「文件」「图像」
2. 添加「获取 URL 内容」：URL 填 `https://vault.你的域名/api/items?filename=快捷指令上传`，方法选 POST，请求体选「文件」并选择「快捷指令输入」
3. 如果设置了密码，在头部添加 `Authorization`，值为 `Bearer <令牌>`
4. 之后在 Safari、Discord、「文件」等 App 里分享角色卡，选这个快捷指令即可

