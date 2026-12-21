# NovaEmby 皮肤仓库

个人维护的 NovaEmby 网页皮肤集合，可直接在 NovaEmby 的「插件商店 → 仓库」添加。

仓库地址（添加时填这个）：

```
https://raw.githubusercontent.com/<你的GitHub用户名>/novaemby-skin/main/index.json
```

## 已发布的皮肤

| 皮肤 | ID | 版本 | 协议 | 最低版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| Nightline · 白昼放映 | `nightline-daylight` | 2.0.3 | 3 | 0.17.89 | Nightline 的白昼版本：近白配色、蓝色强调色、顶部导航收进「…」抽屉、象牙白按钮、白色进度条；首页用皮肤 CSS 隐藏「下一集」，明暗可切换。 |

### Nightline · 白昼放映

在原版 Nightline 的基础上改出来的浅色版：

- `light` / `dark` 两套配色，首次默认浅色，可在「显示 → 我的显示 → 皮肤明暗」切换
- 强调色为蓝色（`#2563EB` / `#7FB2FF`），控件与徽章跟随；焦点区「查看详情」为象牙白、进度条为纯白
- 布局沿用 Nightline：顶部导航（完整菜单收进 `…` 抽屉）、宽幅焦点、横向继续观看、分库海报墙
- 首页「下一集」仍由皮肤用协议 3 的 CSS 隐藏（焦点图后紧邻的 `.n-shelf`），可见顺序为 继续观看 → 媒体库 → 最新 → 统计卡。**注意：宿主「调整媒体库与首页」里的「下一集」必须保持「显示」**；若设成「隐藏」，宿主不再渲染 nextUp，皮肤的相邻选择器会改命中「继续观看」
- 需要 NovaEmby 0.17.89 或更高版本（协议 3）

## 目录结构

```
skins/<皮肤ID>/
├── skin.json      必需，清单
├── theme.css      可选，协议 3 的完整样式（服务端自动按皮肤 ID 隔离）
└── assets/        可选，由 design.assets 声明的素材
```

`index.json` 由 GitHub Actions 自动生成，不要手改。`dist/` 是打包产物，已忽略。

`tools/mkrepo`、`sdk/` 和发布工作流取自 [Mzxya/novaemby-plugins](https://github.com/Mzxya/novaemby-plugins) 的仓库模板，用于检查、打包皮肤并生成仓库清单。

## 发布新版本

1. 修改 `skins/<ID>/skin.json` 里的 `version`（例如 2.0.0 → 2.0.1）
2. 推送到 `main`
3. Actions 会检查皮肤、打包、创建 Release `skin-<ID>-v<版本>`，并把条目写进 `index.json`

本地有 Go 时可以预先检查：

```sh
go run ./tools/mkrepo check -skin skins/nightline-daylight
```

## 在 NovaEmby 中安装

1. 「插件商店 → 仓库 → 添加仓库」，填上面的 `index.json` 地址
2. 「皮肤商店」里找到「Nightline · 白昼放映」安装或预览
3. 第三方仓库的包未签名，安装时需管理员确认一次
