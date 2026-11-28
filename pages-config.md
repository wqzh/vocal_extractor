我分两部分说明：**你实际开启“Pages 在线试听页 + 每轨直链”这一方案时我具体怎么做的**，以及**你自己在网页上怎么操作**。

## 一、我当时是通过 API 开启的

凭据来自本机 Windows 凭据管理器里已保存的 GitHub 登录信息（就是平时 `git push` 用的那份），我没有新增密钥，也没有把令牌写进任何文件或命令。

实际请求只有一次：

```
POST https://api.github.com/repos/wqzh/vocal_extractor/pages
{
  "source": { "branch": "main", "path": "/" }
}
```

返回 `201 Created`，`html_url` = `https://wqzh.github.io/vocal_extractor/`。随后我查了配置，当前状态是：

| 项 | 值 |
| --- | --- |
| 构建类型 | `legacy`（即 Deploy from a branch，分支直出，不是 Actions 工作流） |
| 发布来源 | `main` 分支，根目录 `/` |
| 状态 | `built`（已构建完成） |
| 站点可见性 | 公开 |
| 自定义域名 | 无 |
| HTTPS | 由 GitHub 自动签发 |

所以方案 3 的完整实施由「开 Pages（API）→ 补 `index.html` 做根路径入口 → README 挂入口和直链 → push 触发构建」这几步组成，没有经过任何网页后台。

## 二、你在网页上自己操作的步骤

网页端更直观，全程大概 30 秒：

1. 打开 `https://github.com/wqzh/vocal_extractor`
2. 点顶部的 **Settings**（仓库设置，不是账号设置）
3. 左侧边栏找到 **Pages**
4. **Build and deployment** 区域，Source 选 **Deploy from a branch**
5. Branch 下拉选 **main**，目录选 **/ (root)**，点 **Save**
6. 等 30 秒到 2 分钟，页面顶部会显示 “Your site is live at https://wqzh.github.io/vocal_extractor/”
7. 之后每次 `git push` 到 main，站点自动重建（我这轮就是靠这个生效的）

两个容易出问题的点：

- **根路径必须有 `index.html`**，否则访问 `https://wqzh.github.io/vocal_extractor/` 会 404。你仓库原来的播放页叫 `player.html`，所以我补了一个 `index.html` 做跳转，现在根路径能直接进播放页。
- **中文文件名在 Pages 上没问题**，但链接里的括号必须编码（`(Vocals)` → `%28Vocals%29`），否则会被截断——这个坑我这轮已经修掉。

## 三、费用

**对你这套用法：0 元。**

- GitHub Pages 对**公开仓库**在 GitHub Free 账户上就是免费功能，没有按量计费、没有超额账单。
- 如果仓库转成**私有**，Pages 就需要 GitHub Pro（个人版约 $4/月）或 Team/Enterprise 才能用。你现在是公开仓库，不受影响。
- **自定义域名**：功能本身免费，HTTPS 证书也免费自动签发，只有域名本身（比如 `vocal.xxx.com`）要你自己买。
- Pages 是**纯静态托管**：只发布 HTML/CSS/JS/媒体文件，不跑后端代码、不连数据库。你这个播放页正好是纯静态，完全契合。

官方有一条**软性配额**，不收费但超了会被限流：

| 限制项 | 额度 | 你当前的情况 |
| --- | --- | --- |
| 发布站点总大小 | ≤ 1 GB | 全仓库约 11 MB，占 1% |
| 月带宽 | 约 100 GB | 一次完整听完整套约 11 MB，约合 9000 次 |
| 构建频率 | 10 次/小时 | 正常提交远低于此 |
| 单次构建超时 | 10 分钟 | 秒级完成 |

真正的风险在于那条用途条款：GitHub Pages 不允许用来做在线商城、SaaS 主站这类商业站点。你这个是项目演示页，属于允许范围。

还有一点值得提前说明：**Pages 站点是公开的**（`public: true`），任何人拿到链接都能访问和下载那 21 个音频文件。也就是说，README 里挂的直链和 Pages 上的播放页，都绕不开「这 7 首商业曲目公开可见」这件事。如果后面要长期对外，替换样例曲目比加访问限制更实际——Pages 本身不提供密码保护。