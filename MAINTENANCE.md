# Starlux Hu · Academic Homepage

`index.html` holds all page content. `styles.css` controls the layout, fonts, and colors. The site opens directly in a browser and requires no build command.

## 首次发布

1. 用 `HuXingYu1016` 登录 GitHub，创建名为 `starlux-hu` 的公开仓库。
2. 把 `index.html`、`styles.css`、`portrait.png` 和这份 `MAINTENANCE.md` 上传到仓库根目录。网页上可以用 **Add file → Upload files**，上传后选择 **Commit changes**。也可以用 PyCharm 提交并推送这些文件。
3. 在仓库的 **Settings → Pages** 下，选择 **Deploy from a branch**，选 `main` 和 `/(root)`，再点 **Save**。如果文件提交在其他分支，请选择实际存放文件的分支。
4. 到 **Settings → Pages** 点 **Visit site**。确认页面能打开后，分享 [主页链接](https://huxingyu1016.github.io/starlux-hu/)。[GitHub Pages 官方发布说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 修改内容

在 GitHub 打开 `index.html`，点右上角的铅笔按钮，修改后点 **Commit changes**。GitHub Pages 会在部署完成后更新同一个网址。

用 PyCharm 修改时，先在 GitHub 仓库的 **Code** 菜单复制 HTTPS 克隆地址，再用 **Get from VCS** 克隆到一个空文件夹。打开并保存 `index.html`，双击本地文件可在浏览器预览。确认改动后，用 **Commit and Push** 推送到发布分支。如果上一次是从 GitHub 网页修改的，先在 PyCharm 执行 **Git → Pull**，再开始编辑。[PyCharm 提交和推送说明](https://www.jetbrains.com/help/pycharm/commit-and-push-changes.html)

| 要改的内容 | 在 `index.html` 中搜索 |
| --- | --- |
| 姓名和院系 | `id="name"` 和 `class="affiliation"` |
| 英文自我介绍 | `class="bio"` |
| 教育经历 | `id="education"`，每条对应一个 `<li>…</li>` |
| ORCID 和 GitHub | `class="profiles"` |
| 个人照片 | 替换 `portrait.png`，并在 `class="portrait"` 处更新图片说明和尺寸 |
| 论文 | `id="publications"`，在相应年份的 `<ul>` 内编辑或添加 `<li>` |

新增论文时，把下面的内容放进相应年份的 `<ul class="papers">`，再替换链接、标题和出版物名称。新增年份时，可以复制一组 `<h3 class="year">` 和下面的 `<ul>`，确保两处年份标识相同，并且该标识在文件中唯一。

```html
<li>
  <a href="https://doi.org/你的DOI">Paper title</a>
  <p>Journal or conference name</p>
</li>
```

论文和教育经历来自 [ORCID 公开档案](https://orcid.org/0009-0005-8155-0577)。网页中的内容是静态的，ORCID 的改动需要手动同步到 `index.html`。
