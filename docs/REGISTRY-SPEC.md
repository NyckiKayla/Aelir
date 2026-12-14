# 主仓索引规范

本仓 `Aelir` 是项目的**聚合索引仓**：只登记各个子仓（编译器、引擎、内核移植线、UI 等）的位置、角色和固定指针，**不在本仓存放任何子项目源码本体**。源码全部在各自独立的子仓里，通过 git submodule 挂到本仓对应路径。

## 1. 文件职责

| 文件 | 职责 | 是否权威 |
|---|---|---|
| `registry.json` | 机器可读的注册表，所有子仓条目的唯一权威来源 | 是 |
| `README.md` | 人读索引表，由 `registry.json` 派生，不手写额外条目 | 否（展示镜像） |
| `.gitmodules` | submodule 挂载的 git 配置，与 `registry.json` 中 `mount = submodule` 的条目一一对应 | 是（git 层） |

改子仓登记信息，先改 `registry.json`，再同步 `README.md` 展示表；不要反过来只改 README。

## 2. `registry.json` 顶层字段

| 字段 | 类型 | 含义 | 约定 |
|---|---|---|---|
| `schema` | 字符串 | 注册表格式版本 | 当前 `aelir-registry/1`；格式不兼容升级时递增 |
| `project` | 字符串 | 项目名 | `Aelir` |
| `description` | 字符串 | 本仓定位一句话 | 说明这是索引仓、不存源码 |
| `license` | 字符串 | 本仓适用许可 | 许可代号，如 `AL-2.6` |
| `modules` | 数组 | 子仓条目列表，见第 3 节 | 顺序按层级/依赖排列 |

## 3. 条目字段（`modules[]`）

| 字段 | 类型 | 必填 | 含义与取值约定 |
|---|---|---|---|
| `id` | 字符串 | 是 | 短标识，小写、连分词；与 `path` 一致，如 `stage0` |
| `path` | 字符串 | 是 | 本仓内挂载路径，与 submodule 目录相同 |
| `repoSsh` | 字符串 | 是 | SSH 远端地址，供 git 克隆/推送 |
| `repoHttp` | 字符串 | 是 | HTTPS 远端地址，供浏览器展示 |
| `role` | 字符串 | 是 | 角色分类，见第 4 节枚举 |
| `title` | 字符串 | 是 | 中文名，一句话点明是什么 |
| `description` | 字符串 | 是 | 定位与职责说明，一两句 |
| `layer` | 整数 | 是 | 自举/层级序号；自举起点为 0，向上递增 |
| `mount` | 字符串 | 是 | 挂载方式，当前仅 `submodule` |
| `license` | 字符串 | 是 | 该子仓适用许可代号 |
| `pointer` | 字符串 | 是 | 子仓固定 commit 全哈希（40 位 SHA-1 或 64 位 SHA-256，与子仓对象格式一致） |
| `status` | 字符串 | 是 | 健康状态，见第 4 节枚举 |
| `tests` | 字符串 | 否 | 测试摘要，如 `13 通过 / 0 失败`；无测试用例留空字符串 |
| `language` | 字符串 | 否 | 主要语言，如 `asm`、`aelir`、`c` |
| `dependsOn` | 数组 | 是 | 依赖的其他条目 `id` 列表；无依赖为空数组 |

## 4. 枚举取值

**`role`（角色）**

| 取值 | 含义 |
|---|---|
| `compiler` | 编译器 / 自举工具链 |
| `engine` | 浏览器 / 渲染 / 引擎本体 |
| `kernel` | 内核或系统移植线 |
| `ui` | 外壳 / 组件 / 共享 UI 地基 |
| `docs` | 规范、文档、设计稿 |
| `tooling` | 构建、对拍、打包等辅助工具 |

**`status`（健康状态）**

| 取值 | 含义 |
|---|---|
| `passing` | 回归通过 |
| `failing` | 回归有失败 |
| `blocked` | 未接入 / 阻塞中 |
| `unknown` | 尚未验证 |

**`mount`（挂载方式）**

| 取值 | 含义 |
|---|---|
| `submodule` | git submodule，源码在独立子仓 |

## 5. 新增一个子仓的流程

1. 在 GitHub 建好独立子仓，源码按该子仓自己的规范组织。
2. 本仓根目录执行 `git submodule add <repoSsh> <path>`，生成 `.gitmodules` 条目。
3. 在 `registry.json` 的 `modules` 里按第 3 节补一条登记，`pointer` 填子仓当前 HEAD 全哈希。
4. 在 `README.md` 索引表补一行展示（与 `registry.json` 对齐）。
5. 提交本仓：先子仓就位，再提交主仓的 submodule 指针与登记条目。

## 6. 指针更新规则

- `pointer` 记录主仓锁定的子仓 commit，不跟踪子仓分支移动。
- 子仓有新提交后：进入子仓确认回归通过，回到本仓 `git add <path>`，把指针前进到新 commit，并同步 `registry.json` 的 `pointer` 与 `status` / `tests`。
- 不得在主仓内直接改子仓文件；改动一律回到对应子仓提交。

## 7. 命名与边界

- 挂载路径全小写、单词用连字符；`id` 与 `path` 保持一致。
- 主仓只放索引、规范和展示文档；子仓源码、产物、二进制、字体、构建输出一律不进主仓。
- 许可以各子仓 `LICENSE` 为准；本仓 `license` 字段只记录代号。
