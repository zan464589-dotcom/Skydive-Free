# Skydive Native —— 两版总览

自制开源版 OpenAI Skydive 风格的桌面 Computer Use Agent：看屏幕、操控鼠标键盘、带动画覆盖层、模型可切换。共两个版本，界面完全相同，只是**模型调用方式不同**。

```
default-workspace/
├── skydive_cracked/     ← 旧版：通用 OpenAI 兼容 API（OpenAI/DeepSeek/OpenRouter/Qwen/Ollama…）
├── skydive_stream/      ← 新版：Gemini 原生 SSE 流式
└── README.md            ← 本文件
```

桌面还有两个已打包的 exe 目录（可直接双击）：
```
C:\Users\Administrator\Desktop\SkydiveNative\SkydiveNative.exe
C:\Users\Administrator\Desktop\SkydiveStream\SkydiveStream.exe
```

---

## 一、两版区别

| | 旧版 skydive_cracked | 新版 skydive_stream |
|---|---|---|
| 入口 | `main.py` / `run.bat` / 桌面 `SkydiveNative.exe` | `stream_app.py` / `run.bat` / 桌面 `SkydiveStream.exe` |
| 模型接口 | OpenAI 兼容 `/chat/completions`（一次性返回） | Gemini 原生 `:streamGenerateContent?alt=sse`（逐 token 流式） |
| 支持模型 | 任意视觉模型（OpenAI/DeepSeek/OpenRouter/Qwen/Ollama/自定义） | 仅 Gemini 系（Key 为 Google AI Studio） |
| 坐标 | 归一化 0..1000 + 可选 zoom-refine + grounding 二次定位 | 归一化 0..1000，无二次定位 |
| 界面/托盘/动画/急停 | 完全相同 | 完全相同（直接复用旧版代码） |
| 密钥来源 | `config.json` 里填 `api_key` | 环境变量 `GEMINI_API_KEY`，或设置里临时填 |

> 新版并非官方那种“实时视频流”，仍是「截屏 → 模型 → 执行」离散循环，只是回复走 SSE 流式逐字显示。

---

## 二、界面与操作（两版通用）

- 顶部居中：官方 Skydive 云朵图标 + 输入框，**回车运行**。
- 全屏透明覆盖层：光标处蓝色光球（脉冲）、拖尾、点击涟漪、左上角思考卡片、光标旁状态胶囊，空闲自动隐藏。
- 系统托盘（右下角）右键菜单：
  - **切换模型**（子菜单，勾选当前）
  - **暂停当前任务**
  - **Esc 急停（全局）** 提示
  - **模型与 API 设置…**
  - **显示输入框**
  - **退出**
- **Esc 急停**：任务运行时按住 Esc 立即中断（全局生效，无需焦点），会释放按住的鼠标、逐字符输入中途停止。
- 坐标统一归一化 0..1000（屏幕中心 = 500,500），程序换算到真实屏幕，与截图分辨率解耦。

模型返回动作 JSON：
```json
{"thought":"点击搜索框","actions":[{"type":"click","x":500,"y":200,"target":"搜索框"},{"type":"type","text":"hello"}],"done":false,"answer":""}
```
支持 `move / click / double_click / drag / scroll / type / key / wait`；点击带 `target` 时旧版会放大确认再点。

---

## 三、密钥现状（重要）

| 位置 | 密钥状态 |
|---|---|
| 桌面 `SkydiveNative\config.json` | 已清空（全部 `api_key: ""`） |
| 桌面 `SkydiveStream\config.json` | 已清空 |
| `skydive_stream/config.json` 及 dist | 已清空，改用环境变量 |
| `skydive_cracked/config.json` 及 dist | **仍含 5 个密钥**（4×OpenRouter + 1×Gemini），本地自用，别外传 |

**新版怎么给密钥**：运行前设环境变量，程序不写盘：
```
setx GEMINI_API_KEY "你的key"
```
（setx 后需重开终端/重新登录；或临时在托盘 ⚙ 设置里填，也不会写回 config）

**旧版怎么给密钥**：托盘 ⚙ → 模型设置 → 填入对应预设的 API Key → 保存。桌面那份已清空，需重新填；工作区那份还留着可直接用。

---

## 四、运行方式

**最快**：双击桌面 `SkydiveNative.exe` 或 `SkydiveStream.exe`。

**源码运行**：
```
cd skydive_cracked && python main.py     # 旧版
cd skydive_stream  && python stream_app.py   # 新版（需先设 GEMINI_API_KEY）
```

**重新打包**（onedir，无控制台窗口）：
```
python skydive_cracked\build_exe.py      # 一次构建两版
```
产物在各自的 `dist\SkydiveNative\`、`dist\SkydiveStream\`。

---

## 五、托盘图标必须放在桌面运行

工作区目录 `Documents\deepseek-harness\...` 带 **Low 完整性标签**，从那里启动的 exe 也是 Low 完整性，Windows 会拒绝注册托盘图标（托盘不显示）。**把整个 exe 目录复制到桌面再运行**即可正常显示托盘（已验证）。`_internal\` 目录不能删，要和 exe 放一起。

---

## 六、两版文件结构

**旧版 `skydive_cracked/`**
- `main.py` —— 主程序：agent 循环、Esc 急停、动画执行器、托盘、模型切换
- `native.py` —— Win32 鼠标/键盘/截图原语 + `is_emergency_stop_pressed()`
- `provider.py` —— 模型预设、配置读写、OpenAI 兼容调用（含 429/5xx 重试）
- `ui.py` —— 覆盖层 Overlay、控制栏 ControlBar、设置面板 SettingsDialog
- `coords.py` —— 归一化/像素坐标映射、zoom-refine 裁剪定位
- `grounding.py` —— 可选 grounding 模型二次定位
- `logo.py` —— 官方图标加载（PNG/ICO，兼容 PyInstaller）
- `official_skydive_icon.png` / `.ico` —— 从官方 artwork 抠出的图标
- `launcher.py` / `build_exe.py` —— exe 入口与一键构建
- `config.json` —— 模型预设（含密钥，见上）

**新版 `skydive_stream/`**
- `stream_app.py` —— 入口：`StreamWorker`/`StreamApp` 继承旧版，只改模型调用；密钥走 `GEMINI_API_KEY`
- `stream_gemini.py` —— Gemini 原生 SSE 客户端（**显式 UTF-8 解码**，避免中文乱码）
- `launcher_stream.py` —— exe 入口
- `config.json` —— 9 个 Gemini 模型预设（无密钥）
- `stream_panel.py` / `test_stream*.py` —— 旧的实验面板与测试脚本（保留参考，已不使用）

**新版复用的旧版模块**：`native.py`、`provider.py`、`ui.py`、`logo.py`、`coords.py`、`main.py`（通过 `sys.path` 指向 `skydive_cracked`），打包时 `--paths ..\skydive_cracked` 一并打入。

---

## 七、已知限制

- 仅 Windows（依赖 Win32 API）、单显示器。
- 免费视觉模型（OpenRouter free / Gemini 免费层 Pro 类）上游常 503/429，稳定性差；要稳用付费视觉模型或本地 Ollama。
- 版本上的 `gemini-2.5-flash/-lite/-pro` 已对新技术用户下线，改用 `*-latest` 别名。
- 曾有中文乱码问题：SSE 响应无 charset 时 requests 误用 Latin-1 解码，已在 `stream_gemini.py` 改为按字节 UTF-8 解码。
