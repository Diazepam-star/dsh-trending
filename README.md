# dsh-trending

DSH GitHub 趋势日报的归档仓库。日报由 `dsh-github-trending` 插件每天 08:30（Asia/Shanghai）生成，日/周/月三份。

目录：`trending/{daily,weekly,monthly}/<年-月>/<日期>.md`，总目录见 `trending/index.md`。

## 提交是怎么进 main 的

趋势核心（trendradar）只会把提交推到 `trending/<period>/<date>` 分支，它没有「直接提交到基线分支」的模式。所以本仓库用了一个本地 git 钩子，在每次提交后把同一个提交快进推送到 `main`：

`.git/hooks/post-commit`

```sh
#!/bin/sh
branch=$(git symbolic-ref --short HEAD 2>/dev/null)
case "$branch" in
  trending/*) git push origin "HEAD:${TRENDING_BASE_BRANCH:-main}" >/dev/null 2>&1 ;;
esac
exit 0
```

重新 clone 之后需要把这个钩子重新写回去（钩子不进版本库）。不需要额外凭据，沿用 `origin` 现有的 SSH 443 认证。
