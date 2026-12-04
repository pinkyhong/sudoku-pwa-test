# 数独小宇宙 · 测试版（sudoku-pwa-test）

稳定版线上：https://pinkyhong.github.io/sudoku-pwa/ （v8，仅稳定功能）
本测试版用于试验新功能，稳定后再按需合并回 `sudoku-pwa`。

## 功能
- 基础数独：4×4 / 6×6 / 9×9，教学、亲子、练习、分阶、阶梯
- 昵称规则：1–5 位字母/数字 + 违规词/客服/加V 过滤
- 本机排行榜
- 异步挑战码 PK（同题竞速）
- **棋盘号**：每局生成 `棋盘号 #XXXXXX`（base36，源自题目种子）
- **棋盘号挑战码**：`P2-<尺寸>-<棋盘号>-<线索数>-<用时秒>-<昵称>`
  例：`P2-4-21I3V9-8-95-AB12`
- **实时在线 PK · 在线大厅**（Supabase Presence + Broadcast）：显示在线人数与用户列表，点名邀请，对方接受/拒绝，倒计时同棋盘先完成者胜；首页可设“是否接受PK”，游戏中不再收邀请

## 实时 PK 配置（必填）
在 `index.html` 顶部脚本中填写：

```js
window.RT_CONFIG = {
  url: 'https://xxxxxxxx.supabase.co',
  anonKey: 'eyJhbGciOi...'   // anon public key（可公开，受 RLS 保护）
};
```

Supabase 侧：新建项目 → Project Settings → API 取 `Project URL` 与 `anon public` key 即可；
用的是 **Realtime Broadcast（公共频道）**，无需建表。
未配置时，点击「🌐 实时在线 PK」会提示未配置，不影响其它功能。

## 本地预览
```bash
python3 -m http.server 8080   # 然后浏览器打开 http://localhost:8080
```
（Service Worker / 剪贴板在 file:// 下受限，建议用 http 预览）

## 部署
推送到 GitHub 仓库 `sudoku-pwa-test` 的 `master` 即自动发布（`.github/workflows/deploy.yml` 用 GitHub Pages 官方 Actions，首次会自动启用 Pages）。
线上地址：https://pinkyhong.github.io/sudoku-pwa-test/
本目录含 `.nojekyll`。Supabase JS 已本地打包为 `supabase.js`，无 CDN 依赖。

## 目录
- `index.html` 单文件应用（含全部逻辑，含 RT_CONFIG）
- `manifest.webmanifest` / `sw.js`（缓存名 `sudoku-test-v1`，与线上正式版隔离）
- `icons/`

## 与正式版隔离注意
二者同源（pinkyhong.github.io），已用不同的 Service Worker 作用域（路径）与不同 cache 名，
避免互相顶掉缓存。
