# Security — Electron

来源：[Electron 官方文档：Security](https://www.electronjs.org/docs/latest/tutorial/security)。

这篇文章的中心不是“把二十个选项改对”，而是：**Electron 把网页放进了有本机能力的应用里，必须明确哪些内容可以进入、哪些能力可以跨过边界，以及谁来持续维护这些边界。** 网页里的脚本错误，可能不再只影响网页，而会影响文件、进程和用户设备。

本文按原文二十项建议的关系重新分组：内容与浏览器防线 → 渲染器隔离 → 权限和嵌入内容 → 导航与窗口 → IPC 能力入口 → 本地协议与打包 → 更新。文中的编号对应原文建议，不是新增章节。补充 API 文档只用于解释版本和机制。代码是独立的原理片段，不是一份可直接上线的完整应用。

## 1. 起点：Electron 应用不是普通浏览器

普通网页通常在浏览器给定的受限环境里运行。Electron 应用还有主进程（main process），它可以使用 Node.js 和桌面 API；渲染进程（renderer process）负责页面；预加载脚本（preload）连接页面与应用提供的能力。

可以把一个植物图鉴应用分成三种东西：

- 随安装包发布的界面代码，来自应用自己的发布流程。
- 在线植物资料，可能来自可信站点，但仍会受到站点失误、被篡改内容和网络输入的影响。
- “导出收藏”“读取应用偏好”等本机操作，不能因为页面能显示一个按钮，就自动向页面开放全部文件系统。

信任内容、信任传输、授予能力是三个决定。HTTPS 解决不了站点自己的脚本被污染；本地 HTML 也可能渲染外部文字。原文因此不把任意不可信网站当作 Electron 理所当然应安全承载的对象：如果需求只是浏览网站，普通浏览器通常是更合适的边界。

安全还依赖 Electron、随包分发的 Chromium 和 Node.js、第三方依赖以及应用代码。框架选项不能替代依赖选择与更新，也不能替代对跨站脚本攻击（XSS，非预期脚本在页面中执行）的预防。

## 2. 内容怎样进入：传输、同源策略、CSP 与功能开关

### 安全传输和混合内容不是同一层检查（建议 1、8）

没有随应用打包的资源，应使用 HTTPS 等安全协议。原文还举出 WSS 相对 WS、FTPS 相对 FTP 的选择。核心作用是传输加密和完整性保护，不是为远端内容颁发“可信代码”证明。

例如资料页通过 HTTPS 打开，却再用 HTTP 下载一段脚本，后者仍可能在传输中被替换。这叫混合内容（mixed content）。因此，入口地址使用 HTTPS，同时保留 `allowRunningInsecureContent: false`；不要为了让某个旧资源加载成功而撤掉后一层保护。

### `webSecurity` 保护的是页面之间的关系（建议 6）

同源策略（same-origin policy）限制一个来源的页面读取另一个来源的数据。对常规 HTTPS URL，来源由协议、主机和端口共同决定。

原文要求不关闭 `webSecurity`：关闭它会撤掉同源策略，并带来允许不安全内容的配置影响。比如图鉴页面请求另一个服务受到跨源限制，正确的问题是服务是否允许这个调用、应用是否应提供受控入口，而不是在生产窗口里设置 `webSecurity: false`。

“网络请求能成功”只是功能结果，不代表权限边界仍然存在。

### CSP 规定页面可以加载哪些资源（建议 7）

内容安全策略（Content Security Policy，CSP）让页面声明脚本、样式、连接等资源的允许范围。它与同源策略不同：同源策略约束跨来源读取，CSP 进一步收紧本页主动加载和执行资源的范围。

假设图鉴界面只使用同源脚本、样式和图片，不需要任何网络 API，可采用这样的起点：

```text
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'none'; object-src 'none'; base-uri 'none'
```

在这个设定里：

- 外置的同源脚本可以加载；内联脚本不是因为“属于这份 HTML”就自动获准。
- 任意外站脚本不能因为被插入页面就执行。
- `fetch` 到在线资料 API 会被拒绝。若这确实是产品能力，应只放行所需连接来源，而不是改成全放行。

这是功能假设下的策略，不是所有应用都能直接复制的默认值。CSP 不能使允许来源上的恶意脚本变好，也不能取代输出转义和内容处理。

原文优先使用 HTTP 响应头；应用也可以通过 `webRequest.onHeadersReceived` 设置响应头。`file://` 页面没有通常的 HTTP 响应头路径，因此文中介绍了 HTML 的 CSP `<meta>` 写法。但这并不是继续使用 `file://` 的推荐理由，后文还会收紧本地资源的服务边界。

### 不为“可能有用”打开实验能力（建议 9、10）

`experimentalFeatures` 打开实验性 Chromium 功能，`enableBlinkFeatures` 可以启用默认未开启的 Blink 功能。Blink 是 Chromium 的渲染引擎。

这两项不是常规兼容性修复按钮。实验功能可能尚未充分验证，尤其不能假定其在 Electron 的组合环境里与浏览器表现完全一致。确有用途时，需要明确能力、版本和后果；没有具体用途时保持不启用。原文并没有说所有实验功能都存在漏洞，而是在强调不要无依据地扩大功能面。

## 3. 三个隔离开关分别阻止什么（建议 2、3、4）

| 层次 | 它收紧的能力 | 它不能独自解决的问题 |
|---|---|---|
| `nodeIntegration: false` | 页面脚本不能直接获得集成的 Node.js 环境 | 不能修复应用主动暴露的高权限接口 |
| `contextIsolation: true` | preload 与页面使用不同 JavaScript 上下文，隔离全局对象和原型 | 不会自动审查跨桥暴露的方法 |
| `sandbox: true` | 用操作系统级进程沙箱限制渲染器访问系统资源 | 不会把主进程变成受限进程，也不会自动验证 IPC |

远程内容无论显示在 `BrowserWindow`、`WebContentsView` 还是 `<webview>` 中，都不应启用 Node.js integration。一个资料页面只需要显示植物图片，不应获得 `require` 后便能调用本机模块的能力。

上下文隔离解决的是另一类问题：页面修改 `JSON.parse`、数组原型等对象，不应污染 preload 所依赖的全局环境。它不是再开一个浏览器窗口，而是在 JavaScript 执行环境中划出边界。`nodeIntegration: false` 并不能代替这条边界。

沙箱再把限制往操作系统层推进。沙箱中的渲染器需要通过进程间通信（inter-process communication，IPC）请求主进程完成特权操作。这时真正要判断的就变成：“主进程为什么相信这条请求？”

### 默认值有历史，显式配置也有组合条件

原文给出的时间点是：

- Electron **5.0.0 起**，默认不为渲染器启用 Node.js integration。
- Electron **12.0.0 起**，默认启用 context isolation。
- Electron **20.0.0 起**，默认启用 renderer sandbox。

这不能倒推旧应用已经安全：旧版运行时、遗留显式设置和窗口创建代码都可能保留不同配置。示意配置为：

```js
const { BrowserWindow } = require('electron');

function createReaderWindow(preloadPath) {
  return new BrowserWindow({
    webPreferences: {
      preload: preloadPath,
      nodeIntegration: false,
      contextIsolation: true,
      sandbox: true,
      webSecurity: true,
      allowRunningInsecureContent: false
    }
  });
}
```

调用方须在应用 ready 后创建窗口，`preloadPath` 来自应用自己的固定绝对路径，而不是网页传入的字符串。这个片段表达隔离意图，尚未配置权限、导航或 IPC。

选项之间也不是完全独立：官方沙箱说明明确指出，启用 `nodeIntegration` 会禁用该渲染进程的沙箱；Security 文档另提醒关闭 context isolation 也会破坏沙箱保护。不能只看到一处写着 `sandbox: true` 就判断实际边界。

**补充：preload 的 Node 能力必须按沙箱和版本理解。** Security 文中概括 preload 可以提供 Node 相关能力，不能将其读成“所有 preload 都能 `require('node:fs')`”。当前 Process Sandboxing 文档描述的沙箱 preload 只有受限 `require`，可加载列出的 Electron 模块，没有完整 Node 内置模块环境，也没有 `Buffer` 等 Node 全局对象。需要文件操作时，把操作留在主进程并提供窄接口，不要为了让旧 preload 继续工作就关闭沙箱。

全局 `app.enableSandbox()` 必须在 ready 前调用；生产环境不能靠 `--no-sandbox` 解决运行问题。默认值、单窗口设置、全局设置及命令行共同决定运行条件，不能割裂阅读。

## 4. 权限按 session 管，嵌入页面按自己的边界管

### 远端权限请求需要应用决策（建议 5）

通知、媒体等网页权限不是 Node.js 权限。关闭 Node 集成后，仍需考虑网页能否请求这些浏览器能力。

原文指出：没有自定义处理器时，Electron 会自动批准权限请求，不能假定会像常用浏览器那样替应用弹出完整的用户授权流程。因此，每个加载远程内容的 session 都要有明确策略。

一个纯阅读窗口不需要任何网页权限，可以直接表达为：

```js
const { app, session } = require('electron');

app.whenReady().then(() => {
  session.defaultSession.setPermissionRequestHandler(
    (_contents, _permission, decide) => {
      decide(false);
    }
  );
});
```

预期结果是该 session 的权限请求被拒绝，而不是“没有设置，所以等用户选择”。若另一个窗口使用独立 partition/session，默认 session 的处理器并不替它作决定。

确实要允许通知时，决策条件应同时限定权限种类与可信请求来源，并确保每条路径只作一次决定；不应先看到 `notifications` 就批准，再去检查来源。内嵌 frame 也可能涉及请求，顶层窗口地址不能普遍代替实际请求方身份。这里采用全拒绝示例，避免把简短 host 判断写成完整的多 frame 授权方案。

### `<webview>` 不继承一个“天然安全”的结论（建议 11、12）

`<webview>` 有自己的渲染进程和 `webPreferences`，而标签又处在页面 DOM 中，可以被页面脚本动态创建。因此，只核对外层 `BrowserWindow` 并不够。

两项约束分别针对：

1. **弹窗能力**：不需要时不要设置 `allowpopups`。它允许 guest 页面通过 `window.open()` 创建新的窗口。
2. **创建参数**：主进程在宿主 `webContents` 的 `will-attach-webview` 事件中检查实际选项和 `params.src`，不合要求就 `preventDefault()`。

例如图鉴界面只能嵌入一个资料站：创建时应限制资料站 URL，禁止页面指定任意 preload，维持关闭 Node 集成和启用隔离的要求。如果确需 preload，其位置必须来自应用可信路径，而不是 guest 标签自行决定。仅在 HTML 模板里写一次正确属性，不能约束之后脚本创建的标签。

原文也允许用 `WebContentsView` 展示远程内容。这里的知识点不是哪种容器“自动安全”，而是每一个新渲染器都要受到应用自己的内容和能力限制。

## 5. 页面能跳到哪里、能创建什么、能交给操作系统什么

### 导航与新窗口是两个入口（建议 13、14）

导航把现有窗口换成另一个页面；新窗口创建额外的 `webContents`。阻止其一并不自动阻止另一个。

原文给出的对应控制点是：

- `will-navigate`：不需要导航时全部阻止；需要导航时只允许已知范围。
- `setWindowOpenHandler`：不需要额外窗口时返回 `{ action: 'deny' }`，需要时审查目的地址和窗口配置。

URL 判断应使用解析器，而不是裸前缀比较。下面是独立的导航策略函数，只允许一个 HTTPS 来源，也明确拒绝 URL 中的用户名和密码：

```js
function isReaderDestination(value) {
  if (typeof value !== 'string') return false;
  try {
    const url = new URL(value);
    return url.origin === 'https://flora.example'
      && url.username === ''
      && url.password === '';
  } catch {
    return false;
  }
}
```

`https://flora.example/plants` 被允许，`http://flora.example/`、`https://flora.example.untrusted.test/` 和不同端口被拒绝。默认 HTTPS 端口 `:443` 解析后仍是同一 origin，这是 URL 语义，不是漏查。

上述策略允许该来源的所有路径；若应用只允许资料目录，还需要单独定义路径范围。同源也不表示每个页面都具有同一种业务权限。

### `shell.openExternal` 是系统能力，不只是“打开网页”（建议 15）

`openExternal` 把 URI 交给操作系统按协议和文件类型关联进行处理。未知 URI 可能唤起别的本机程序，不能直接转发网页给出的字符串。

比如“打开帮助”只需要一个由应用确定的 HTTPS 地址，就没有理由给页面暴露 `openAnything(url)`。若确需动态外链，也应限定协议、目的站点和用途；`file:`、应用自定义 URI 等不能因为能被 `URL` 解析，就被视为可交给系统的安全链接。

原文的新窗口示例把允许的地址转到外部浏览器，并始终拒绝应用内的新窗口。这里有两次独立判断：**是否创建窗口**和**是否允许外部打开**。拒绝窗口后无条件调用 `openExternal(url)`，只是把未受控入口搬到了另一个地方。

## 6. IPC 与 contextBridge：传递业务能力，而不是传递万能工具

### 主进程核对实际发送 frame（建议 17）

IPC 是不同进程交换消息的机制。主进程执行请求时，权限属于应用，不属于发消息的网页。因此，知道频道名不是授权证明。

原文特别指出，iframe 和子窗口在一些情况下也能发送 IPC。检查窗口“最初打开过哪个 URL”，不能替代检查这条消息的真实发送方。

当前 Security 文档使用 `event.senderFrame`，并按 **`frame.origin`** 判断来源；当前 `WebFrameMain` API 文档也明确给出这个只读属性。它与 `frame.url` 不总相同：`about:blank` 子窗口可能继承来源，不透明来源序列化为字符串 `"null"`。因此，不应把发送 frame 的 URL 再解析出来，就宣称得到了可靠的实际来源。

如果偏好读取只允许资料主窗口的主 frame，可表达为：

```js
function isReaderCaller(event, readerContents) {
  const frame = event.senderFrame;
  return event.sender === readerContents
    && frame !== null
    && frame !== undefined
    && frame === readerContents.mainFrame
    && frame.origin === 'https://flora.example';
}
```

这里每个条件解决不同问题：窗口身份限定这一个应用窗口，主 frame 身份排除其他嵌入 frame，origin 限定当前内容来源，空值检查处理 frame 已不存在的情况。`"null"` 不是某个应该统一信任的网站。

来源合法也不代表参数合法。假设接口是 `setTextScale(scale)`，主进程还应限定允许的数值范围，而不是转发任意配置键或路径。来源、参数、业务授权是相邻但不同的判断。

这个例子以本次所读 `latest` API 为依据，不声称 `frame.origin` 在所有历史版本都存在。维护旧版应用时应对照实际运行时的 API 和类型声明；缺少属性时不能悄悄退回 URL 字符串并声称安全语义等价。

### preload 只桥接窄接口，也不泄漏事件对象（建议 20）

`contextBridge` 负责跨隔离上下文提供受控接口，但不会判断接口本身是不是过宽。公开整个 `ipcRenderer`，或公开任意频道的 `send`、`invoke`、`on`，会把底层通信工具交给页面。

事件订阅还有一个容易遗漏的区别：即使频道固定，直接把页面 callback 交给 `ipcRenderer.on`，页面仍可能收到包含底层 Electron 引用的事件对象。

下面只向页面提供图鉴下载进度，不把 `_event` 转出去：

```js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('fieldGuide', {
  onDownloadProgress(callback) {
    if (typeof callback !== 'function') {
      throw new TypeError('callback must be a function');
    }
    const listener = (_event, percent) => {
      if (Number.isFinite(percent) && percent >= 0 && percent <= 100) {
        callback(percent);
      }
    };
    ipcRenderer.on('guide:download-progress', listener);
    return () => {
      ipcRenderer.removeListener('guide:download-progress', listener);
    };
  }
});
```

页面只得到一个 0–100 的数值和取消订阅函数。频道由应用固定，事件对象没有外泄；取消订阅用于页面不再需要更新时释放监听。它演示接口形状，不代表订阅数量、窗口生命周期等全部工程问题已处理。

## 7. 本地页面与应用二进制也需要边界

### 用自定义协议控制“能读哪些本地资源”（建议 18）

`file://` 在 Electron 中具有额外权限。原文强调，页面一旦出现 XSS，这种广泛本地读取能力会放大影响，因此建议由自定义协议服务本地页面。

自定义协议的意义不是把 `file://` 改名为 `guide://`，而是让应用决定哪些 URL 有响应。例如：

| 请求 | 应用决定 |
|---|---|
| `guide://bundle/index.html` | 返回随包发布的界面 |
| `guide://bundle/reader.js` | 返回随包发布的脚本 |
| `guide://bundle/任意本机路径` | 没有对应资源，拒绝 |
| `guide://other-host/index.html` | 主机不在范围内，拒绝 |

可以用固定资源映射表达边界，或者对目录服务做严格的路径约束。不能把 URL 路径直接拼成本机文件路径，也不能让协议处理器变成任意 URL 的网络代理。

**补充 API 细节：** 当前 `protocol.handle` 接收请求并返回 `Response` 或其 Promise。协议注册属于具体 session；自定义 partition 的窗口需要在对应 session 上注册。若要正确解析相对 URL，需要在 ready 前通过 `registerSchemesAsPrivileged` 配置 standard scheme；只开启真正需要的权限，不能为了“省事”启用 `bypassCSP`。

协议 API 文档记载 Electron 25 起旧的 `register*Protocol`、`intercept*Protocol` 被 `protocol.handle` 取代。应按项目版本使用匹配 API，而不是混拼不同时代的示例。

### Fuses 收紧的是打包后仍能启用的运行能力（建议 19）

Fuse 是打包时修改 Electron 二进制中功能位的机制，不是网页运行时的配置。原文主要提醒审视 `runAsNode`、`nodeCliInspect` 等能力：应用不需要的命令行行为，没有理由永远留着。

**补充 Fuses 文档中的具体取舍：**

- 关闭 `runAsNode` 后不再响应 `ELECTRON_RUN_AS_NODE`，但会影响依赖它的 `child_process.fork`。这不是无代价的统一模板。
- `nodeCliInspect` 决定是否接受 Node 调试相关命令行入口。
- `onlyLoadAppFromAsar` 收窄应用代码查找路径；与 `embeddedAsarIntegrityValidation` 配合，才形成对应的加载与完整性约束。后者文档限定在 macOS、Windows。
- 不使用 `file://` 服务页面时，可考虑关闭 `grantFileProtocolExtraPrivileges`，与自定义协议的选择相呼应。
- `cookieEncryption` 也属于 fuse，但启用后再关闭存在 cookie 存储损坏风险，不能把所有 fuse 都当作随时可反转的布尔偏好。

通常在打包、签名前调整，随后核对成品中的实际值。修改源码配置不等于安装包已采用这些值；关闭没用的能力也不等于修复业务 IPC 里的错误。

## 8. 更新不是最后一次配置，而是持续送达的修复（建议 16）

Electron 应用把运行时一起交付给用户。用户升级了系统浏览器，不表示应用中的 Chromium 和 Node.js 也随之更新。

原文建议积极跟进 Electron 新版，迁移时逐个 major version 对照 Breaking Changes。这样可以区分：是安全默认值改变、API 被替代，还是应用自己的功能依赖旧行为。第三方依赖也需要评估维护状态，不能只升级 Electron 而保留明显失修的关键组件。

从机制上看，升级只有进入实际分发的应用，才把修复交给用户。保持旧运行时并堆叠几个开关，不可能无限替代上游修复。

开发控制台会显示安全警告，原文说明其默认显示与 Electron 二进制名称有关，也提供强制开关。**没有看到警告不等于边界正确**，更不意味着禁用警告解决了问题。

## 9. 合起来理解，而不是把清单当成魔法

以图鉴应用为例，合理的能力路径是：

1. 只加载预期来源的资料，保留 HTTPS、同源策略和 CSP。
2. 资料渲染器没有 Node 集成，preload 与页面隔离，渲染进程受沙箱限制。
3. 权限请求、嵌入页面、导航和新窗口各有独立的限制。
4. 页面只能调用狭窄业务接口，主进程核对实际发送者和请求内容。
5. 本地资源由受限协议提供，打包时关闭不需要的运行能力。
6. 运行时和依赖更新进入最终分发版本。

这些是相互补足的限制，而不是相互替代的证明。HTTPS 不代替 IPC 授权，CSP 不代替沙箱，沙箱不代替主进程校验，升级也不代替应用设计。

## 来源与版本边界

- 主文：[Security](https://www.electronjs.org/docs/latest/tutorial/security)，覆盖前言、一般原则及全部二十项建议。
- 补充：[Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)、[WebFrameMain](https://www.electronjs.org/docs/latest/api/web-frame-main)、[Electron Fuses](https://www.electronjs.org/docs/latest/tutorial/fuses)。
- 补充 API 片段：[protocol](https://www.electronjs.org/docs/latest/api/protocol)，主要采用 session 归属、scheme 注册、`protocol.handle` 及旧 API 的版本说明。

`latest` 是滚动文档。本文所述默认值时间点来自主文；沙箱 preload 和 frame origin 以本次查阅的当前官方说明为准，不能原样套到所有旧版本。本文是阅读笔记，不是某个应用的安全验收结论。
