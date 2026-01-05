# Development & Workflow (MP Preview)

本文档面向 **插件开发/自用集成** 场景，说明如何：

- 本地开发（修改 TypeScript / CSS 并快速验证）
- 在 Obsidian / 微信公众号编辑器中手动测试
- 管理 Git remote / branch（跟踪上游、在本地合并自用补丁、向上游提 PR）

> 约定：
> - `origin` = 上游仓库 `Yeban8090/mp-preview`
> - `myfork` = 你的 fork 仓库（例如 `cervoliu/mp-preview`）

---

## Prerequisites

- Node.js（建议使用 LTS）
- npm
- Obsidian（桌面版）

---

## Build Commands

在仓库根目录执行：

- 安装依赖：
  - `npm install`
- 开发构建（watch）：
  - `npm run dev`
- 生产构建（用于发布/最终验证）：
  - `npm run build`

说明：
- 本项目会将构建产物输出到仓库根目录：`main.js`、`styles.css`。
- Obsidian 不会自动热重载插件代码；当 `main.js` 更新后，通常需要 **Reload app** 或禁用/启用插件。

---

## Local Dev Setup (推荐：symlink)

目标：在 `src/` 修改源码、运行 watch 构建，然后 Obsidian 直接加载同一份仓库目录里的 `main.js/styles.css`。

1. 找到你的 vault 插件目录：
   - `{vault}/.obsidian/plugins/mp-preview/`

2. 备份原插件目录（只做一次）：
   - 将 `mp-preview/` 复制为 `mp-preview.bak/`（或你喜欢的名字）

3. 将 vault 插件目录指向本仓库（macOS/Linux 示例）：
   - `ln -s /absolute/path/to/mp-preview {vault}/.obsidian/plugins/mp-preview`

4. 启动 watch：
   - `npm run dev`

5. 在 Obsidian 中：
   - 如需刷新插件代码：**Reload app** 或禁用/启用插件。

---

## Manual Test Checklist

本项目主要靠“预览 + 复制 + 粘贴”链路验证（微信公众号编辑器对粘贴内容有独特处理）。建议每次改动后至少做一次：

1. **预览渲染**
   - 打开任意 Markdown 笔记
   - 打开 MP Preview 面板
   - 检查标题、段落、列表、图片、表格、代码块是否正常

2. **复制到剪贴板**
   - 点击“复制到公众号”

3. **微信公众号编辑器粘贴验证**
   - 粘贴到公众号后台编辑器
   - 重点检查：
     - 代码块缩进/对齐空格是否保留
     - 链接是否符合公众号外链限制（如有相关功能改动）
     - 图片是否能正常显示

4. **回归检查（可选但推荐）**
   - 长文（多段落、多列表、多代码块）
   - 含多个外部链接的文章
   - 含较多图片的文章

---

## Git Remotes

查看 remote：

- `git remote -v`

建议配置：

- `origin`：上游（只用来 fetch/rebase，不要直接 push，除非你有写权限）
- `myfork`：你的 fork（push feature/fix 分支、开 PR）

如果缺少 `myfork`：

- `git remote add myfork https://github.com/<you>/mp-preview`

---

## Branch Strategy (最佳实践)

目标：

- `main` 始终保持 **干净**（只跟踪上游 `origin/main`）
- 每个修复/功能放到独立分支，方便提 PR
- 维护一个仅供自用的“集成分支”，把多个补丁合并在一起用于本地使用

推荐分支：

- `main`：上游镜像（`origin/main`）
- `fix/<topic>`：单个修复分支（用于 PR）
- `feat/<topic>`：单个功能分支（用于 PR）
- `local/main`：自用集成分支（合并多个修复/功能）

### 1) 让 `main` 始终跟踪上游

更新上游到本地 `main`：

- `git fetch origin`
- `git switch main`
- `git reset --hard origin/main`

> 这样可以保证 `main` 不会混入本地提交。

### 2) 开发一个独立修复/功能分支

从上游 main 切出：

- `git switch -c fix/wechat-code-indent origin/main`

提交完成后 push 到 fork：

- `git push -u myfork fix/wechat-code-indent`

然后开 PR（推荐在 PR 文案里关联 issue）：

- `gh pr create --repo Yeban8090/mp-preview --base main --head <you>:fix/wechat-code-indent`

### 3) 维护自用集成分支 `local/main`

创建一次即可：

- `git switch -c local/main origin/main`

建议取消 upstream tracking，避免误 `git pull`：

- `git branch --unset-upstream`

把你想要的补丁分支合并进来：

- `git switch local/main`
- `git merge --no-ff feat/external-links-references`
- `git merge --no-ff fix/wechat-code-indent`

当上游更新时，把上游同步进来（两种方式任选其一）：

- 方式 A（线性历史）：
  - `git fetch origin`
  - `git switch main && git reset --hard origin/main`
  - `git switch local/main && git rebase main`

- 方式 B（不改写历史）：
  - `git fetch origin`
  - `git switch main && git reset --hard origin/main`
  - `git switch local/main && git merge main`

---

## Notes / Tips

- 如果 `package-lock.json` 出现大量无关变动（metadata churn），建议不要混进 PR：
  - 可用 `git restore package-lock.json` 恢复
- 如果你在 Obsidian 里看不到最新行为：
  - 确认 `main.js/styles.css` 已重新生成
  - Reload app 或禁用/启用插件
