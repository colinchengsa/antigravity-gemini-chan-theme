<p align="center">
  <img src="assets/logo.svg" alt="哈基米 Gemini 娘主题图标" width="96" height="96" />
</p>

<h1 align="center">哈基米 Gemini 娘主题 (Antigravity Theme Plugin)</h1>

<p align="center">
  紫发猫耳异色瞳哈基米风格 <strong>Google Antigravity</strong> 双模式 UI 主题插件，包含首页动态立绘壁纸，以及会在聊天输入框上方来回散步卖萌的 Q 版哈基米动画。
</p>

---

## ✨ 特性亮点

- **暗色 + 亮色双模式配套**：共用预设名 `Gemini 娘`，随系统或应用深浅模式自动切换：
  - **暗色模式（星夜紫）**：深邃星夜紫底色 `#131021` + 薰衣草紫 / 粉红 / 星辉金高亮。
  - **亮色模式（晴空薰衣草）**：柔和浅紫白底色 `#F0EEF9` + 晴空薰衣草紫 / 玫瑰粉 / 琥珀金高亮。
- **首页动态 WebP 立绘壁纸**：48 帧无缝循环动画，包含猫尾轻摇、波浪长发与呆毛微动、指尖四角星悬浮呼吸与粉金双星环绕。
- **聊天输入框上方 18 种随机动作 Q 版哈基米**：纯 SVG + CSS 60fps 动效（约 3 分钟长周期乱序编排），在聊天输入框正上方随机落点巡游并触发丰富互动动作：
  - **移动状态**：日常小碎步散步、猫猫兴奋狂奔（2 倍速冲刺）
  - **日常治愈**：抱枕睡觉（`Zzz`）、看星辉魔法书、发呆（`...`）、喝芋泥波波奶茶、睡醒大伸懒腰
  - **活泼互动**：真·双帧偶像跳舞（`♪ ♫`）、扑跳追星星、戴耳机听歌晃头、挥手打招呼、招财猫爪卖萌
  - **哈基米名场面 & 彩蛋**：狂敲迷你笔记本写代码（`</>`）、嫉妒抱胸暗中观察（`💢`）、得意叉腰 `:3` 炫耀、害羞捂脸、悬浮举星施法、委屈抱膝求贴贴
  - 自动适配系统 `prefers-reduced-motion`（减弱动态效果时静立卖萌）。
- **高可读性配色**：正文、按钮、代码、链接与语法注释均已通过 WCAG AA 对比度校验。

---

## 🖼️ 预览

### 暗色模式首页壁纸（动态 WebP）
![Dark Mode Home Wallpaper](assets/home-dark.webp)

### 亮色模式首页壁纸（动态 WebP）
![Light Mode Home Wallpaper](assets/home-light.webp)

---

## 📦 安装方法

将本仓库克隆到 Antigravity 的全局插件目录即可：

### macOS / Linux
```bash
git clone https://github.com/colinchengsa/antigravity-gemini-chan-theme.git \
  ~/.gemini/config/plugins/gemini-chan-theme
```

### Windows (PowerShell)
```powershell
git clone https://github.com/colinchengsa/antigravity-gemini-chan-theme.git `
  "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

> 提示：本仓库使用 Git `SHA-256` 对象格式，需要 Git `>= 2.29`（现代 macOS / Windows Git 均默认支持）。

---

## 🚀 启用与更新

1. 克隆完成后，打开 Antigravity 进入 **Customizations / Plugins**，找到 **哈基米 Gemini 娘主题**，在 **Themes** 下点击 **Apply**（如果刚放进去未刷新，重启一次 Antigravity 即可）。
2. 随时可以在 **Settings > Appearance > Preset** 中选择 `Gemini 娘` 或切回 `Default`。
3. 后续同步更新，进入插件目录拉取最新提交即可：
   ```bash
   cd ~/.gemini/config/plugins/gemini-chan-theme && git pull
   ```

---

## 📁 目录结构

```text
gemini-chan-theme/
├── plugin.json                  # 插件清单
├── README.md                    # 说明文档
├── themes/
│   ├── gemini-chan-dark.json    # 暗色模式主题配置
│   └── gemini-chan-light.json   # 亮色模式主题配置
└── assets/
    ├── logo.svg                 # 插件图标
    ├── home-dark.webp           # 暗色首页动态立绘壁纸
    ├── home-light.webp          # 亮色首页动态立绘壁纸
    ├── chat-dark.svg            # 暗色聊天背景星辉动效
    ├── chat-light.svg           # 亮色聊天背景星辉动效
    ├── chat-col-dark.svg        # 暗色聊天框上方散步 Q 版哈基米
    └── chat-col-light.svg       # 亮色聊天框上方散步 Q 版哈基米
```
