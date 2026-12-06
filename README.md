# 影视仓 / TVBox 多线路订阅

`tvbox.json` 是把 `asxs123/mytvboxlist` 仓库主清单 `tvboxlist/tvboxlist.txt` 里的 28 条线路，转换成影视仓 / FongMi / TVBox 通用的「多线路订阅」格式：

```json
{
  "urls": [
    { "name": "01. One线路", "url": "https://..." },
    { "name": "02. OK线路", "url": "http://..." }
  ]
}
```

## 使用方法

1. 把这个 `tvbox.json` 上传到你的 GitHub 仓库（仓库需为公开，或电视能访问）。
2. 在 GitHub 点开该文件 → 点右上角 **Raw** → 复制浏览器地址栏里的直链，形如：

   ```
   https://raw.githubusercontent.com/你的用户名/你的仓库名/main/tvbox.json
   ```

   > 注意：填给影视仓的必须是**文件直链**，不是仓库主页链接。
3. 电视上打开影视仓 → 设置 → 配置地址 → 粘贴这条直链 → 确定。
4. 影视仓会弹出线路选择列表，列出全部 28 条线路，选一条即可使用；后续可在设置里随时切换。

## 加速与备用

- 如果电视访问 `raw.githubusercontent.com` 慢或失败，可换用 CDN 直链（把用户名、仓库名换成你自己的）：

  ```
  https://cdn.jsdelivr.net/gh/你的用户名/你的仓库名@main/tvbox.json
  ```

- 也可把仓库开启 GitHub Pages，用 Pages 地址访问，稳定性更好。

## 说明

- 线路地址来自第三方仓库，有效性不保证，失效时换其他线路即可。
- 如需调整线路顺序或名称，直接编辑 `tvbox.json` 里的 `name` 字段；增删线路只需增删 `urls` 数组中的对象。
