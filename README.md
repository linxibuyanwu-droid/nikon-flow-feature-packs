# Nikon Flow 功能包（合规公开版） / Nikon Flow Feature Packs

本仓库用于发布经官方 RSA 签名校验、**不含受版权限制资源（无 `.NP3` 云创原件、无 Nikon 商业 SDK、无原厂固件 `.bin`）** 的 **Nikon Flow Android 端 `.nflowpack` 功能包**。

> **⚠️ 版权合规说明**  
> 本公开仓库仅发布合规可再分发的纯净功能包；包含 `.NP3` 滤镜原件或私有资源的自用包不在本仓库公开发布。

## 已发布功能包

| 功能包 | 版本 | 体积 | 用途 | 校验值 |
| --- | --- | --- | --- | --- |
| **`NikonFlow-watermark-v1.1.0.nflowpack`** | `v1.1.0` | `17.73 MB` | **水印功能包**：相机品牌矢量徽标（SVG）、水印模板与授权字体（含 12 份字体许可证文件，`0` 个 `.NP3`） | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |

## 待签发纯净版（占位说明）

- **`wl_builder`（WL 构建器纯净版）**：待剔除 `wl_assets/cloud_np3/`（16 套 `.NP3`）与 `builtin_luts.zip` 后使用发布私钥重新签发上线。
- **`filters`（滤镜纯净版）**：待剔除 `162` 套 `.NP3` 云创原件、仅保留 CC0 / 开源 LUT 与色彩桥说明后重新签发上线。

## 安装方法

1. 从右侧 **Releases**（或 [Nikon Flow 下载中心](https://linxibuyanwu-droid.github.io/)）下载对应 `.nflowpack` 文件到手机；
2. 打开 **Nikon Flow → 设置 → 功能包管理**，点击 **「加载下载好的功能包（可多选）」** 选择导入即可。
