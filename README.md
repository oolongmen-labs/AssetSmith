# AssetSmith · 资源铁匠

**只装客户端**的补资源工具：启动时读一份远端 JSON 清单，玩家按一下按钮，只把「缺失」和「内容不同」的文件补上（资源包、光影、配置、模组都行）。

> 前身是彩虹市整合包里的「彩虹市：资源助手」（`caihongcity-assets`），2026-12-26 独立成仓并改名为 AssetSmith。
> 功能与配置语义不变，**标识全换**：mod id `assetsmith`、包名 `net.oolongmen.assetsmith`、配置目录 `config/assetsmith/`、
> 命令 `/assetsmith`。旧模组不升级、不共存。

## 基本信息

| 项目 | 值 |
| --- | --- |
| 名称 | AssetSmith（资源铁匠） |
| Mod ID | `assetsmith` |
| 包名 | `net.oolongmen.assetsmith` |
| 类型 | 纯客户端（`environment: client`） |
| 当前版本 | 0.1.0 |
| 许可 | MIT |
| 依赖 | Fabric Loader ≥ 0.16.10、Fabric API、Minecraft 1.20.1、Java 17 |

## 它做什么

- 启动只拉清单（几 KB），**不自动下载任何资源**；资源由玩家点「同步资源」触发
- **开箱可用**：`manifest_url` 留空时自动读取本仓库的示例清单 [`examples/manifest.json`](examples/manifest.json)（一条真实可下的 Modrinth 资源包），填了自己的链接就以你的为准
- 比对用 SHA-1，一致的文件一个字节都不动
- 下载先写 `.part`，校验长度与哈希通过才替换；覆盖前按配置留 `.bak`
- **永远只写当前版本文件夹**（`.minecraft/versions/<版本>/`，未开隔离即 `.minecraft/`）：`..`、绝对路径、盘符一律拒绝，这条不可配置、不能关
- 合规范围默认是「所有目录 + 所有后缀」；不合规只是提示，不拦下载
- 装了《模组菜单》可直接在游戏里改配置；没装就从界面右上「设置」进

## 三个入口

| 入口 | 说明 |
| --- | --- |
| 标题屏幕左下角「资源助手」按钮 | 未进世界也能补资源 |
| 物品栏界面左下角「资源助手」按钮 | 玩着的时候随手开 |
| 命令 `/assetsmith` | 打开界面；`/assetsmith sync` 打开并立即下载默认勾选项 |

按钮用 `fabric-screen-api-v1` 的 `AFTER_INIT` 挂，不写 Mixin；纵向位置 `height - 46`（底边 `height - 26`），避开原版左下角那行客户端版本号。

## 配置

`config/assetsmith/config.json`（相对当前游戏目录；版本隔离开启时就是 `versions/<版本>/`）。
全部键都能在《模组菜单》或界面「设置」（三页）里改，保存即生效。

**常用**

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `manifest_url` | 空 | 清单 JSON 地址；**为空时用内置示例清单**（本仓库 `examples/manifest.json`），填了就用你填的 |
| `public_key` | 空 | 清单签名公钥（X.509 base64）；留空＝不验签，填了就一定验 |
| `startup_mode` | `manifest_only` | `manifest_only` 只拉清单 / `check_only` 拉清单并自动比对（不下载）/ `manual` 都不做 |
| `language` | `zh_cn` | 界面语言 `zh_cn` / `en_us` |

**网络与下载**

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `threads` | `3` | 并发下载数，1–8 |
| `timeout_seconds` | `20` | 连接/读取超时，5–600 |
| `max_retries` | `3` | 单条失败重试次数，1–10 |
| `retry_backoff_ms` | `600` | 重试退避基数（第 n 次等 n×该值，上限 10s） |
| `proxy_url` | 空 | HTTP 代理，如 `http://127.0.0.1:7890`；空＝直连 |
| `backup_before_overwrite` | `true` | 覆盖前备份 |
| `backup_keep` | `1` | 备份份数：0 不备份、1 单个 `.bak`、>1 带时间戳 `.bak.时间` 并只留最近 N 份 |
| `cleanup_part` | `true` | 启动时清理过期残留 `.part` |
| `part_keep_days` | `7` | 残留 `.part` 保留天数，0＝全清 |

**安全与界面**

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `allowed_dirs` | 空 | 合规目录前缀；**空＝整个版本文件夹都合规**。填了之后不在其中的项标 ⚠（仍可下载） |
| `allowed_extensions` | 空 | 合规后缀；**空＝所有后缀都合规**。填了之后不在其中的项标 ⚠（仍可下载） |
| `allow_mods` | `true` | 关掉后 `mods/` 一律标 ⚠（仍可下载，但会先提示） |
| `open_key` | 空 | 打开界面的按键，写 `K`、`F7`、`right_shift` 都行；空＝未绑定（仍可在原版按键绑定里设） |
| `show_same` | `false` | 列表是否显示 `[一致]` 项 |
| `show_skipped` | `false` | 列表是否显示 `[跳过]`（版本不适用）项 |
| `max_rows` | `12` | 列表行数，4–30 |
| `remove_unknown` | `false` | 预留：清单外文件是否清理，当前不启用 |

## 清单格式

```json
{
  "version": "2026-12-12.1",
  "base_url": "https://assets.example.com/",
  "files": [
    {"path": "resourcepacks/example-pack-1.20.1.zip", "name": "example-pack-1.20.1.zip",
     "url": "9f3c1a2b.zip", "sha1": "6702…40位…", "size": 200000, "mc": ["1.20.1"]}
  ]
}
```

- `path`：目标位置，相对当前游戏目录。以 `/` 结尾表示目录，此时必须给 `name`
- `name`：可选，**清单里的名字优先于 URL 里的名字**（CDN 用哈希名、本地用可读名）
- `url`：可选，相对 `base_url` 或写绝对地址；省略时按 `path` 拼
- `sha1`：必填，40 位小写十六进制；缺了整份清单拒绝
- `size`：可选，给了就多校验一次长度
- `mc`：可选，适用版本列表；与本机不符的条目直接跳过

最小示例与逐字段说明见 [`examples/README.md`](examples/README.md)。

## 清单签名

清单里的 `sha1` 也是清单给的，所以能改清单的人可以顺手把 `path` 指向 `mods/xxx.jar`——哈希拦不住。签名解决的是「这份清单确实由我发布」。

- 服务端：`java AssetsHost.java keygen --out priv.key` 生成一对 Ed25519 密钥，私钥留在服务器，公钥贴进客户端
- 发布：`scan`/`serve` 带 `--sign-key priv.key`，会额外产出 `manifest.json.sig`（对清单原始字节签名，64 字节 base64）
- 客户端：`public_key` 填公钥后，先拉 `<manifest_url>.sig` 验签，通过才解析；`.sig` 缺失或验不过直接报错，不加载清单
- 换钥要改客户端配置（ModMenu 里填也行），旧签名立即失效

## 清单托管：`tools/assets-host`

单文件、零依赖，JDK 17 直接跑：

```bash
# 只生成清单，交给 Nginx / 任何静态服务托管
java tools/assets-host/AssetsHost.java scan --dir ./assets --base-url https://assets.example.com/ --out ./manifest.json --mc 1.20.1

# 自己起一个只读 HTTP（8099），清单每次请求现算
java tools/assets-host/AssetsHost.java serve --dir ./assets --listen 8099
```

参数、目录约定、签名与 `serve` 行为见 [`tools/assets-host/README.md`](tools/assets-host/README.md)。

## 界面状态

`[缺失]` 本地没有；`[不同]` 哈希不一致；`[一致]` 不动；`[跳过]` 本机版本不适用；
前缀 `⚠` 表示不合规（仅提示）。越过版本文件夹的条目根本不会出现在列表里，只在底部报「已拒绝 N 条」。

`mods/` 下新下载的文件要**重启游戏**才生效，完成后界面会提示。

## 边界

- 不做内容审查，内容可信度取决于托管方（建议只在 HTTPS 上放清单，并开启签名）
- 支持断点续传：中断后保留 `<文件名>.part`，下次从这个长度用 `Range` 接着下（服务器不支持 Range 时自动从头重来）；文件下完但哈希不符才删掉重下
- 不改 `options.txt`：资源包下载后仍需在游戏里手动启用

## 五分钟跑通

仓库自带一份可直接跑的最小资源 `tools/assets-host/example/`：

```bash
cd tools/assets-host
java AssetsHost.java serve --dir ./example --listen 8097
```

客户端把 `manifest_url` 填成 `http://<服务器IP>:8097/manifest.json`，开界面 → 勾选 → 下载，
文件应出现在 `versions/<版本>/resourcepacks/sample.txt`。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
./gradlew build
# 产物：build/libs/assetsmith-0.1.0.jar（随仓库入库，直接可装）
```

---

## English

AssetSmith is a **client-only** Fabric mod for Minecraft 1.20.1 that keeps a modpack's local files in sync with a
remote JSON manifest: it fetches the manifest at startup, then — only when the player presses the button — fills in
files that are **missing** or **changed** (resource packs, shaders, configs, mods). Comparison is SHA-1; identical
files are never touched. Downloads go to `<file>.part` first and are only moved into place after length/hash checks.

Optional Ed25519 manifest signing (`public_key` in config, `--sign-key` in the host tool) protects against a tampered
manifest pointing `path` at `mods/`. All writes are confined to the current version folder — `..`, absolute paths and
drive letters are rejected unconditionally.

| Item | Value |
| --- | --- |
| Mod ID | `assetsmith` |
| Package | `net.oolongmen.assetsmith` |
| Config | `config/assetsmith/config.json` |
| Command | `/assetsmith`, `/assetsmith sync` |
| Build | `./gradlew build` → `build/libs/assetsmith-0.1.0.jar` |

Manifest format and the hosting tool are documented in [`examples/README.md`](examples/README.md) and
[`tools/assets-host/README.md`](tools/assets-host/README.md).

## 变更记录（仅中文）

- 2026-12-26：从 [CaihongCity](https://github.com/oolongmen-labs/CaihongCity) 的 `caihongcity-assets` 模块独立成仓并改名为 **AssetSmith（资源铁匠）**：mod id `caihongcity_assets` → `assetsmith`、包名 `com.caihongcity.assets` → `net.oolongmen.assetsmith`（主类 `CaihongAssets` → `Assetsmith`）、配置目录 `config/caihongcity-assets/` → `config/assetsmith/`、产物 `caihongcity-assets-*.jar` → `assetsmith-*.jar`、客户端命令 `/caihong assets [sync]` → `/assetsmith [sync]`、按键分类与界面标题 key 一并改名；示例清单与托管工具 `tools/assets-host` 随迁，默认清单地址改指本仓库 `examples/manifest.json`。功能、配置键、清单格式、签名机制均未改动。
