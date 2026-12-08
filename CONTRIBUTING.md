# 🤝 投稿与协作指南（Contributing Guide）

欢迎向 **Awesome Library** 推荐真正有价值的开源项目！无论是你自己发现的宝藏工具、经典学习资料，还是值得长期参考的工程源码，都可以通过以下两种方式提交。

---

## 方式一：提交推荐表单（最简单，推荐）

1. 打开 **[新建项目推荐 Issue](https://github.com/shansuhao/awesome-library/issues/new?template=submit-repo.yml)**；
2. 按表单提示填写：
   - **GitHub 仓库链接**
   - **推荐书架分类**（若暂无合适分类，可选「建议新增分类」）
   - **做什么的**（一句话客观定位）
   - **有什么用**（具体能解决什么问题、适合什么场景）
3. 提交后会自动打上 `triage` 标签，馆长会按照 [`CURATION_RULES.md`](./CURATION_RULES.md) 尽快审核并归架入库。

---

## 方式二：直接提交 Pull Request（快速合入）

如果你熟悉 Git / Markdown，可以直接提交 PR：

1. Fork 本仓库并创建分支（如 `add/repo-name`）；
2. 在 [`README.md`](./README.md) 对应书架表格中新增一行，格式如下：
   ```markdown
   | **[owner/repo](https://github.com/owner/repo)**<br>`语言` `标签` | 一句话说明做什么的 | 说明具体有什么用与适用场景 | 🔥🔥 高热<br>![Stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=Stars) | [📖 README](https://github.com/owner/repo#readme) |
   ```
3. 同步在 [`catalog.json`](./catalog.json) 中追加对应的 JSON 条目；
4. 提交 PR 并勾选 PR 模板中的自查清单。

---

## 审核红线（以下情况将婉拒）

- ❌ 空壳仓库、无实质内容的纯引流/广告项目；
- ❌ 已无法访问（404）或缺少基本 README 说明的仓库；
- ❌ 仅复制官方营销话术、未写清楚「做什么的」与「有什么用」的提交；
- ❌ 本馆已收录的重复项目（建议先在 `README.md` 中 `Ctrl+F` 搜索确认）。

感谢你的每一次推荐，一起把这里打造成干净好用的开源图书馆！
