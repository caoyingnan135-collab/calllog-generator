# 📞 通话记录生成器 (Call Log Generator)

> 一键在手机上生成**模拟通话记录**，直接写入系统拨号盘的通话记录。
> **免 Root、免电脑，装完即用。**

<p align="center">
  <a href="https://github.com/caoyingnan135-collab/calllog-generator/releases/download/v1.2.1/calllog-generator-v1.2.1.apk">
    <img src="https://img.shields.io/badge/⬇️_一键下载_v1.2.1-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="一键下载 v1.2.1">
  </a>
</p>

<p align="center">
  <b>点击上方按钮或 <a href="https://github.com/caoyingnan135-collab/calllog-generator/releases/download/v1.2.1/calllog-generator-v1.2.1.apk">这里</a> 直接下载安装包</b>
</p>

---

## ✨ 功能

| 功能 | 说明 |
| --- | --- |
| 手动输入号码 | 支持任意号码 |
| 运营商自动识别 | 根据号码前缀自动识别 中国移动 / 中国联通 / 中国电信 |
| 通话时长随机 | 每条记录**独立随机 30秒 ~ 2分钟** |
| 日期范围 | 年 / 月 / 日 三个列表选择，任意范围 |
| 时间随机 | 8:00 ~ 21:00 随机，含随机分秒 |
| 通话类型 | 来电 / 去电 / 未接 / 拒接 |
| 免 Root 直写 | `ContentResolver` 直写系统通话记录，无需 Root |

## 📱 使用方法

1. 下载并安装 App（需允许"安装未知来源应用"）
2. 打开 App，授予**通话记录**权限
3. 输入号码（如 `13800138000`）
4. 选择起始 / 结束日期（**建议选 2 天以前**，拨号盘才显示 `12/11 19:00` 格式）
5. 填写生成次数、选择通话类型
6. 点击 **生成通话记录**
7. 打开系统拨号盘查看结果

## ⚠️ 说明

- 本仓库**仅提供安装包**，**不包含源代码**。
- 通话记录在拨号盘中的显示格式由**手机系统**决定：
  - 日期：今天/昨天 → 系统显示 `今天` / `昨天`；2 天以前 → 显示 `MM/dd HH:mm`
  - 时长：`<60秒` → 显示 `XX秒`；`≥60秒` → 显示 `X分Y秒`

## 🔒 隐私

- 全程**离线**，不联网、不上传任何数据。
- 所有记录仅写入手机本地通话记录，可在 App 内一键清除。

## 📄 License

MIT License © 2026 caoyingnan135-collab
