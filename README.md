# Fresh man for Hackathon

黑客松项目仓库。协作约定与代理入口都在这个仓库里：

| 路径 | 说明 |
|---|---|
| `AGENTS.md` | 代理入口，指向下面三份配置 |
| `docs/agents/issue-tracker.md` | issue 存在哪里、技能怎么读写 |
| `docs/agents/triage-labels.md` | 五个 triage 角色的标签词汇 |
| `docs/agents/domain.md` | 领域文档（`GLOSSARY.md` / `docs/adr/`）的读取规则 |
| `reports/` | DSH 沙箱在 Windows 上授权失败的诊断留档 |

## 当前内容

`reports/` 里是授权失败时的原始 JSONL 报告与权限备份记录，作为排查证据保留；自动生成的 `acl-backup-*.ps1` 回滚脚本不入库（见 `.gitignore`）。

仓库根目录还留着这两份文件的**本地副本**：它们的权限项建于沙箱授权之前，沙箱不允许移动或删除，所以只把副本提交进 `reports/`，原件的路径写在 `.gitignore` 里。

## 项目代码

待补。仓库先承载协作约定与诊断留档，源码落地后在此补一段结构说明与本地运行方式。

## 协作方式

- 默认分支 `main`；改动走 PR、至少 1 人 review —— 这是团队约定
- 分支保护暂时无法启用：私有仓库的 branch protection 与 repository rulesets 都要求 GitHub Pro，API 均返回 403。转公开或升级套餐后可直接补上
- 功能与缺陷先开 issue，再用 `to-tickets` 拆成可执行的票

## 首次克隆

HTTP 推送凭证需要配置一次（本机 `gh auth setup-git` 因沙箱限制未能写入 `~/.gitconfig`）：

```bash
gh auth setup-git --hostname github.com
```
