# AGENTS.md — Coding Guidelines for AI Agents

> **Project**: EasyEDA Pro Extension — WebSocket API Gateway
> **Purpose**: Bridge between AI coding tools (Claude Code, OpenCode, etc.) and EasyEDA Pro desktop client.

---

## Build / Lint / Package Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies (Node >=20.17.0 required) |
| `npm run compile` | Bundle source via esbuild → `./dist/` |
| `npm run lint` | Run ESLint (checks only) |
| `npm run fix` | Run ESLint with auto-fix |
| `npm run build` | Compile + package into `.eext` file at `./build/dist/` |

**No test framework configured.** Verify changes manually via `npm run lint` and `npm run build`.

---

## Project Structure

```
src/
  index.ts          # Single entry point — all extension logic lives here
build/
  packaged.ts       # Packages compiled output into .eext zip
  dist/             # Output: packaged .eext files
config/
  esbuild.common.ts # Shared esbuild config
  esbuild.prod.ts   # Production build script (supports --watch)
extension.json      # EasyEDA extension manifest (menus, activation events)
```

**Key constraint**: Source is a single `src/index.ts`. The esbuild config bundles to IIFE format for the EasyEDA runtime. Do not add separate entry points without updating `config/esbuild.common.ts`.

---

## Code Style

### Formatting (enforced by ESLint + EditorConfig)

- **Indentation**: Tabs (not spaces)
- **Quotes**: Single quotes (`'string'`)
- **Semicolons**: Always
- **Line endings**: LF (Unix)
- **Trailing commas**: Yes (ES5 style)

### Imports

```typescript
// ✅ Node built-ins with node: prefix
import path from 'node:path';
import process from 'node:process';

// ✅ External packages
import fs from 'fs-extra';
import JSZip from 'jszip';

// ✅ JSON imports (resolveJsonModule enabled in tsconfig)
import * as extensionConfig from '../extension.json';

// ❌ Avoid: import * as fs from 'node:fs' — use default import for fs-extra
```

### TypeScript

- **Strict mode enabled**: `strict`, `strictNullChecks`, `noImplicitAny`, `useUnknownInCatchVariables` are all ON
- **Target**: ESNext with DOM lib
- **Module**: CommonJS (esbuild handles bundling)
- **Types**: Prefer explicit types for function params/returns; avoid `any`
- **Interfaces**: Define at module level for message types (see `BridgeMessage`)

```typescript
// ✅ Explicit interface for message types
interface BridgeMessage {
	type: 'execute' | 'ping' | 'pong' | 'handshake' | 'result' | 'error';
	id?: string;
	// ...
}

// ✅ Type guard with assertion
function testUuid(uuid?: string): uuid is string { /* ... */ }

// ❌ Avoid: @ts-expect-error, as any, @ts-ignore
```

### Naming

| Element | Convention | Example |
|---------|------------|---------|
| Constants (module-level) | `SCREAMING_SNAKE_CASE` | `PORT_START`, `HEARTBEAT_INTERVAL_MS` |
| Variables | `camelCase` | `currentPort`, `handshakeVerified` |
| Functions | `camelCase` | `scanAndConnect`, `tryConnectToPort` |
| Interfaces | `PascalCase` | `BridgeMessage` |
| Timers | `camelCase` + type suffix | `retryTimer`, `heartbeatTimer` |

### Error Handling

```typescript
// ✅ Catch with typed error (useUnknownInCatchVariables is on)
catch (err: unknown) {
	console.error('[API-Gateway] Failed:', err instanceof Error ? err.message : String(err));
}

// ✅ Silent catch when cleanup is best-effort
try {
	eda.sys_WebSocket.close(WS_ID);
}
catch { /* ignore */ }

// ❌ Avoid: empty catch blocks without comment
catch {}
```

### Comments

- Use `// ─── Section Headers ───` for logical sections
- JSDoc for exported functions and complex internal functions
- Inline comments in Chinese are acceptable (team convention)

---

## Pre-commit Hooks

- **simple-git-hooks** + **lint-staged** configured
- On commit: `eslint --fix` runs on all staged files
- Do NOT bypass hooks unless explicitly requested

---

## Architecture Notes

### EasyEDA Runtime APIs

The extension runs inside EasyEDA's browser-like environment. Key globals:
- `eda.sys_WebSocket` — WebSocket management (`register`, `send`, `close`)
- `eda.sys_Message` — Toast notifications (`showToastMessage`)
- `eda.sys_I18n` — Internationalization (`text`)
- `eda.sys_Dialog` — Dialogs (`showInformationMessage`)

**These are NOT browser APIs.** They are EasyEDA-internal. Do not attempt to polyfill or replace with standard WebSocket.

### Extension Lifecycle

- `activate()` → called on startup (`onStartupFinished` event)
- `deactivate()` → called on extension unload (cleanup)
- Menu functions (`reconnect`, `about`) → exported and registered via `extension.json`

---

## Common Pitfalls

1. **Do not add test files** — no test runner configured. Use `npm run lint` + `npm run build` for validation.
2. **Do not change bundle format** — IIFE format is required by EasyEDA extension loader.
3. **Do not use browser `fetch` for HTTP** — EasyEDA webview enforces mixed-content blocking. Use WebSocket only.
4. **JSON import must use namespace import** — `import * as config from '../extension.json'` (not default import).
5. **Pre-commit lint is enforced** — `npm run fix` before committing to avoid hook failures.

---

## When Making Changes

1. Edit `src/index.ts` (only source file)
2. Run `npm run lint` to check
3. Run `npm run build` to verify packaging
4. Check `./build/dist/` for the generated `.eext` file

**Keep changes minimal and focused.** This is a small, single-purpose extension.

---

## EasyEDA API Bridge — AI Agent 使用指南

本项目包含 `skills/easyeda-api/` 目录，提供 EasyEDA Pro API 的完整参考文档和 WebSocket Bridge Server，使 AI Agent 能在运行中的嘉立创EDA 专业版内执行代码。

### 架构

```
┌──────────┐   HTTP/WS     ┌────────────────┐   WebSocket    ┌──────────┐
│ AI Agent  │ ◄───────────► │  Bridge Server  │ ◄───────────► │  EasyEDA  │
│(CodeArts) │  Port Range   │  (Node.js)      │  Port Range   │  (Client) │
└──────────┘  49620-49629   └────────────────┘  49620-49629   └──────────┘
```

### 启动 Bridge Server

```bash
# 1. 安装依赖（首次）
cd skills/easyeda-api && npm install

# 2. 检查是否已有 Bridge 在运行
# PowerShell:
$BRIDGE_PORT = $null; for ($port = 49620; $port -le 49629; $port++) { try { $r = Invoke-RestMethod -Uri "http://localhost:$port/health" -TimeoutSec 1 -ErrorAction SilentlyContinue; if ($r.service -eq 'easyeda-bridge') { $BRIDGE_PORT = $port; break } } catch {} }
if ($BRIDGE_PORT) { Write-Output "Bridge already running on port $BRIDGE_PORT" }

# 3. 如果没有运行，启动 Bridge Server（后台）
# PowerShell:
Start-Process -NoNewWindow -FilePath "node" -ArgumentList "skills/easyeda-api/scripts/bridge-server.mjs"
Start-Sleep -Seconds 2

# 4. 确认启动成功
# PowerShell:
for ($port = 49620; $port -le 49629; $port++) { try { $r = Invoke-RestMethod -Uri "http://localhost:$port/health" -TimeoutSec 1 -ErrorAction SilentlyContinue; if ($r.service -eq 'easyeda-bridge') { Write-Output "Bridge running on port $port, EDA connected: $($r.edaConnected)"; break } } catch {} }
```

### EDA 连接前提

嘉立创EDA 专业版必须已安装 **Run API Gateway** 扩展（`run-api-gateway.eext`），并在扩展管理器中勾选 **允许外部交互** 和 **显示在顶部菜单**。扩展加载后会自动扫描端口并连接 Bridge。

下载地址：https://ext.lceda.cn/item/oshwhub/run-api-gateway

### 执行代码

```bash
# PowerShell: 在 EDA 中执行代码
Invoke-RestMethod -Uri "http://localhost:49620/execute" -Method POST -ContentType "application/json" -Body '{"code": "return await eda.dmt_Project.getCurrentProjectInfo();"}'
```

### 常用 HTTP API

| 端点 | 方法 | 说明 |
|------|------|------|
| `/health` | GET | 健康检查，返回 `{ service, edaConnected, activeWindowId, ... }` |
| `/eda-windows` | GET | 列出所有已连接的 EDA 窗口 |
| `/eda-windows/select` | POST | 选择活跃窗口 `{ "windowId": "..." }` |
| `/execute` | POST | 执行代码 `{ "code": "...", "windowId?": "..." }` |

### 代码执行上下文

所有代码在 EasyEDA Pro 的浏览器运行时中执行：

```javascript
async function(eda) {
  // eda 是全局 EDA API 对象
  // 必须使用 return 返回结果
  // console.log 输出不会被捕获
  // 没有 Node.js API（fs, path 等）
}
```

### 坐标单位（关键）

| 域 | 单位 | 换算 |
|----|------|------|
| **PCB** | 1mil | 1mm ≈ 39.37 units |
| **原理图** | 0.01inch (10mil) | 1mm ≈ 3.937 units |

### API 参考文档

完整 API 参考在 `skills/easyeda-api/references/` 目录：
- `references/_index.md` — 所有类/枚举/接口总索引
- `references/_quick-reference.md` — 所有方法签名快速参考
- `references/classes/` — 120 个类文档
- `references/enums/` — 62 个枚举文档
- `references/interfaces/` — 70 个接口文档
- `references/types/` — 19 个类型别名文档

### 常见操作示例

```javascript
// 获取当前工程信息
return await eda.dmt_Project.getCurrentProjectInfo();

// 获取所有板子
return await eda.dmt_Board.getAllBoardsInfo();

// 获取当前文档信息
return await eda.dmt_SelectControl.getCurrentDocumentInfo();

// 显示提示
eda.sys_Message.showToastMessage("操作完成！");

// 搜索器件
return await eda.lib_Device.search("STM32");
```
