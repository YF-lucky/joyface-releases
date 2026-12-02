# JOYFACE 0.2.0 正式发行文件核对记录

日期：2026-12-02（Asia/Shanghai）。范围：准备发行文件及 GitHub 草稿；不公开发布正式版、不切换生产服务。

## 文件与来源

- ZIP：joyface-win-x64-0.2.0.zip，420386562 字节。
- ZIP SHA-256：b016d65464af0a6b1543fbb546877ea893b46ed187b54e2e1094d6253e236158。
- stable.json SHA-256：58cc2a2ca5c63d54a481b0707fa20f5236905832506987ae036d2315c539a531。
- 程序构建提交：b9cc26f9b6d1a803b28c9a0b4e4376a19c5ab247。
- 核对主分支：16c3e048c0f70abddb7ee6bdf981dcbaf0371876。与构建提交的差异只有 docs/windows-deployment.md、scripts/prepare-release-key.mjs、tests/release-key.test.mjs，安装包程序内容不变。
- 使用原有 Ed25519 更新签名密钥；私钥保留在本机，未上传至 GitHub 或传给服务器。

## 验证证据

- 原 Windows 161 项测试和原生安装、权限、计划任务、重启数据保留、更新成功、失败回滚、中断恢复均通过：[Windows 验收](https://github.com/YF-lucky/frame-canvas/actions/runs/46343249037)。
- 本次签名及密钥回归 6 项通过；实际正式清单验签通过，修改摘要后会被拒绝。
- 正式清单的版本、平台、文件大小、摘要、v0.2.0 下载地址均核对通过；验签使用安装包内固定公钥。
- 云端准备工作流成功，上传后的三个附件均核对大小和 SHA-256，并确认 release.draft=true、prerelease=false：[准备工作流](https://github.com/YF-lucky/joyface-releases/actions/runs/46826948901)。

## 当前状态

- 草稿包含 ZIP、stable.json、SHA256SUMS.txt。
- [GitHub 草稿](https://github.com/YF-lucky/joyface-releases/releases/tag/untagged-81afd8f19b325d11aeee)（需要仓库管理员登录）。
- 正式发布后才可通过 https://github.com/YF-lucky/joyface-releases/releases/latest/download/stable.json 获取正式清单。
- 本次没有连接正式服务、执行数据迁移、变更管理员入口或启用生产自动更新。
- stable.json 是更新器的 Ed25519 签名清单，不代表额外申请了 Windows Authenticode 证书。

## 宪章核对

G-01至G-05：通过；沿用现有格式和原签名身份，输入与完整性经过校验，无新增运行依赖，验证证据如上。
U/D：不适用，本次没有修改软件界面。T/A：不适用。
S-01至S-05：通过；保留既有程序和数据，私钥不外传，仅准备草稿，未操作生产服务。公开正式发布及服务器切换另行执行。
