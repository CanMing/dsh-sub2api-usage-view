# Changelog

## 0.2.2

- 在 DSH 0.2.2-rc.5 上重新验证：客户端 UI 基元开发依赖升到 rc.5，设置卡仍由真实 `SettingsFormModel` 执行，全部回归测试通过。
- 对比 rc.3 与 rc.5 的使用面：`conversation.composer.dock`、`plugins.item`、`ctx.configForms`、`ctx.slots`、`ctx.remote.credentials`、`webServer.register`/`getOrigin` 均未出现破坏性变更，本插件代码无需改动。
- 兼容性声明保持 `>=0.2.2-rc.1 <0.2.3-0`，rc.5 直接满足该范围，无需为 rc.5 单独改声明或申请豁免。

## 0.2.1

- 在 DSH 0.2.2-rc.3 上重新验证：设置卡改用 rc.3 的 `SettingsFormModel` 执行，43 项回归测试全部通过。
- 宿主链路（`conversation.composer.dock`、`plugins.item`、`ctx.configForms`、`ctx.remote.credentials`、`webServer.register`）在 rc.3 中无需改动。
- 兼容性声明保持 `>=0.2.2-rc.1 <0.2.3-0`，rc.1 至 rc.3 均可安装。

## 0.2.0

- 适配 DSH 0.2.2-rc.1：升级 Cordis 4.1、Schemastery 3.19 与客户端 UI 基元依赖。
- 兼容性声明更新为 `>=0.2.2-rc.1 <0.2.3-0`，通过新版本安装与激活检查。
- 在新依赖上重新构建客户端模块并执行全部回归测试。

## 0.1.2

- 修复手动刷新仍只重读快照的问题；自动模式下手动刷新现在调用平台用量接口。
- Codex、Claude OAuth 使用主动查询；Claude setup-token 使用支持的被动接口。
- 上游未提供采集时间时，将主动查询返回值注明为时间未知，不误标为旧快照。
- 自动快照暂时缺失时，保留同账号最近一次有效主动查询结果。
- 标注 Codex 主动查询可能触发 sub2api 上游探测，并展示主动刷新冷却。

## 0.1.1

- 服务地址默认为空，用户必须填写自己的服务地址。
- 移除公开配置、文档、测试与构建产物中的部署专用地址。
- 未配置地址时不发送用量查询或账号列表请求。

## 0.1.0

- 在 DSH 0.2.1-rc.5 官方会话输入框下方槽位显示 5 小时、7 天剩余额度及重置倒计时。
- 支持 Codex / Claude 订阅账号选择、管理员密钥配置、自动刷新和手动刷新。
- 默认读取 sub2api 已采集快照，倒计时在本地更新。
- 提供未知、过期、读取失败状态，并在网络故障时保留同账号最近数据。
- 隔离管理密钥与浏览器显示数据，限制本机同源访问。
- 包含预构建客户端、安装包及针对性回归测试。
