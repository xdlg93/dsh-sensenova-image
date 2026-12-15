# 发版规范

本仓库遵循本机 `git-release` skill 的标准流程。以下四条是每次发版必须核对的固定项。

## 1. 版本号规则

- 版本格式：`X.Y.Z`；tag 格式：`vX.Y.Z`。
- `package.json` 的 `version` 必须与 tag 去掉 `v` 后完全一致。
- 只修 bug：升 **PATCH**（例如 `0.5.6` → `0.5.7`）。
- 加功能：升 **MINOR**（例如 `0.5.7` → `0.6.0`）。
- 0.x 阶段的破坏性变更：升 **MINOR**。
- 禁止复用、跳过版本号，禁止 tag 与 `package.json` 不一致。

## 2. 每次发版都要有 tag 日志和 Release 日志

1. 在 `CHANGELOG.md` 写 `## X.Y.Z` 段落；这是 Release 正文的唯一来源。
2. 提交代码后打**注释 tag**，不用轻量 tag：

   ```bash
   git tag -a "vX.Y.Z" -m "vX.Y.Z: 一句话概述"
   ```

3. 先推分支，再单独推 tag：

   ```bash
   git push origin main
   git push origin "vX.Y.Z"
   ```

4. `.github/workflows/release.yml` 会：
   - 从 `CHANGELOG.md` 提取 `X.Y.Z` 段落，写入 Release 正文；
   - `npm pack` 生成 `dsh-sensenova-image-X.Y.Z.tgz` 并作为 Release 附件上传。
5. Release 正文必须有实际内容，不能只剩 `Full Changelog`。

## 3. 首次发版：由用户在 GitHub 开启 Pages

Agent 没有 GitHub 写权限，无法代配。首次发版前请用户操作：

1. 仓库 → **Settings** → **Pages**
2. **Source**：**Deploy from a branch**
3. **Branch**：`main`
4. **Folder**：`/docs`
5. **Save**

前提文件：`docs/.nojekyll` 必须存在。配置后等 1–2 分钟，再验证：

```bash
curl -sL -o /dev/null -w "%{http_code}\n" --max-time 28 \
  "https://xdlg93.github.io/dsh-sensenova-image/index.json"
```

期望 `200`。不要因为一次 404 就反复探测。

## 4. 提交/发版成功后的会话汇报

每次成功提交或发版，按固定七项汇报；插件仓库七项都必须有实际值：

| 项目 | 内容 |
|---|---|
| 项目和内容 | 一句话说明改了什么 |
| 提交 | `<sha>` 提交信息 |
| 版本 | `X.Y.Z` |
| Tag | `vX.Y.Z` |
| Tag commit | `<sha>` |
| Release | `https://github.com/xdlg93/dsh-sensenova-image/releases/tag/vX.Y.Z` |
| 市场索引 | `<sha>`（索引提交）+ `https://xdlg93.github.io/dsh-sensenova-image/index.json` |
| 安装包 | Release 附件 `dsh-sensenova-image-X.Y.Z.tgz`（sha256: `<摘要>`） |

汇报前先跑：

```bash
bash "$HOME/.dsh/skills/git-release/scripts/state.sh"
git ls-remote --tags origin "refs/tags/vX.Y.Z"
git rev-parse "vX.Y.Z^{commit}"
```

不要凭会话上文里的旧版本号或旧 sha 汇报。

## 发版前检查

```bash
bash "$HOME/.dsh/skills/git-release/scripts/preflight.sh"
bash "$HOME/.dsh/skills/git-release/scripts/release-check.sh" vX.Y.Z
```
