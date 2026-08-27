# Figma → ERP 工具（figma-url_tool_v2.5）

## 这是什么

一句话概括：**把 Figma 画板 / frame 转换成可以直接粘贴到 ERP 系统里使用的图片 URL** 的可视化工具。

纯前端单 HTML 文件，用浏览器直接打开 `figma-url_tool_v2.5.html` 即可使用，**不需要安装、不需要部署服务器**。数据保存在浏览器本地（localStorage）。

界面右上角可以切换 中文 / English。

## 快速开始

1. 用浏览器打开 `figma-url_tool_v2.5.html`
2. 点击右上角 **⚙ 设置**，填入 **Figma Personal Access Token**：
   - Figma 右上角头像 → Settings → 左侧 Security → Personal access tokens → Generate new token → 复制粘贴进来
   - 填完点 **Test Token** 校验是否有效
3. （可选）如果要用「AI 填充」功能，在设置里再配置一下 AI / LLM：选 Provider（Custom / OpenAI / Claude / Gemini），填 API Endpoint、API Key、Model
4. 开始使用下面四个功能模块

## 四大功能模块

界面顶部 4 个 Tab，按实际顺序如下：

### 1. 表格 Grid（默认首页）

用于 **UI 固定模板**：行 = 语言/国家（English、French…），列 = 场景字段（TTC、pregnancy…，可自行增删）。

- UI 只需要维护每个格子对应的 Figma 画板链接或 S3 图片链接（点格子弹窗编辑，或直接在格子下方输入框粘贴 URL 后回车）
- 运营等其他同事**只需要点刷新**，就能读到 Figma 画板当前最新的画面 —— 因为 Figma 导出的图片直链有时效性，点「↺」会用 Token 重新向 Figma 请求最新图
  - 单格刷新：格子上的 ↺
  - 整行刷新：行标题旁的 ↺
  - 全部刷新：顶部「↺ Refresh All」
- 完成后点顶部「↓ Export CSV」，导出的 CSV 里每个格子直接是最终图片 URL，可直接用于导入 ERP

### 2. Figma 浏览器 Figma Explorer

用于**一次性拉出某个 Figma page 里的所有画板**。

- 复制 Figma 中某个 page 的地址栏 URL（形如 `https://www.figma.com/design/xxx?node-id=12-345`），粘贴到输入框，点击 **Load Page**
- 工具会按层级把该 page 下所有画板列出来，并自动生成预览图
- 还没生成图的画板可以点「↺ Refresh Pending」批量补齐
- 可以直接「↓ Export CSV」把这个 page 里所有画板的名称 + 图片 URL 导出，或者作为「AI 填充」的数据源

### 3. AI 填充 AI Fill

用于把 **表格内容** 或 **CSV/Excel 内容**，按你用自然语言描述的规则，智能填充到自己需要的目标表格中。

用法：

1. **Step 1（可选）**：拖入一份现成 CSV 作为上下文参考
2. **Step 2**：选择数据来源 —— Grid 表格 / Figma 浏览器结果 / 自定义文件（支持 CSV、XLSX），然后在文本框里描述填充逻辑（例如"把画板名称里包含国家名的图，填到对应语言那一行的 landing 字段"）。常用规则可以存成「Prompt 模板」，下次直接选用，不用重复输入
3. **Step 3**：点击「⚡ Run AI Fill」，会先给出预览结果，确认没问题后「✓ Apply to Grid」写回表格，或直接「✓↓ Apply & Export CSV」一步到位

### 4. CSV 查看器 CSV Viewer

用于**确认一份已经包含图片 URL（Figma 或 S3 链接）的表格是否正确** —— 起预览校对作用。

- 把 CSV 文件拖进去，工具会自动识别里面的 Figma/S3 URL 列，渲染成缩略图，方便肉眼核对每一行的图对不对

> **提醒**：以上编号按工具界面实际的 Tab 顺序（表格 / Figma 浏览器 / AI 填充 / CSV 查看器）排列。如果你之前给用户看的说明里，"CSV 查看器"和"Figma 浏览器"这两个名字对应的功能和这里刚好相反，请以本 README 为准 —— **粘贴 page 网址批量读取所有画板的是"Figma 浏览器"标签页**；**预览已有图片 URL 表格的是"CSV 查看器"标签页**。

## 关于 Figma Token 和 AI Key

- Token / API Key 都只保存在你本机浏览器的 localStorage 里，不会上传到除 Figma / 你配置的 AI 服务商之外的任何服务器
- 换浏览器、换电脑、或清除浏览器数据后需要重新填写
- Figma Token 有过期时间，如果发现图片刷新不出来，先去 Figma 后台重新生成一个新 Token

## AI Provider 的 CORS 问题

浏览器直接请求第三方 AI API 常会被 CORS 拦截。设置里提供了几个公共 CORS 代理可选（corsproxy.io / allorigins / thingproxy / codetabs），也可以点「⚡ Auto-find」自动测哪个能用。更稳定的方式是部署一个自己的 Cloudflare Worker 反向代理（设置里「☁ My CF Worker」有现成的部署教程和代码，2 分钟搞定）。

## ⚠️ 安全提醒（请尽快处理）

当前 `figma-url_tool_v2.5.html` 源码里硬编码了一个**真实的 AI API Key**（`sk-387dc187...`，作为 Custom provider 的默认值，出现在多处），并且这个 Key 已经被提交进了 git 历史（commit `8158ddb`，提交信息是"Remove secret token"，但实际这次提交是把整份文件连同这个 Key 一起加入仓库，Key 并没有被真正移除）。

建议尽快：

1. 去对应服务商后台**吊销/重置**这个 Key
2. 把代码里 `PROVIDER_DEFAULTS` / `providerConfigs` 里 custom 的默认 `key` 改成空字符串，让每个使用者自己在设置里填自己的 Key
3. 如果这个仓库以后要推送到 GitHub 等公开或团队共享的地方，光在新提交里删除还不够，**git 历史里仍留着这个 Key**，需要用 `git filter-repo` 或 BFG 之类的工具清理历史

## 使用限制

- 纯前端工具，没有后端，所有数据存在浏览器本地，**不会跨设备/跨浏览器同步** —— 团队协作请用「Export CSV」导出文件传递
- 需要能访问外网，依赖 Figma REST API 以及你配置的 AI 服务商 API
