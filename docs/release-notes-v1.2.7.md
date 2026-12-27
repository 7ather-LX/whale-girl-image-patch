# v1.2.7 · 适配鲸鲸 4.6.4

> 适配 **鲸鲸 4.6.4**。基础软件仓库已迁回 `Banan1cee/whale_girl`，4.6.4 仍使用记忆格式 v3。

## 检测结果

- `Gateway.handleInbound`、`routes.createRouter`、`app.createRuntime` 钩子兼容；
- 4.6.4 上图片 API 正常；
- 自动角色识别、Safebooru tag 校验、JPG 兜底规则不变。

## 更新

- 启动器换成 4.6.4 三栏版：**补丁 / 图片 / 生理**；
- 多文件、框架依赖构建，Defender 扫描无威胁；
- 安装器基础版本提示改为 4.6.4；
- README / NOTICE 中的基础软件仓库地址改回

  <https://github.com/Banan1cee/whale_girl>

## 安装

1. 先装鲸鲸 4.6.4；
2. 下载 ZIP 解压，双击 `install.cmd`；
3. 完全退出鲸鲸再打开；
4. 左侧「图片」栏 / `http://127.0.0.1:8787/image-patch/`。

`data/`、`config.json`、角色配置和历史记录不会被覆盖。
