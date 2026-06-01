# web_tranning

前端培训作业合集，包含 HTML/CSS/JavaScript、Vue、fetch API 和完整小项目演示。

## 页面列表

- `index.html`：作业总入口
- `1_Personal_Intro.html`：个人介绍网页，包含至少 3 处 AI 代码修改说明
- `2_Login.html` / `2_Register.html`：登录 + 注册双页面，使用 `localStorage` 演示账号注册和登录
- `3_TodoList.html`：基础 Todo List，可添加、删除、标记完成和未完成
- `4_TodoList_Plus.html`：增强 Todo List，新增优先级、截止日期、搜索筛选、统计和清除已完成
- `5_Vue_Todo.html`：Vue 3 版 Todo List，支持过滤全部、未完成、已完成
- `6_Api_Tool.html`：公开 API 查询工具，包含天气、随机笑话和百科搜索
- `7_StudentEmployment.html`：学生就业信息管理系统，支持新增、编辑、删除、筛选、统计、导出 CSV 和本地保存

## 运行方式

直接双击 `index.html` 打开即可；也可以使用本地静态服务运行：

```bash
python -m http.server 5500
```

然后访问 `http://localhost:5500/index.html`。

## 最终项目功能

学生就业信息管理系统包含：

- 学生就业记录新增、编辑、删除
- 按状态、城市和关键词筛选
- 自动统计就业率、已就业人数、面试人数和平均薪资
- CSV 导出和示例数据恢复
- `localStorage` 本地持久化
