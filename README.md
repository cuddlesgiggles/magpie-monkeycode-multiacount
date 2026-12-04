# magpie-monkeycode 多账号 + 发码误报补丁

针对社区插件 [`github:MYCF711/magpie-monkeycode`](https://github.com/MYCF711/magpie-monkeycode) **v0.2.47**（commit `5b6424b`）的两处小补丁：

1. **能加第二个、第三个 MonkeyCode 国内站账号**，不再被「按 uid 去重」挡掉；
2. **手机号验证码登录不再误报「已发送」**——上游加了风控图形验证时如实报错。

原插件 MIT 许可证，作者 MYCF711；本仓库只包含增量改动，版权归原作者。

---

## 为什么需要这个补丁

### 问题一：加不了第二个号

国内站加号只有一条路：用**百智云账号 SSO 开通**。原插件在新增加号时的复用顺序是：

```
百智云账号库 → 本机桌面客户端会话 → 固定 profile（monkeycode-baizhi/profile）→ 开窗
```

后面三级都指向**同一份登录态**，也就是已经开通的那个百智云身份。再点一次「添加另一个账号」时：

- 窗口里还是旧身份 → SSO 换回**同一个 uid**
- 宿主按 uid 去重 → 提示「已添加」，列表却没有新账号

真机表现：连点几次都只有一个号，看起来像「无法登录多个」。

### 问题二：验证码根本没发，界面却说发了

百智云 2026-12 起给发码接口加了风控图形验证。响应变成：

```json
{"code":0,"message":"success","data":{"completed":false,"captcha_required":true,
 "captcha":{"id":"...","master_image":"data:image/jpeg;base64,..."}}}
```

HTTP 200、`code: 0`，但**短信并没有发出**。原 `sendPhoneCode()` 只判 `code === 0`，于是返回 `{ok:true}`，用户永远等不到码。

## 改了什么

只动两个文件、两处，纯增量，不碰 SSO 换凭据、请求签名、配额查询等逻辑。

### `src/monkeycode/runtime.mjs`

在「账号库 → 桌面会话 → 固定 profile → 开窗」这条链的最前面插入一个分支：**账号库里已经有 MonkeyCode 账号时，跳过后面三级，直接用一次性全新 profile 开窗**。

- 窗口不带任何旧登录态，可以登**另一个**百智云账号
- 窗口用 `mkdtempSync` 的临时目录，关掉即删，不会改动已开通账号的 profile
- **首次登录（账号库为空）不走这个分支**，保持原来的「零窗口静默复用」

同时新增常量 `ADD_ACCOUNT_LOGIN_TIMEOUT_MS = 15 * 60_000`，只给这条加号分支用。原逻辑用全局的 4 分钟上限，换号时根本不够（要在窗口里先退出旧号、再扫新号），到点直接把窗口关掉、报「登录超时」。

### `src/baizhi/phone-login.mjs`

`sendPhoneCode()` 在 `code === 0` 之后再看 `data.completed`：

- `completed === false` 且 `captcha_required === true` → 返回 `{ok:false, captchaRequired:true, error:"百智云要求先完成图形验证，这条短信没有发出…"}`
- `completed === false` 其它情况 → 如实报「没有确认验证码已发出」
- `data` 缺失（老响应形态）→ 维持原行为返回 `ok:true`

**不尝试替用户过验证码**：那是点击式图形验证，交互轨迹用内嵌密钥 AES 加密（`baizhi:daily-credit-interaction:v1`），属上游风控，硬闯既不稳也不合适。

## 效果

三个账号并存，各自独立凭据：

```
plugin-auth.json
├── monkeycode              ← 账号 A
├── monkeycode#<sha8(uid)>  ← 账号 B
└── monkeycode#<sha8(uid)>  ← 账号 C
```

`magpie accounts monkeycode` 能分别读到三份积分；新账号的键名由插件自己的 `decideProvision` 决定（`monkeycode#` + `sha256(uid)` 前 8 位）。

## 怎么用

前提：已安装 [`github:MYCF711/magpie-monkeycode`](https://github.com/MYCF711/magpie-monkeycode) **v0.2.47**。

### 打补丁（推荐）

```bash
cd "$HOME/.config/magpie/plugins/node_modules/magpie-monkeycode"
git apply /path/to/patches/0001-multi-account-and-captcha-guard.patch
```

> 本仓库只发布 patch 文件；`patched/src/` 下的全量文件体积较大，未随仓库提供。需要整文件替换时，先套用上面的补丁。

改完**重启 magpie**（插件是守护进程启动时加载的），改动才生效。

## 验证

- `node --check` 两个文件均通过
- 补丁 diff：`runtime.mjs` 新增 66 行、0 删除；`phone-login.mjs` 新增 18 行、0 删除
- 真机：三个账号并存，`magpie accounts monkeycode` 分别读到各自积分；重启后 GUI 面板缓存（`providers-state.json`）包含新账号

## 已知限制

- **GUI 里「添加另一个账号」按钮这条路径没有端到端复测过**。补丁逻辑与手工路径用的是同一个 `startBrowserLogin` + 同一个 SSO，差别只在宿主写库那一步；如果按钮那侧仍不弹窗，可先用「浏览器窗口登录」手工完成一次，确认凭据能写进账号库。
- 加号窗口依赖本机有 Chromium 系浏览器（Edge / Chrome），由 magpie 进程拉起，窗口在用户会话里才可见。
- 上游风控随时可能再变；`phone-login.mjs` 现在只保证**不误报**，不保证手机号登录可用。

## License

MIT，见 [LICENSE](LICENSE)。改动基于原作者代码，版权归 MYCF711。
