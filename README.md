# 文科生写作 AI 工具箱

一个面向文科论文写作流程的超轻量级 AI 工具箱。当前版本是单文件网页，打开 `wenke_toolkit.html` 即可使用，主要适配 DeepSeek API。

## 适合谁

- 想借助 AI 速成课程论文、毕业论文、读书报告、pre稿子的文科生。
- 想要一个极简、无需进行复杂安装操作的写作辅助工具的人。

## 能做什么

- **找文献**：根据论文题目或段落意图，生成中英文检索词、推荐学者和期刊方向。
- **搭结构**：根据题目、字数、学科背景和写作想法生成论文大纲；支持继续反馈修改、拖拽排序、增删节点、调整字数和撤回。
- **整合段落**：粘贴多段参考文献，告诉 AI 你的核心意思，生成一段连贯的论文段落。
- **降 AI 味**：粘贴文本后手动标注或让 AI 自动扫描有“AI 味”的句子，再局部重写。
- **学术润色**：把自己写的粗糙段落润色成更规范的论文表达，支持自定义润色侧重点。

## 如何使用

1. 下载或克隆本项目。
2. 用浏览器打开 `wenke_toolkit.html`。
3. 左下角进入 **API 配置**。
4. 填入 DeepSeek 的 `Base URL`、`API Key` 和模型名称。
5. 保存后开始使用各个模块。

推荐配置：

```text
Base URL: https://api.deepseek.com/v1
模型名称: deepseek-chat
```

## 如何申请 DeepSeek API

1. 打开 DeepSeek 开放平台：<https://platform.deepseek.com/>
2. 注册或登录账号。
3. 进入 API Keys 页面（<https://platform.deepseek.com/api_keys>），创建一个新的 API Key。
5. 复制 API Key，粘贴到本工具左下角的 **API 配置** 中。
6. 如需付费额度或充值，请按 DeepSeek 平台页面提示操作。

DeepSeek 官方 API 文档：<https://api-docs.deepseek.com/zh-cn/>

## 注意事项

- API Key 只保存在你的浏览器本地 `localStorage`，不要在公共电脑上使用。
- 当前版本是纯前端网页，主要推荐 DeepSeek。部分 API 服务商不允许浏览器直接调用，可能会因为 CORS 限制而不可用。
- AI 生成内容仅供写作辅助，请自行核对文献、观点和事实。
- 不建议把 AI 输出直接作为最终论文提交，请结合自己的阅读、判断和修改。
