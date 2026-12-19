# v1.2.6 · 适配鲸鲸 4.3.1

> 适配 **鲸鲸 4.3.1**（仓库已迁移到 `whalegirl12/whale_girl`）。

## 检测结果

- 4.3.1 的 `Gateway.handleInbound`、`routes.createRouter`、`app.createRuntime` 钩子仍兼容；
- 图片搜索实测 `看看东海帝皇的脚` 正常命中 Safebooru；
- 自动角色识别、Safebooru tag 校验、JPG 兜底规则不变。

## 更新

- 启动器换成 4.3.1 三栏版：
  - **补丁 / 图片 / 生理**；
  - 多文件、框架依赖构建，Defender 扫描无威胁。
- 安装器基础版本提示改为 4.3.1；
- README / NOTICE 中的基础软件仓库地址改为新仓库

  <https://github.com/whalegirl12/whale_girl>

## 安装

1. 先装鲸鲸 4.3.1；
2. 下载 ZIP 解压，双击 `install.cmd`；
3. 完全退出鲸鲸再打开；
4. 左侧「图片」栏 / `http://127.0.0.1:8787/image-patch/`。

`data/`、`config.json`、角色配置和历史记录不会被覆盖。
