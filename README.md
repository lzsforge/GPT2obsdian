# ChatGPT 一键导出聊天到 Obsidian

一个用于 **ChatGPT 网页版** 的用户脚本。  
支持将当前会话一键：

- 导出到 **Obsidian**
- 下载为 **Markdown 文件**
![image.png](https://scriptcat.org/api/v2/resource/image/j9siVZQFTmIAUpJN)


脚本优先通过 ChatGPT 页面里的 **“复制消息 / 复制回复”** 按钮提取内容，以尽量保留原始 Markdown 格式；当复制按钮不可用时，会自动回退到 DOM 解析方式。

---

若公式导出为md显示乱码，建议安装ob插件fix-math https://github.com/loglux/fix-math-for-obsidian ，导出后转换一下即可正常显示。
