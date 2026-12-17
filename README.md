# 砚引 · YanYin

**把论文、实验代码和审稿日程放在一起。** 砚引是一款免费的本地桌面工具。收到返修意见时，打开论文记录就能找到当时的源稿、代码目录和 Git 提交版本。

## 下载砚引 1.2

| 系统 | 下载 | 启动方式 |
| --- | --- | --- |
| Windows 10 / 11，64 位 | [Windows 便携版](https://github.com/Wenyu-dong/YanYin/raw/refs/heads/main/1.2/Windows/YanYin-1.2-Windows-x64.zip) | 完整解压，双击「砚引.exe」。需要 Microsoft Edge WebView2 运行时。 |
| macOS 13 及以上，Apple 芯片或 Intel | [Mac 通用测试版](https://github.com/Wenyu-dong/YanYin/raw/refs/heads/main/1.2/macOS/YanYin-1.2-macOS-Universal-beta.zip) | 在访达中解压，将「砚引.app」拖到「应用程序」。 |

> **Mac 版仍在测试中。** 目前使用临时签名，尚未完成 Apple Developer ID 签名、公证和 Mac 真机验证。系统可能阻止打开，请先核对文件来源及[校验值](https://github.com/Wenyu-dong/YanYin/blob/main/1.2/macOS/SHA256SUMS.txt)。

两个压缩包都附有中文使用说明。[浏览下载文件夹](./1.2) · [反馈问题](https://github.com/Wenyu-dong/YanYin/issues)

## 从一篇论文开始

1. **整理自己的论文。** 批量导入 PDF 或 BibTeX，核对署名和进度。工作台分别显示已发表一作、在审一作和未完成稿件。合作论文可按非一作筛选。
2. **记住生成结果的那版代码。** 在论文详情点「关联代码」，记录本地目录、仓库链接、分支和 Commit。一个项目可以关联多篇论文。
3. **把受邀审稿单独管理。** 在「审稿记录」登记稿件编号、截止日和提前提醒天数。工作台显示到期与逾期任务，也可以导出日历提醒。
4. **查清谁引用了哪篇文章。** 在「互引管理」分别登记两个方向的引用，核对原文后标记已确认。引用明细可以导出为 CSV。

## 试用与备份

首次打开可先点左下角「查看示例库」。示例均为虚构数据，退出示例库后再录入正式资料。

资料库保存在本机。换电脑时，请在「数据管理」中导出完整备份，同时单独复制论文、源稿和代码文件。JSON 备份保存记录和路径，不包含原文件。

本仓库提供软件下载和使用说明。请勿在公开问题中上传未发表论文、审稿材料或个人资料库备份。
