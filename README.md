# 🤖 ChatGPT to Obsidian 导出助手

一个简单、高效的 **ChatGPT 网页版** 增强脚本，支持将会话一键转化为笔记。

-----

### ✨ 核心功能

  * 🚀 **一键直达 Obsidian**：自动唤起 Obsidian 并创建/附加笔记。
  * 📄 **Markdown 下载**：将当前对话保存为本地 `.md` 文件。
  * 🎨 **高保真还原**：优先提取 ChatGPT 官方提供的 Markdown 内容，最大程度保留代码块、表格等原始格式。

-----

### 📦 安装使用

1.  **安装扩展**：首先确保浏览器已安装 [Tampermonkey (油猴)](https://www.tampermonkey.net/) 或 [脚本猫](https://scriptcat.org/zh-CN)。
2.  **安装脚本**：[点击前往脚本猫安装脚本](https://scriptcat.org/zh-CN/script-show-page/5715)
3.  **开始使用**：在 ChatGPT 聊天页面侧边栏或操作区即可看到导出按钮。

-----

### 🛠️ 运行机制

传统的导出工具常因 DOM 解析导致格式错乱。本脚本采用 **“复制优先”策略**：

  * **优先路径**：自动寻找 ChatGPT 页面内的“复制消息/回复”按钮提取原始内容，保留完美的 Markdown 语法。
  * **后备路径**：当复制按钮失效时，自动切换到 DOM 深度解析，确保导出成功率。

-----

### 💡 小贴士：公式乱码怎么办？

如果你的对话中包含大量 LaTeX 公式，导出后在 Obsidian 中显示异常，建议按照以下步骤操作：

1.  **安装插件**：在 Obsidian 中搜索并安装 `fix-math` 插件。
2.  **一键修复**：使用该插件对导出的文件进行转换，即可完美渲染公式。
      * 🔗 [fix-math GitHub 仓库](https://github.com/loglux/fix-math-for-obsidian)

-----

### 📸 界面预览
![image.png](https://scriptcat.org/api/v2/resource/image/j9siVZQFTmIAUpJN)
