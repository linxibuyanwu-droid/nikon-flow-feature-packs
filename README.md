# Nikon Flow 功能包 / Nikon Flow Feature Packs

本仓库用于发布适用于 **Nikon Flow Android 端** 的已签名 `.nflowpack` 功能包（**非商用开源生态配套，不含 Nikon 官方商业 SDK、原厂固件 `Z_30_0120.bin` 或任何私钥**）。

---

## 原作者与上游开源致谢（重要声明）

**`wl_builder`（WL 构建器功能包）是对开源项目 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)（维护者与贡献者：`RealCaCl2` / Wonder Lantern Z30 contributors）的移动端构建器移植与封装成果，并非本仓库原创核心构建算法。**

- **上游原仓库**：[https://github.com/WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)
- **原版许可证遵循**：
  - 上游原创代码与文档：**MIT License**（`Copyright (c) 2026 Wonder Lantern Z30 contributors`）；
  - 白盒色彩引擎相关文件（`whitebox_fc.py`、`nonfc_ops.py`、`whitebox_compiler.py` 等）：**MIT Non-Commercial（MIT-NC，仅限非商用）**；
  - 部分功能模块（声音 / 菜单 / LUT 等）：**Wonder Lantern Community License**（详见上游仓库 `THIRD_PARTY_NOTICES.md` 与 `licenses/`）；
  - 第三方软件及尼康官方固件/资源不因上述许可证获得再许可；本功能包**仅用于个人学习与非商用用途**。

---

## 已发布功能包

| 功能包 | 版本 | 体积 | 说明 | 校验值 |
| --- | --- | --- | --- | --- |
| **`NikonFlow-wl_builder-v1.2.9.nflowpack`** | `v1.2.9` | `26.61 MB` | **WL 构建器功能包**（基于 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30) 移植，**非商用**）：升级 `wl_runner.py` 复用单一 Keystone ARM 引擎（修复二次构建崩溃）、逐汇编响应取消、实时汇报 `[1/2]`/`[2/2]` 构建进度并持久化 `WL_ASM_CACHE`（同版本二次构建大幅提速）；内置嵌入式 Python 3.12（`DT_SONAME`、`PyEval_SaveThread`、`dynload` 43/43 与 `numpy` 19/19 `RUNPATH` 修复）、`libkeystone.so`、注入器与上游 `cloud_np3` / `builtin_luts.zip` 资产。**不含 `Z_30_0120.bin` 原厂固件。** | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| **`NikonFlow-watermark-v1.2.0.nflowpack`** | `v1.2.0` | `19.55 MB` | **水印功能包**：**135 款**已校验 EXIF 全字符字体（剔除 `Adobe Blank` 等 3 款不可用字体，新增 `Cinzel`、`Cormorant Garamond`、`DM Sans`、`Inter`、`JetBrains Mono`、`Montserrat`、`Oswald`、`Playfair Display`、`Poppins`、`Space Mono`、`Great Vibes`、`Dancing Script` 12 款 SIL OFL 字体及官方 `OFL.txt`）、**16 个** Tabler MIT 相机/取景 SVG 图标、**564/564 唯一模板**（压缩省 `381.8 KB`，修复 `size=0.004` 越界与 16 组重复），`0` 个 `.NP3` / `0` 个 `.bin`。 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |

> 注：`wl_builder v1.2.9` 推荐配合 **Nikon Flow Android 端 `v5.3.86`（`versionCode = 683`）及以上**使用；`watermark v1.2.0` 兼容 **`versionCode >= 229`** 全版本；历史版本（`wl-builder-v1.2.8`、`wl-builder-v1.2.5`、`wl-builder-v1.2.3`、`watermark-v1.1.0`）保留在 Releases 中。`NikonFlow-filters-v2.3.0.nflowpack` 因含 162 套独立 `.NP3` 云创文件，未在本公开仓库发布。

## 安装方法

1. **App 内直拉（推荐）**：打开 **Nikon Flow（`v5.3.85` 及以上）→ 设置 → 功能包管理 → 从仓库检查并拉取最新功能包**，一键校验并导入；
2. **手动导入**：从右侧 **Releases**（或 [Nikon Flow 下载中心](https://linxibuyanwu-droid.github.io/)）下载对应 `.nflowpack` 文件到手机，在 **设置 → 功能包管理 → 加载下载好的功能包（可多选）** 选择导入；
3. 替换升级 `wl_builder` 后请彻底关闭并重启 App；构建 `WL.PATCH` 时，请自行准备尼康官方原厂 **`Z_30_0120.bin`** 并在 App 内首次选择记忆路径。
