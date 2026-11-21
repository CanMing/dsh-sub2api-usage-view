# 验证记录

目标环境：Windows，Node.js 24.22.2（DSH 桌面版自带运行时），DSH 0.2.2-rc.5。

## 已验证

- `npm run build`：生成 DSH classic ModuleLoader 客户端。
- `npm run check`：主机、用量服务、路由和客户端语法检查通过。
- `npm test`：43 项通过，0 失败（`@deepseek-ai/dsh-client-ui-primitives` 为 0.2.2-rc.5）。
- 用 DSH 0.2.2-rc.5 自带的兼容性校验器（`@deepseek-ai/dsh-app-boot` 0.2.2-rc.5 的 `evaluatePluginCompatibility`）检查本包 manifest：accepted。范围内 `0.2.2-rc.1`、`0.2.2-rc.3`、`0.2.2-rc.5` 均通过，`0.2.3` 与 `0.1.0` 被拒。
- 真实 Cordis schema/Loader 激活用量主机插件，配置引用、凭据解析和路由释放正常。
- 设置保存测试执行已安装的 DSH 0.2.2-rc.5 SettingsFormModel 代码，验证配置修订冲突、同时修改引用与密钥、密钥写入失败后重试。Node 无法直接加载浏览器入口时，从已安装包中提取对应源码区域执行；可观察存储和 RPC 边界为测试 fixture。
- 对比 0.2.2-rc.3 与 0.2.2-rc.5 的使用面：`conversation.composer.dock`、`plugins.item`、`configForms`、`ctx.slots`、`ctx.remote.credentials`、`webServer.register`/`getOrigin` 均未出现破坏性变更。对应包（客户端 UI 设置/会话/插件管理器、客户端 locale、凭据、启动环境、app-boot、宿主 web server、包清单）在 rc.3 与 rc.5 之间只改了自身版本号，因此本插件代码无需改动。
- 发布包 `dsh-sub2api-usage-view-0.2.2.tgz` 已用 pnpm 装入 desktop profile。该 profile 由 Electron 应用独占管理，`dsh plugin` 拒绝改动，因此改写 profile 依赖清单后安装；安装后 `package.json` 为 0.2.2，`lib/client.js` 与 `cordis.patch.yml` 均在位。
- 未填写服务地址时返回配置提示，不会发送外部请求；公开默认配置不包含部署地址。
- 自动模式模拟验证只调用账号详情 GET；手动刷新调用 `/usage?source=active`，不发送 `force=true` 或 quota reset。Codex 上游探测完全由 sub2api 决定，测试使用模拟响应。

## 覆盖边界

本次只做依赖与版本对齐验证。**未观察应用内激活**：新版依赖需要重启 DSH 才会加载，因此本记录不声称插件页渲染、槽位显示或像素截图已人工验收。也未发起 `source=active` 查询、quota reset 或账号修改。

真实账号验收步骤：重启 DSH 后确认插件版本为 0.2.2，在插件设置中保存管理员 API Key，读取并选择账号后保存；正常使用该账号，让 sub2api 采集用量，再确认输入框下方的余量和重置时间与后台一致。
