# Fresh man for Hackathon

黑客松项目仓库。协作约定与代理入口都在这个仓库里：

| 路径 | 说明 |
|---|---|
| `AGENTS.md` | 代理入口，指向下面三份配置 |
| `docs/agents/issue-tracker.md` | issue 存在哪里、技能怎么读写 |
| `docs/agents/triage-labels.md` | 五个 triage 角色的标签词汇 |
| `docs/agents/domain.md` | 领域文档（`GLOSSARY.md` / `docs/adr/`）的读取规则 |

## 当前内容

仓库只放协作约定与配置，不放沙箱诊断产物。早先提交过的 `reports/`（含本机 SID、DACL 与绝对路径）已从仓库和提交历史中彻底移除，旧对象随仓库重建一并销毁。

原件只留在本机工作目录，由 `.gitignore` 排除，不会上传。

## 项目代码

待补。仓库先承载协作约定，源码落地后在此补一段结构说明与本地运行方式。

## 协作方式

- 默认分支 `main`，分支保护已启用：只能经 PR 合入、至少 1 人 review、禁止强推、禁止删除分支
- 功能与缺陷先开 issue，再用 `to-tickets` 拆成可执行的票

## 首次克隆

HTTP 推送凭证需要配置一次（本机 `gh auth setup-git` 因沙箱限制未能写入 `~/.gitconfig`）：

```bash
gh auth setup-git --hostname github.com
```
