# Foxos-vkd3d

Direct3D 12 implementation on top of Vulkan.
基于 Vulkan 的 Direct3D 12 实现。

Upstream: https://gitlab.winehq.org/wine/vkd3d

## 预构建包

本批资料日期：2026-12-31。Release：[vkd3d-packages](https://github.com/Foxos-v2/Foxos-vkd3d/releases/tag/vkd3d-packages)

这些是预编译输出包，不含源码、补丁或构建脚本。上传后以 Release 资产保存，不进入 Git 文件树。

目标环境：**FoxOS glibc 版**（不是 bionic）。

| 文件 | 版本 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| [vkd3d2.14.1.tar.gz](https://github.com/Foxos-v2/Foxos-vkd3d/releases/download/vkd3d-packages/vkd3d2.14.1.tar.gz) | 2.14.1 | 2,846,259 | `763770e2a7c581c13d49be2af7634a1c7453ee05c96f75163225394c35923831` |

## 包结构

以下按包内文件集合分组；同一组内的包具有相同的目录/文件结构。表格中的 `<br>` 表示换行。

| 适用版本 | 目录与文件 |
| --- | --- |
| 2.14.1 | `system32`: `d3d12.dll`, `d3d12core.dll`<br>`syswow64`: `d3d12.dll`, `d3d12core.dll` |

## 上游与后续更新

上游：https://gitlab.winehq.org/wine/vkd3d。

上游为 WineHQ 的 `vkd3d`。

本批包只有编译后的覆盖文件；后续从上游拉取最新源码自动更新时，还需要在对应上游源码基础上建立/确认构建环境、目标 ABI 和打包流程。
