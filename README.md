# Nikon Flow 功能包 / Nikon Flow Feature Packs

本仓库用于发布适用于 **Nikon Flow Android 端** 的已签名 `.nflowpack` 功能包（**非商用开源生态配套，不含 Nikon 官方商业 SDK、原厂固件 `Z_30_0120.bin`、受版权保护的 `.NP3` 云创文件、原始网络人像照片或任何私钥**）。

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

## 非营利用途、色彩偏差与下架联系

Nikon Flow 功能包用于非营利的摄影学习和交流。第三方配方、图片、字体、图标、模型和代码的权利归各自权利人所有。各项素材请按对应的许可与署名说明使用。

- **滤镜**。项目对部分色彩配方进行采样和拟合，制作 33³ 查找表。受插值、输入色彩空间、曝光和白平衡影响，转换结果与相机直出或桌面显影可能存在色差。请保留原片。这里描述的是转换方式，实际可下载内容以 Releases 为准。
- **水印**。节日、节气图案与文字模板由项目制作。字体、图标及其他第三方素材请查阅对应版本随附的许可文件。

如发现侵权、署名遗漏或需要下架，请通过 [GitHub Issues 联系维护者](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/issues/new)，注明功能包、版本、条目、原作链接及希望处理的方式。维护者将核查并视情况更正、替换或下架。请勿在公开留言中上传身份证件、合同或私人照片。

## 已发布功能包

| 功能包 | 版本 | 体积 | 说明 | 校验值 |
| --- | --- | --- | --- | --- |
| **`NikonFlow-wl_builder-v1.2.10.nflowpack`** | `v1.2.10` | `26.61 MB` | **WL 构建器功能包**（基于 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30) 移植，**非商用**）：回退 `v1.2.9` `shared_ks` 单例复用、重编 16KB 对齐 **8 MB 栈独立 `pthread` `libwlpybridge.so`**、逐汇编记录 `last-breadcrumb.txt`、将 `WL_ASM_CACHE` 迁至非易失 `wl-builder-py/asm_cache/` 并容错加载、补回 `signatureAlgorithm`；内置嵌入式 Python 3.12（`DT_SONAME`、`PyEval_SaveThread`、`dynload` 43/43 与 `numpy` 19/19 `RUNPATH` 修复）、`libkeystone.so`、注入器与上游 `cloud_np3` / `builtin_luts.zip` 资产。**不含 `Z_30_0120.bin` 原厂固件。** | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| **`NikonFlow-watermark-v1.4.0.nflowpack`** | `v1.4.0` | `19.55 MB` | **水印功能包**：**608 套模板**（原 `564` 套 + 二十四节气 `24` 套 + 节日主题 `20` 套，含 `48` 套 `camera-brand:*` / `camera-vector:0..3` 图文混排模板）、`watermark_sources/font_meta.json` 完整 **135 款** SIL OFL 1.1 字体元数据、**16 个** Tabler MIT 相机/取景 SVG 图标，`0` 个 `.NP3` / `0` 个 `.bin`。 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |

> 注：`wl_builder v1.2.10` 推荐配合 **Nikon Flow Android 端 `v5.3.87`（`versionCode = 684`）及以上**使用；`watermark v1.4.0` 需 **`versionCode >= 688`（`v5.3.91` 及以上）**；旧版 App 可选用 Releases 中的 `watermark-v1.3.0` 等历史版本。全部公开历史版本（`wl-builder-v1.2.3 ~ v1.2.9`、`watermark-v1.1.0 ~ v1.3.0`）保留在 Releases 中。

## 其他线下功能包（需通过其他渠道下载）

除本仓库公开发布的 **`wl_builder`** 与 **`watermark`** 外，Nikon Flow 还配套有其他功能包，因涉及第三方素材许可与再分发限制，**未在本公开仓库及 GitHub Releases 中提供下载，需通过其他渠道获取**：

| 功能包 | 标识 (`packId`) | 状态 | 说明 |
| --- | --- | --- | --- |
| **滤镜与灵活色彩功能包** | `filters` | 仅线下 | 未在本仓库公开发布；请通过其他渠道获取，或自行准备开放授权 `.cube` LUT / 合规素材导入。 |
| **人像姿势指导功能包** | `portrait` | 仅线下 | 未在本仓库公开发布；请通过其他渠道获取，或使用 App 内置开放授权图库入口自行导入参考图。 |

> 提示：通过其他渠道获取到的 `.nflowpack` 文件同样可在 **设置 → 功能包管理 → 加载下载好的功能包** 中导入，App 会自动执行发布签名与逐文件 SHA-256 校验。

## 安装方法

1. **App 内直拉（推荐）**：打开 **Nikon Flow（`v5.3.87` 及以上）→ 设置**，在顶部「相机扩展资源」卡片直接点 **「从仓库拉取构建器（最新版）」**，或在「功能包管理」中一键校验导入；
2. **手动导入**：从右侧 **Releases**（或 [Nikon Flow 下载中心](https://linxibuyanwu-droid.github.io/)）下载对应 `.nflowpack` 文件到手机，在 **设置 → 功能包管理 → 加载下载好的功能包（可多选）** 选择导入；
3. 替换升级 `wl_builder` 后请彻底关闭并重启 App；构建 `WL.PATCH` 时，请自行准备尼康官方原厂 **`Z_30_0120.bin`** 并在 App 内首次选择记忆路径。
