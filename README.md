# web_tranning

前端课的作业放在这个仓库里。页面都是静态 HTML，直接打开就能看。

## 页面列表

- `index.html`：作业入口
- `1_Personal_Intro.html`：个人介绍网页，里面标了 3 处自己改过的样式
- `2_Login.html` / `2_Register.html`：登录和注册页面，账号存在浏览器本地
- `3_TodoList.html`：基础 Todo List，可添加、删除、标记完成和未完成
- `4_TodoList_Plus.html`：Todo 加强版，加了优先级、截止日期、搜索和统计
- `5_Vue_Todo.html`：Vue 3 版 Todo List，可以按完成状态过滤
- `6_Api_Tool.html`：接口查询练习，包含天气、随机笑话和百科搜索
- `7_StudentEmployment.html`：学生就业信息管理系统，可以新增、编辑、筛选、统计和导出 CSV

## 运行方式

最简单的方法是直接双击 `index.html`。也可以开一个本地服务：

```bash
python -m http.server 5500
```

然后在浏览器里打开 `http://localhost:5500/index.html`。

## 最终项目功能

学生就业信息管理系统现在有这些功能：

- 学生就业记录新增、编辑、删除
- 按状态、城市和关键词筛选
- 自动统计就业率、已就业人数、面试人数和平均薪资
- CSV 导出和示例数据恢复
- `localStorage` 本地持久化
