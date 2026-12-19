# 网络信息内容安全课题组网站

南京理工大学网络空间安全学院网络信息内容安全课题组官方网站。（导师：张鹏）
基于 [HugoBlox Research Group](https://github.com/HugoBlox/theme-research-group) 模板构建，使用 Hugo 生成静态页面，部署于 GitHub Pages。

> **当前状态**：已完成首页、概况页、联系页、团队页框架，以及课题组负责人的个人资料。团队成员、论文、项目、新闻、活动等内容待补充。

## 技术栈

- [Hugo](https://gohugo.io/) Extended，版本 v0.139.2
- [HugoBlox Research Group](https://github.com/HugoBlox/theme-research-group)，通过 Hugo Modules 引入
- GitHub Pages + GitHub Actions 自动构建部署

## 本地预览

确保已安装 Hugo Extended v0.139.2 并加入系统 `PATH`。

bash

```
hugo server
```

浏览器打开 `http://localhost:1313`。修改 `content/` 或 `config/` 下文件并保存后，页面自动刷新。若图片或样式未更新，可删除项目根目录的 `resources/` 后重新启动。

## 目录与关键文件

- `config/_default/hugo.yaml`：站点标题、`baseURL`、语言、Hugo 全局配置
- `config/_default/params.yaml`：外观、字体、页脚、SEO、社交链接
- `config/_default/menus.yaml`：顶部导航菜单
- `config/_default/languages.yaml`：语言设置，当前默认中文 `zh-Hans`
- `content/_index.md`：首页，控制 hero 大标题、最新动态、最新发表、底部按钮
- `content/tour/index.md`：概况页，轮播图
- `content/people/index.md`：团队页，控制显示哪些分组以及排序方式
- `content/authors/<slug>/_index.md`：成员个人资料，一人一个文件夹
- `content/contact/index.md`：联系页
- `content/publication/`：论文
- `content/post/`：新闻动态
- `content/project/`：项目
- `content/event/`：活动
- `assets/media/`：全站通用图片
- `content/admin/index.md`：Decap CMS 后台入口，当前未启用，可暂时忽略

## 待办事项

- **`config/_default/hugo.yaml` 的 `title`**：课题组名称待修改
- **`config/_default/hugo.yaml` 的 `baseURL`**：需改为实际 GitHub Pages 地址，例如 `https://<用户名>.github.io/<仓库名>/`
- **`config/_default/params.yaml` 的页脚 `footer.copyright.notice`**：需改为课题组名称

### 内容补充

- 团队成员资料：在 `content/authors/` 下新建文件夹，参照 `zhangpeng` 的格式填写
- 论文：在 `content/publication/` 下新建文件夹，首页“最新发表”会自动抓取 `publication_type: 'article'` 的内容
- 新闻：在 `content/post/` 下新建文件夹，首页“最新动态”会自动显示最近 5 条
- 项目：在 `content/project/` 下新建文件夹
- 活动：在 `content/event/` 下新建文件夹

## 如何补充信息

### 添加团队成员

在 `content/authors/` 下新建文件夹（建议拼音，如 `zhangsan`），创建 `_index.md`，参照 `content/authors/zhangpeng/_index.md` 填写。

关键字段：

- `title`：显示姓名
- `authors`：必须与文件夹名一致
- `role`：职位
- `user_groups`：决定出现在团队页的哪个分组
- 头像：同文件夹下放 `avatar.jpg`，建议正方形、200×200 以上

`user_groups` 必须与 `content/people/index.md` 中预设分组完全一致：

- 课题组负责人
- 研究人员
- 研究生
- 行政人员
- 访问学者
- 已毕业成员

分组名写错或使用列表之外的分组，成员不会显示在团队页。

### 添加论文

在 `content/publication/` 下为每篇论文新建文件夹，创建 `index.md`，至少包含：

- `title`
- `date`
- `authors`
- `publication_types`
- `publication`
- `abstract`

### 添加新闻

在 `content/post/` 下新建文件夹，创建 `index.md`，填写 `title` 和 `date`。首页“最新动态”自动显示最近 5 条，数量由 `content/_index.md` 中的 `count: 5` 控制。

### 添加活动

在 `content/event/` 下新建文件夹，创建 `index.md`。

### 图片管理

- 首页、轮播、联系页大图放 `assets/media/`，对应页面 `filename` 字段只写文件名，不写路径
- 成员头像放 `content/authors/<slug>/avatar.jpg`
- 文件名全小写英文、无空格
- 扩展名必须与真实格式一致，`.jpg` 文件不能实际是 PNG，否则 Hugo 解码会失败
- 单张图片建议宽度 2000px 以内、500KB 以下

## 部署

推送到 `main` 分支后，GitHub Actions 自动构建并发布到 GitHub Pages。

- 仓库 **Settings → Pages** 中，Source 选 **GitHub Actions**
- 不要提交 `public/`，由 Actions 在构建时生成
- `.gitignore` 应包含：
  - `public/`
  - `resources/`
  - `.hugo_build.lock`
- GitHub Actions workflow 中显式指定 Hugo 版本为 `v0.139.2`，不要用 `latest`

## 版本与兼容性

- **Hugo 版本 v0.139.2**
- 模板使用了 `.Site.Data`、`.Site.AllPages` 等旧 API，升级 Hugo 会导致构建失败
- Hugo Modules 依赖由 `go.mod` 锁定，不要随意升级
- 如遇图片或样式缓存问题，删除根目录 `resources/` 后重新 `hugo server`

## 关于 Decap CMS

`content/admin/index.md` 是 Decap CMS 后台入口，当前未启用，不影响站点构建与展示。后续如需在线编辑，再按 HugoBlox 文档配置 GitHub OAuth。

## 模板与许可

模板：[HugoBlox/theme-research-group](https://github.com/HugoBlox/theme-research-group)

## 维护说明

当前暂由个人 GitHub 账号临时维护，后续计划迁移至课题组官方组织账号。迁移后需更新本地 `git remote set-url`，并在组织仓库中重新启用 GitHub Pages。