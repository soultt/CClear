# AGENTS.md — CClear 开发指南

Windows 专用的 C 盘空间治理工具：FastAPI 后端（`app/`）+ Electron 窗口壳（`electron/`）。全部代码与注释使用中文。

## 架构要点

- **UI 实际位置是 `electron/renderer/`**（原生 HTML/JS 页面，通过 `cclear:api` IPC 桥访问后端，页面自身不发网络请求）。`app/web/` 目前为空，改前端不要动它。
- 后端只监听 `127.0.0.1`，端口从 8765 起向后探测 40 个（`main.py` 与 `electron/main.js` 各自实现了探测逻辑，改端口范围要两处同步）。
- Electron 壳负责拉起/接管后端（`python main.py --no-window` 或 `dist/CClear-backend.exe`）；后端提权重启（`--elevate`）时壳会等待新副本并换绑端口。开发时可用环境变量 `CCLEAR_PYTHON` / `CCLEAR_BACKEND` 覆盖后端命令。
- `app/server.py` 的 `/api/shutdown` 有专门的防 CSRF / DNS rebinding 检查（`x-cclear-request` 头 + loopback Host 校验），改 API 安全逻辑时不要破坏。
- 打包后的后端（frozen 模式）用 `sys._MEIPASS` 定位资源目录，新增静态资源时要兼容。

## 常用命令

```bat
python main.py                      :: 开发模式：启动后端 + Electron 壳窗口
python main.py --no-window          :: 只启动后端（供 api_test 用）
python main.py --elevate            :: 请求管理员权限后重启

python -m PyInstaller --noconfirm --clean CClear.spec   :: 打包后端 dist/CClear-backend.exe
build-electron.bat                  :: 后端 + NSIS 安装包 + 便携版 zip 全流程
```

- `electron` 目录下 `npm run dist` 前必须先有 `dist/CClear-backend.exe`（predist 脚本会校验）。
- **版本号在两处**：`app/__init__.py` 和 `electron/package.json`，发版需同步修改。

## Git 与发布流程

- **单分支模型**：直接提交到 `main`（远程 `origin` = github.com/soultt/CClear），无 PR / feature 分支流程，无 CI（`.github/` 不存在），安装包全靠本地构建后手动传 GitHub Releases。
- 提交信息风格：`feat:` / `fix:` / `docs:` / `chore:` / `build:` 前缀，中英文均可；发版提交用 `bump: vX.Y.Z` 或 `vX.Y.Z: 说明`。
- **发版步骤**（无自动化，按顺序手动执行）：
  1. 同步修改版本号：`app/__init__.py` 和 `electron/package.json`；
  2. 提交 `bump: vX.Y.Z`；
  3. 运行 `build-electron.bat` 产出 `electron/dist/CClear-Setup-*.exe` 和便携版 zip；
  4. 打标签 `vX.Y.Z` 并推送：`git push origin main --tags`；
  5. 在 GitHub Releases 上手动上传安装包（`electron-builder` 一律 `--publish never`，不会自动发布）。
- 注意：仓库已有漏打标签的先例（如 v1.5.7 代码已合入但无 tag），发版时务必确认 tag 与版本号一致。

## 测试

三个测试都是独立脚本，**不是 pytest**，直接 `python tests\<文件>` 运行：

- `tests/unit_test.py` — 无副作用（重定向 `LOCALAPPDATA` 到临时目录），日常首选。
- `tests/api_test.py` — 需先启动服务：`python main.py --no-window --port 8791`，可传基础 URL 参数覆盖默认 `http://127.0.0.1:8791`。
- `tests/smoke_test.py` — **会真实执行一次迁移+还原**，动真实文件系统和注册表，谨慎运行。

## 平台与权限

- 只能在 **Windows** 上开发/测试：依赖 `winreg`、NTFS 目录联接、robocopy、WebView2/Electron。
- 清理系统缓存、创建符号链接、写 `HKLM` 注册表需要管理员权限；普通权限下代码应跳过受限步骤而不是崩溃（现有模式：检测 `winutil.is_admin()` 并降级）。
- 迁移引擎（`app/core/mover.py`）的执行顺序是硬约束：**复制 → 校验 → 删除源 → 建联接 → 改注册表 → 更新快捷方式**，且每步写入 journal 以支持回滚，改动时不可打乱顺序或跳过校验。
