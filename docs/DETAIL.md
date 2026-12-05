# 小鲸鱼挂件·增强版（dsh-whale-widget-plus）

这是 `dsh-whale-widget` 0.4.2 的独立增强版：包名、插件 id、HTTP 路由前缀全部独立，**不依赖原插件，可单独启用**。

## 相对原版的改动

- **多服务商余额**：除 DeepSeek 官方外，WorkBuddy / CodeArts / 阿里云百炼的余额与当前运营商可显示在挂件上（取决于该服务商是否提供可读余额接口；无接口时显示「—」）。
- **「当前运营商」模块**：泡泡设置 → 模块调色板 → 当前运营商；会跟随会话实际使用的服务商变化。
- **每轮消耗弹泡字号修正**：金额行 30px → 20px，token 行 13px → 15px，避免窄泡泡里换行铺满。
- **关闭误报的更新检查**：本增强版不查询原插件官方更新源（官方新版不含本补丁，检查只会误报）。

## 安装

1. 先**禁用原 `dsh-whale-widget`**，避免两个挂件同时出现。
2. 通过 DSH 插件页安装本包（`dsh-whale-widget-plus`），或让 Agent 执行：
   `plugin_manager install_bundle` 指向本包的 npm 包 / tarball。
3. 安装后**重启 DSH**，再在窗口内 `Ctrl+R` 刷新。

## 数据与隐私

- 账本、字体开关、自定义模型等个人数据沿用 `$DSH_HOME` 下的 `.dshw-*.json`，与原插件共用，因此设置会延续。
- 路由前缀为 `/dshwhale-plus/`，与原插件的 `/dsh-whale/` 不冲突。
- 余额读取只访问各服务商官方域名；不上传你的 API key 到任何第三方地址。

## 素材与许可

代码按 MIT 许可（见 `LICENSE`）；`assets/**` 与 `icon.png` 为美术素材，按「原样提供」，不在 MIT 覆盖范围内，详见 `PROVENANCE.md`。
