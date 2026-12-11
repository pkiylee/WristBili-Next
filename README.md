# WristBili NEXT

基于 [Velvetine13245/WristBili](https://github.com/Velvetine13245/WristBili) 修改的分支版本，面向小米手环 9 Pro 的 B 站快应用（Vela / QuickApp）。当前发布版本：**v0.0.5-NEXT**（包名 `com.example.band.bilibili.next`，336×480 矩形屏）。

## 开源许可

**本项目及上游项目均采用 GNU Affero General Public License v3.0 (AGPL-3.0) 开源。**

- 许可证全文：[LICENSE-AGPL-3.0](./LICENSE-AGPL-3.0)
- 上游项目：[github.com/Velvetine13245/WristBili](https://github.com/Velvetine13245/WristBili) — Copyright (C) Velvetine13245，以 AGPL-3.0 发布
- 本分支版权：Copyright (C) 2026 pkiylee，以 AGPL-3.0 发布

依据 AGPL-3.0：

- **第 4、6 条**：完整对应源代码与许可证在本仓库公开；
- **第 5 条**：本分支相对上游的修改内容在 [`MODIFICATIONS.md`](./MODIFICATIONS.md) 中逐条列明并注明日期，未删除上游的任何版权与许可声明；
- **第 13 条**：联网服务端源码在 [`server/`](./server) 目录公开。

## 仓库结构（重要：本分支的特殊情况）

本分支最初是在**上游发布的 RPK 上直接修改**的，未保留与发布包逐字节对应的 `.ux` 源码工程。为满足 AGPL 源码可得性要求，本仓库同时提供三部分材料，确保第三方可生成、安装、运行并修改本分支作品：

| 目录 | 内容 | 说明 |
| --- | --- | --- |
| `UPSTREAM-SOURCE.zip` | 上游 WristBili v3.1.0 完整源码（184 文件） | 原样保留，版权与许可证声明未删改；作为 fork 基线 |
| `RELEASE-RPK-UNPACKED.zip` | 本分支发布包 `WristBili NEXT v0.0.5-NEXT` 的解包内容（149 文件） | 即与本分支发布 RPK **直接对应**的内容：`manifest.json`、`app.js`、各页面 js bundle、`common/`、`components/`、`META-INF/` |
| `MODIFICATIONS.md` | 相对上游的修改清单 | 含日期，满足第 5 条 |
| `server.zip` | 配套中转服务端源码（Node.js） | 满足第 13 条，若部署联网服务须一并提供 |

> 后续计划：将修改逐步回移植为完整 `.ux` 源码，使仓库源码与发布 RPK 精确对应；回移植完成后更新本说明。


## 关于两个源码压缩包

为便于在手机上浏览与上传，两个较大的源码目录以 zip 形式提供：

- `UPSTREAM-SOURCE.zip` — 解压后为 `UPSTREAM-SOURCE/` 目录（上游 WristBili 源码基线）；
- `RELEASE-RPK-UNPACKED.zip` — 解压后为 `RELEASE-RPK-UNPACKED/` 目录（本分支发布 RPK 的解包内容）；
- `server.zip` — 解压后为 `server/` 目录（配套中转服务端源码）。

两者内容与原目录完全相同，下载解压后即为完整源码，第三方可据此生成、安装、运行并修改本作品。

## 修改说明

详见 [`MODIFICATIONS.md`](./MODIFICATIONS.md)。摘要：

- 包名 `...lite` → `...next`，名称 `WristBili` → `WristBili NEXT`，版本 `2.1.0` → `0.0.5-NEXT`；
- 新增 `system.file` 权限、替换应用图标；
- 移除漫画相关页面与部分开屏图（29 页 → 25 页）；
- 新增自建服务端地址与 AI 视频总结接口。

## 源代码地址与版本对应

- **本分支仓库**：https://github.com/pkiylee/WristBili-Next（请设为 Public）
- **上游仓库**：https://github.com/Velvetine13245/WristBili
- **版本对应**：tag v0.0.5-NEXT ↔ 发布包 `WristBili_NEXT_v0.0.5-NEXT.rpk`

> 每个发布 RPK 都应能在仓库中找到与之对应的源码/解包内容（用 tag 对应），这是第 4 条的核心要求。

## 构建方式

```bash
# 解包内容即发布包内容，可直接重新打包为 RPK
cd RELEASE-RPK-UNPACKED
zip -r ../WristBili_NEXT_v0.0.5-NEXT.rpk .

# 或用 AIoT-IDE 打开 UPSTREAM-SOURCE/ 作为基线，应用 MODIFICATIONS.md 的改动后打包
# 手环端为 336×480 矩形屏；调试包 *.debug.rpk，发布包 *.release.rpk
```

服务端：

```bash
unzip server.zip && cd server
npm install       # 无第三方依赖时可跳过
node server.js    # 默认监听 3000，可用 PORT 环境变量修改
```

## 安装

将 RPK 通过快应用调试器或手环快应用安装工具安装到小米手环 9 Pro。

## 联网服务说明（第 13 条）

本应用可能连接自建服务端以进行视频拆帧/中转。任何通过网络与该服务端交互的用户，都有权获得对应源码；本仓库 `server.zip`（解压后为 `server/` 目录）已公开全部服务端源码。请使用官方/公开或自行部署的服务端，勿使用未公开源码的第三方服务。

## 联系方式

- 分支维护者：1692597988@qq.com
- 上游作者：Velvetine13245（[GitHub](https://github.com/Velvetine13245)）

---

### 组件归属声明

本项目中源自上游 WristBili 的代码、图标、设计版权归 Velvetine13245 所有，依 AGPL-3.0 授权使用；分支新增部分依同一协议开源。B 站相关 API 仅用于个人设备学习与研究，与哔哩哔哩官方无关。
