<div align="center">
  <img src="./assets/logo.png" alt="技艺宝盒 Logo" width="96" height="96" />
  <h1>技艺宝盒 · 游戏开发工具箱（JiyiBox V2）</h1>
  <p>面向 Windows 上 Unity / Unreal Engine 开发者的免费桌面工具箱：本地素材建档、导入前体检与还原、双向修粉、读日志排错、离线贴图工具与可商用 CC0 素材整理。</p>

  <p>
    <strong>简体中文</strong> · <a href="./README.en.md">English</a>
  </p>

  <p>
    <a href="https://apps.microsoft.com/detail/9NPT2P8LKDG0?hl=zh-CN&gl=CN&mode=direct">
      <img src="https://img.shields.io/badge/Microsoft%20Store-官方签名下载-0078D4?style=flat-square&logo=windows" alt="Microsoft Store" />
    </a>
    <a href="https://jiyibaohe.com/?s=github">
      <img src="https://img.shields.io/badge/Website-jiyibaohe.com-1F6FEB?style=flat-square" alt="Website" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-4B5563?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/Price-免费%20%2F%20免登录%20%2F%20离线可用-10B981?style=flat-square" alt="Free" />
  </p>
</div>

---

## 为什么做这个工具

自己做 Unity 和 UE 项目时，日常最磨时间的往往不是写逻辑，而是一堆重复又容易翻车的杂活：

- 硬盘里囤了几十个全英文压缩包，隔两个月根本记不清哪个包是 URP 还是 Built-in，想找个木桶模型还得挨个翻目录；
- 往现有工程里直接拖 `.unitypackage`，一不留神就触发管线变粉、GUID 撞车覆盖掉自己改好的场景；
- UE 素材压缩包外面经常套四五层广告和说明目录，手动解压再对齐 `Content/` 层级一不小心材质引用就断；
- 改贴图通道、翻正法线绿通道、凑 TMP 中文常用字集、切 Steam 商店胶囊图，每次都要翻七八个网页工具。

**技艺宝盒 V2** 把这些高频本地活整合进了一个原生 `.NET 8 + WPF` 桌面工具里。核心本地功能全部离线运行，不强制登录账号。

> 说明：本仓库为官方主页、版本说明与 Issue 问题反馈入口（不含客户端源码）。

---

## 安装方式（统一微软官方签名分发）

推荐以下任意一种方式安装（均与微软商店同源签名，MSIX 标准打包，干净卸载无残留）：

1. **微软商店客户端**：[前往 Microsoft Store 获取技艺宝盒](https://apps.microsoft.com/detail/9NPT2P8LKDG0?hl=zh-CN&gl=CN&mode=direct)（或在 Windows 微软商店直接搜索 `技艺宝盒`）
2. **微软官方网页小安装器**：[直接下载微软官方安装器](https://get.microsoft.com/installer/download/9NPT2P8LKDG0?referrer=appbadge&source=jiyibaohe.com&cid=github_readme)（约数百 KB，微软数字签名）
3. **Windows 官方包管理器（winget）**：
   ```powershell
   winget install 9NPT2P8LKDG0
   ```
4. **官网与全套图文教程**：[https://jiyibaohe.com](https://jiyibaohe.com/?s=github)

---

## 核心功能实机演示

### 1. Unity 导入前体检、差量备份与一键还原
自动读取 Unity Hub 工程列表并识别版本与渲染管线；导入 `.unitypackage` 前先排查跨管线变粉、GUID 撞车、缺失官方依赖包和会被覆盖的本地修改。改文件前仅备份内容有差异的被覆盖文件，不满意可随时退回导入前。

![Unity 导入前体检与一键还原](./assets/demo-unity-import.gif)

### 2. UE 免解压穿透多层套娃包，自动定位 `Content/` 与主场景
拖入 `.zip` / `.rar` / `.7z` 压缩包后，自动跳过外层套娃目录和无关说明文件，锁定最浅层 `Content/` 目录结构与主关卡 `.umap`，校验引擎版本防止高版本资源导入旧工程；被覆盖的旧文件同盘移至 `Saved\JiyiBox\ImportBackups`，不多占磁盘空间。

![UE 穿透套娃自动定位 Content 与一键导入](./assets/demo-ue-drag-import.gif)

### 3. Unity 双向一键修复粉色材质（独立闭环）
不改动工程原本渲染管线，优先检出素材作者自带的 URP 转换补充包；覆盖 Built-in → URP 与 URP → Built-in 双向修粉，支持先安全移出触发 Safe Mode 的报错脚本、为 Shader Graph 补全管线目标，改前自动备份受影响 `.mat` 文件，支持逐字节还原。

![Unity 一键修复粉色材质与还原](./assets/demo-unity-check-pink.gif)

---

## 全部模块一览

| 模块 | 主要解决什么问题 |
|---|---|
| **我的项目** | 接管 Unity / UE 工程列表，识别版本与渲染管线；按需扫描 `Library`、`DerivedDataCache`、`Intermediate` 等可再生缓存，清理统一送进 Windows 系统回收站。 |
| **我的素材** | 拖入本地资源包自动建档、抽取缩略图并打中文标签（原包原地不动）；支持搜中文词根直接定位英文包内文件（例如搜“木桶”命中 `Barrel_Wood.fbx`），记录试用踩坑备注、版权协议并一键导出 Credits 名单。 |
| **修复粉色材质 & 切换管线** | 独立修粉不改项目管线；需要整工程在 Built-in 与 URP 之间切换时，先预览受影响材质清单再执行，保留还原点。 |
| **报错医生** | 支持大白话或整段英文日志检索；工程打不开时一键读取最新日志与工程配置文件，揪出缺失插件或冲突资源包；未命中规则时支持自动脱敏（隐藏本机盘符与用户目录）一键复制精简报错去求助。 |
| **离线效率工具箱** | 单张照片纯离线生成 PBR（高度/法线/AO/粗糙度/四方连续）、法线 DirectX↔OpenGL 绿通道翻正（带实时打光验证）、UE ORM ↔ Unity/HDRP 通道互转、贴图 2 的幂批量瘦身、Unity TMP 项目中文字集自动扫描生成、Windows/Android/iOS 多端图标生成、Steam 商店全套胶囊图生成。 |
| **发现页（辅助模块）** | 持续整理明确允许再分发的可商用免费素材（CC0 / CC-BY / MIT，自带《协议说明.txt》与 SHA-256 校验）、每周限免情报与排错指南；软件内直下，断网可看本地缓存。 |

---

## 适用边界说明

- **单张图离线生成 PBR**：走传统明暗图像算法，零算力费、离线秒出，适合砖墙、石板、木纹、地面这类平表面贴图；如果拿带强烈斜向投影的照片或角色 UV 展开图去算，效果不会理想，不建议当万能工具用。
- **修复粉色材质**：标准材质（Standard / Legacy 等）可自动迁移贴图槽与参数；遇到作者用复杂自定义 HLSL 写死管线的水面、卡通描边等 Shader 时，工具会明确标出，优先引导你装作者补丁，不会盲目强改。

---

## 反馈 Bug 与补充报错规则

如果你在使用过程中遇到异常，或者手头有常见的 Unity / UE 报错希望收录进「报错医生」规则库，欢迎点击本仓库顶部的 **Issues → New issue** 提交对应模板：

- **Bug 反馈**：异常、闪退或识别不准问题
- **报错医生规则补充**：提交常见 Unity / UE 报错原文与场景，核实后加入规则库
- **功能建议 / 新素材需求**：改进建议或希望整理的 CC0 可商用素材类型
- 联系邮箱：`support@jiyibaohe.com`

---

*Software License: Freeware（技艺宝盒客户端为免费闭源桌面软件；本仓库仅用于官方主页展示、版本公告与用户问题反馈）。*
