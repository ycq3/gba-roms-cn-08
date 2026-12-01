# GBA 中文 ROM 归档 · 第 08 部分

本仓库为 GBA 中文游戏加密 ZIP 分卷，共 8 个仓库，本卷 64 个文件，合计约 629.0 MiB。

- 文件名：`<id>.zip`
- 每个 ZIP 为单条目 `<id>.gba`，ZipCrypto 加密
- 解压密码不在仓库中，由维护者单独提供
- `index.json` 为文件清单（不含密码）

校验：`unzip -P <密码> <id>.zip`，解压后 SHA-256 应与 `index.json` 中 `sha256` 一致。
