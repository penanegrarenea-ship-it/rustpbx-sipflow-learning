# rustpbx-sipflow 学习课文

本仓库是 [`restsend/rustpbx`](https://github.com/restsend/rustpbx) 中 `crates/rustpbx-sipflow` 模块的非官方公开课文源。它不是 `rustpbx` 库，也不是官方文档。这里只有静态 HTML，不运行后端。

## 钉死的上游

课文对照上游 `main` 提交 [`d29013bf1b4020bdf320bd90aa00157b80ebbcbe`](https://github.com/restsend/rustpbx/commit/d29013bf1b4020bdf320bd90aa00157b80ebbcbe)。

- `crates/rustpbx-sipflow` 在该提交上的最近改动是 [`95e99cf3800e64118a84dc36a3d6f8ac5eed069a`](https://github.com/restsend/rustpbx/commit/95e99cf3800e64118a84dc36a3d6f8ac5eed069a)。
- 该提交上的 crate 版本是 `0.5.2-rc`（见 `crates/rustpbx-sipflow/Cargo.toml`）。
- GitHub Release 仍为 [`0.5.0`](https://github.com/restsend/rustpbx/releases/tag/0.5.0)。
- 课文以钉死源码为准，不以 Release 标签或可能过时的文档为准。

## 站点目录

静态站点放在仓库根目录，方便合并到 `main` 之后从根目录开通 GitHub Pages。本 PR 不代为开通 GitHub Pages。合并到 `main` 后，再在仓库设置里选择从根目录（`/`）发布。

```text
.
├── .nojekyll
├── README.md
├── index.html
├── assets/
│   └── style.css
├── lessons/
│   ├── 0001-boundaries-and-wire-v3.html
│   └── 0002-local-backend-and-sqlite-storage.html
└── reference/
    └── cheatsheet.html
```

| 路径 | 说明 |
| --- | --- |
| `index.html` | 简体中文课程首页 |
| `assets/style.css` | 样式表 |
| `lessons/0001-boundaries-and-wire-v3.html` | 第 1 课：模块边界、`SipFlowItem` 与 v3 线协议。只跑 `cargo test -p rustpbx-sipflow --lib protocol::` 与 `cargo test -p rustpbx-sipflow --lib sdp_utils::`，不启服务、不发 UDP |
| `lessons/0002-local-backend-and-sqlite-storage.html` | 第 2 课：Local 后端与 `sipflow.db` + `data.raw` 写入与查询。只跑 `cargo test -p rustpbx-sipflow --lib shard::`、`storage::` 与 `backend::local::`，不启服务、不发 UDP |
| `reference/cheatsheet.html` | 边界、v3 包头、Local 存储与安全命令速查 |
| `.nojekyll` | 空文件。日后开通 Pages 时按原样提供这些文件，不经 Jekyll 处理 |

## 不要提交到本仓

个人学习记录、错题、真实 SIP 信令、鉴权头、IP / 电话号码、通话录音、JSONL、SQLite 数据库、密钥和本机路径不得提交到本仓。

`MISSION.md`、`NOTES.md`、`RESOURCES.md`、`GLOSSARY.md` 和 `learning-records/` 只留在本机。公开课文只用虚构示例。
