# Nikon Flow 功能包 / Nikon Flow Feature Packs

本仓库用于发布适用于 **Nikon Flow Android 端** 的已签名 `.nflowpack` 功能包（**非商用开源生态配套，不含 Nikon 官方商业 SDK、原厂固件 `Z_30_0120.bin`、独立云创 `.NP3` 合集包、原始网络人像照片或任何私钥**）。

---

## 原作者与上游开源致谢（重要声明）

**`wl_builder`（WL 构建器功能包）是对开源项目 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)（维护者与贡献者：`RealCaCl2` / Wonder Lantern Z30 contributors）的移动端构建器移植与封装成果，并非本仓库原创核心构建算法。**

- **上游原仓库**：[https://github.com/WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)
- **原版许可证遵循**：
  - 上游原创代码与文档：**MIT License**（`Copyright (c) 2026 Wonder Lantern Z30 contributors`）；
  - 白盒色彩引擎相关文件（`whitebox_fc.py`、`nonfc_ops.py`、`whitebox_compiler.py` 等）：**MIT Non-Commercial（MIT-NC，仅限非商用）**；
  - 部分功能模块（声音 / 菜单 / LUT 等）：**Wonder Lantern Community License**（详见上游仓库 `THIRD_PARTY_NOTICES.md` 与 `licenses/`）；
  - 第三方软件及尼康官方固件/资源不因上述许可证获得再许可；本功能包**仅用于个人学习与非商用用途**。

## 致谢上游项目

除上述核心构建器来源外，各功能包亦感谢以下开源项目与创作者：

- [WonderLantern/WonderLantern-z6](https://github.com/WonderLantern/WonderLantern-z6) & [WonderLantern/wonder-lantern-z5](https://github.com/WonderLantern/wonder-lantern-z5)（`.YF4` 格式契约与实况协议参考）
- [Miku-Z/z30-direct-isp-tool](https://github.com/Miku-Z/z30-direct-isp-tool)（EXPEED 6 Direct-ISP 转换引擎与离线白盒引擎；MIT-NC）
- [keystone-engine/keystone](https://github.com/keystone-engine/keystone)（GPL-2.0，端上 `WL.PATCH` 汇编器）
- [copicseal/copicseal](https://github.com/copicseal/copicseal)（Apache-2.0）、[printlin/OnlineImageWatermark](https://github.com/printlin/OnlineImageWatermark)（MIT）、[tabler/tabler-icons](https://github.com/tabler/tabler-icons)（MIT）（水印模板与矢量图标；调研参考：[Markus1394/Prism](https://github.com/Markus1394/Prism)、[karas17/ComfyUI-Camera-Watermark](https://github.com/karas17/ComfyUI-Camera-Watermark)）
- [OpenShot/openshot-qt](https://github.com/OpenShot/openshot-qt/tree/develop/src/colors)（freshLUTs，CC0）、[t0saki/lumix-original-looks](https://github.com/t0saki/lumix-original-looks)（MIT）

---

## 非营利用途、色彩偏差与下架联系

Nikon Flow 功能包用于非营利的摄影学习和交流。第三方配方、图片、字体、图标、模型和代码的权利归各自权利人所有。各项素材请按对应的许可与署名说明使用。

- **滤镜**：项目对部分色彩配方进行采样和拟合制作 `33³` 查找表。受插值、输入色彩空间、曝光和白平衡影响，转换结果与相机直出或桌面显影可能存在色差，请保留原片。独立云创 `.NP3` 滤镜合集包未在本公开仓库分发。
- **水印**：节日、节气图案与文字模板由项目制作。字体、图标及其他第三方素材请查阅对应版本随附的许可文件。
- **人像素材**：本仓库不公开分发原始网络真人照片；当前公开发布的 `portrait-v3.0.2-ai` 为经两轮全量目视重标定与清洗压缩的 **AI 重绘构图姿势参考包**（非商用摄影学习与参考，含 MediaPipe / PP-HumanSeg / ONNX Runtime 许可证原文）。用户亦可在 App「辅助构图」中自行导入个人本地图片。

如发现侵权、署名遗漏或需要下架，请通过 [GitHub Issues 联系维护者](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/issues/new)，注明功能包、版本、条目、原作链接及希望处理的方式。维护者将核查并视情况更正、替换或下架。请勿在公开留言中上传身份证件、合同或私人照片。

## 已发布功能包

| 功能包 | 版本 | 体积 | 说明 | 校验值 |
| --- | --- | --- | --- | --- |
| **`NikonFlow-watermark-v1.4.0.nflowpack`** | `v1.4.0` | `19.55 MB`（`20,504,614 B`） | **水印功能包（需 `v5.3.91` / `versionCode 688` 及以上）**：完整保留 `watermark-v1.3.0` 全部 **564 项**模板，新增 **44 项**模板（**24 节气 + 20 节日**，支持按拍摄月份推荐候选）、原创装饰 `watermark_vectors/tabler/season-sprig.svg` 与 `SEASONS.txt`；共 `167` 项签名条目，`0` 个 `.NP3` / `0` 个 `.bin`。旧版 APK 请继续使用 `watermark-v1.3.0`。 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| **`NikonFlow-wl_builder-v1.2.11.nflowpack`** | `v1.2.11` | `26.37 MB`（`27,647,009 B`） | **WL 构建器功能包**（基于 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30) 移植，**非商用**）：回退 `v1.2.9` `shared_ks` 单例复用、重编 16KB 对齐 **8 MB 栈独立 `pthread` `libwlpybridge.so`**、逐汇编记录 `last-breadcrumb.txt`、将 `WL_ASM_CACHE` 迁至非易失 `wl-builder-py/asm_cache/` 并容错加载、补回 `signatureAlgorithm`；**已同步 `0x9FA9 DeleteLvp`（`flags=7` / `NFLOWLVPDEL1`）实况白名单删除补丁并升级 `wl_runner.py` / `wl_patch_inject_runner.py` 检测标记**，清理 10 个无效 `.pyc`；内置嵌入式 Python 3.12、`libkeystone.so`、注入器与上游 `cloud_np3` / `builtin_luts.zip` 资产。**不含 `Z_30_0120.bin` 原厂固件。** | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| **`NikonFlow-portrait-v3.0.2-ai.nflowpack`** | `v3.0.2-ai` | `120.17 MiB`（`126,003,201 B`） | **人像指导包（两轮重标定洁净版，需 `minAppVersionCode = 249` 及以上）**：共 **3,276 项** `V4.5` AI 重绘姿势（`solo 2,799 / duo 343 / trio 49 / group 85`，有效轮廓 `3,254 / 3,276`）；经两轮全量目视重标纠错人数/场景（`29` 类场景、`5` 类季节、`environment/weather/lighting/cameraAngle/gazeDirection/keywords` 与可读 `title`），并剔除 `177` 张硬废图与大面积 AI 乱码浮层文字图；`manifest.json = 0.536 MiB` 直接兼容 `v5.3.98` `1 MiB` 上限，不含原始真人照片。 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |

> 注：历史版本（`portrait-v3.0.1-ai`、`watermark-v1.3.0`、`watermark-v1.2.0`、`watermark-v1.1.0`、`wl-builder-v1.2.10`、`wl-builder-v1.2.9`、`wl-builder-v1.2.8`、`wl-builder-v1.2.5`、`wl-builder-v1.2.3`）保留在 Releases 中。升级 `wl_builder` 后请彻底关闭并重启 App 以加载新版原生 `.so`；构建 `WL.PATCH` 时请自行准备尼康官方原厂 **`Z_30_0120.bin`**。

## 安装方法

1. **App 内直拉（推荐）**：打开 **Nikon Flow（`v5.3.91` 及以上）→ 设置**，在顶部「相机扩展资源」卡片点 **「从仓库拉取构建器（最新版）」**，或在「功能包管理」中一键校验导入；
2. **手动导入**：从右侧 **Releases**（或 [Nikon Flow 下载中心](https://linxibuyanwu-droid.github.io/)）下载对应 `.nflowpack` 文件到手机，在 **设置 → 功能包管理 → 加载下载好的功能包（可多选）** 选择导入。
