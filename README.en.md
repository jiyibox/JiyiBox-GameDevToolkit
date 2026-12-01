<div align="center">
  <img src="./assets/logo.png" alt="JiyiBox Logo" width="96" height="96" />
  <h1>JiyiBox V2 – Game Dev Toolkit</h1>
  <p>A free, offline-first Windows desktop toolkit for Unity & Unreal Engine developers: local asset indexing, pre-import health checks with rollback, pink material repair, log-based error diagnostics, offline texture utilities, and curated CC0/CC-BY game assets.</p>

  <p>
    <a href="./README.md">简体中文</a> · <strong>English</strong>
  </p>

  <p>
    <a href="https://apps.microsoft.com/detail/9NPT2P8LKDG0?hl=en-US&mode=direct">
      <img src="https://img.shields.io/badge/Microsoft%20Store-Install-0078D4?style=flat-square&logo=windows" alt="Microsoft Store" />
    </a>
    <a href="https://jiyibaohe.com/?s=github_en">
      <img src="https://img.shields.io/badge/Website-jiyibaohe.com-1F6FEB?style=flat-square" alt="Website" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-4B5563?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/UI%20Language-Simplified%20Chinese-6B7280?style=flat-square" alt="UI Language" />
  </p>
</div>

---

> **Note**: The desktop client UI is currently in **Simplified Chinese**. This repository serves as the official landing page, documentation hub, and issue tracker for JiyiBox V2 (the desktop binary itself is closed-source freeware).

## Installation (Windows 10/11 x64)

All distributions are officially signed MSIX packages via Microsoft Store:

- **Microsoft Store**: [Get JiyiBox on Microsoft Store](https://apps.microsoft.com/detail/9NPT2P8LKDG0?hl=en-US&mode=direct)
- **winget**:
  ```powershell
  winget install 9NPT2P8LKDG0
  ```
- **Official Website & Guides**: [https://jiyibaohe.com](https://jiyibaohe.com/?s=github_en)

## Key Capabilities

1. **Unity Pre-Import Check & Safe Rollback**
   Detects project Unity version and render pipeline (Built-in / URP / HDRP), inspects `.unitypackage` files for pipeline mismatch, GUID collisions, missing official packages, and file overwrites before import. Backs up only modified diff files for one-click rollback.
   ![Unity Import Check](./assets/demo-unity-import.gif)

2. **Unreal Engine Nested Archive Detection**
   Inspects `.zip` / `.rar` / `.7z` archives without manual extraction, skips wrapper folders and promotional files, locates the true `Content/` root and main showcase `.umap`, checks engine version compatibility, and moves overwritten files to `Saved\JiyiBox\ImportBackups` on the same drive.
   ![UE Archive Detection](./assets/demo-ue-drag-import.gif)

3. **Bi-Directional Unity Pink Material Repair**
   Detects author-bundled URP conversion patches first, fixes Built-in ↔ URP material mismatches without altering the project's pipeline, safely moves compile-breaking URP scripts to the Recycle Bin to prevent Safe Mode lockouts, adds Built-in targets to Shader Graphs when needed, and keeps byte-exact backups.
   ![Unity Pink Material Repair](./assets/demo-unity-check-pink.gif)

4. **Local Asset Library & Error Doctor**
   Indexes local asset archives in place with automatic thumbnails, tags, license tracking (with Credits export), and project log inspection that flags missing plugins or broken imports with privacy-redacted log copying.

5. **Offline Texture & Release Toolbox**
   Single-image offline PBR map generation (Height, Normal, AO, Roughness, seamless tiling), DirectX ↔ OpenGL normal green-channel flip with lit preview, UE ORM ↔ Unity/HDRP channel packing, POT batch texture resize, Unity TextMeshPro CJK character set scanner, multi-platform app icon generator, and Steam capsule generator.

6. **Safe Project Cache Cleanup**
   On-demand scanning for regenerable caches (`Library`, `DerivedDataCache`, `Intermediate`, etc.). All deletions go through the Windows Recycle Bin.

## Notes on Scope

- Offline single-image PBR works well for flat tileable surfaces (bricks, wood, stone, ground), not for strongly shadowed photos or character UV sheets.
- Custom third-party HLSL shaders (stylized water, custom toon outlines) are flagged rather than blindly overwritten.

## Issue Tracking & Contact

- Bug reports, error rule requests & feature requests: open a new issue from the **Issues** tab above.
- Email: `support@jiyibaohe.com`
