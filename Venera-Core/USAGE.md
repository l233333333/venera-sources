# 使用说明

## 推荐顺序

1. 先试 `Venera-Core/index.json`
2. 只用 Core 看一两天，确认搜索、打开章节、更新收藏是否流畅
3. Core 找不到时，再试 `Venera-Extra/index.json`
4. R18/高清慢源不要常开

## 文件结构要求

Venera 导入索引时，`index.json` 里的 `fileName` 会引用同目录下的 `.js` 文件。
所以不要只拿走 `index.json`，要保持整个文件夹结构。

例如：

Venera-Core/
  index.json
  copy_manga.js
  baozi.js
  ...

## 卡顿处理

- 搜索卡：源太多，关 Extra / R18-Slow
- 更新收藏卡：收藏分散在慢源里，尽量换成 Core 源收藏
- 加载章节卡：换源、下载章节后看、清缓存
- 个别源无资源：可能是站点接口失效、需要账号、地区网络、分流设置错误
