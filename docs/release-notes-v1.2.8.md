# v1.2.8 · 适配鲸鲸 4.6.4.1

> 适配 **鲸鲸 4.6.4.1**。

## 检测结果

- 当前安装目录已是 4.6.4.1（2027-01-01 的官方更新），上游没有更新版本；
- 官方更新覆盖了 `server.js` 中的补丁钩子和三栏启动器，本次已恢复：
  - `require('./whale-libido-patch').install();`
  - `require('./whale-patch').install();`
  - `require('./whale-image-patch').install();`
- 4.6.4.1 运行时钩子仍兼容：`Gateway.handleInbound`、`routes.createRouter`、`app.createRuntime`；
- 图片搜索 / 角色 tag 校验 / JPG 兜底规则不变。

## 更新

- 启动器换成 4.6.4.1 三栏版：**补丁 / 图片 / 生理**；
- 多文件、框架依赖构建，Defender 扫描无威胁；
- 安装器基础版本提示改为 4.6.4.1；
- 升级时不会覆盖 `data/`、`config.json`、角色配置和历史记录。

## GitHub

- 基础软件：<https://github.com/Banan1cee/whale_girl>
- 本补丁：<https://github.com/7ather-LX/whale-girl-image-patch>
