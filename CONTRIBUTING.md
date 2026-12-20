# 参与校对与出版 · Contributing

## 报告勘误 · Report an error

[提交勘误](https://github.com/258369k11/knowbel-textbooks/issues/new?template=errata.yml)。请注明书名、版本、语言和 PDF 页序，简述问题并提供可核查的出处。不同语言可能采用不同排版，请同时注明章节。不要上传私人资料或未经授权的文件。

Include the title, version, language, PDF page and section, a proposed correction and a source. Page numbering may differ between editions. Keep private information and unauthorized files out of public issues.

## 新增教材 · Publish a book

1. 先确认原作、插图和译本各自的分发与翻译许可，保留可核对的出处。仅允许阅读的资料只链接原网站。
2. 为每本书分配固定的英文短名。按 `books/<subject>/<book>/en.pdf` 和 `zh.pdf` 放置已审核的文件。仅有一种语言时，明确标注可用版本。草稿放在仓库以外。
3. 检查封面、目录、首尾页、公式和图表。译稿请对照原文校对术语、单位和小数点。清理本地路径、批注和个人信息。不要上传含账户资料、密码、脚本或附件的 PDF。
4. 更新书目、作者、来源、版本和各语言的许可说明。在无登录的浏览器内检查预览和下载。大文件优先用 Releases，避免将多次修订的大文件全部留在 Git 历史中。
5. 按书创建唯一的版本标签，例如 `doe-1019-vol-1-v1.0.0`。附件名中包含书名、版本和语言。勘误时发布新版本，保留旧引用。不要用全仓库的 `releases/latest` 代替单本书的版本链接。

Confirm the rights for the text, diagrams and translation separately. Link to the original if rehosting is not permitted. Use permanent book IDs, review translations against the source, remove personal metadata, and test public links while signed out. Publish each revision with its own book-specific tag. Keep existing version links intact.
