# 关于Jekyll Paper for Github

Jekyll Paper是一个依照纸质书籍排版设计的Jekyll主题，它旨在于帮助你以最方便最快捷的方式创建自己的博客。Jekyll Paper的设计风格以简洁为主，仿照书本的排版设计，使读者能专注于文章的阅读。

Jekyll Paper for Github是Jekyll Paper的子项目，它专为Github Pages设计，只包含了Github Pages环境支持的插件，可完美运行于Github Pages上。

# 特色

- 响应式设计
- 分页
- RSS
- Sitemap
- 自定义404页面
- 目录显示
- SASS
- 可配置菜单栏
- 多语言支持

# 如何使用

Jekyll Paper for Github的使用方法十分简单，只需要简单的几步即可创建自己的博客：

1. 打开[Jekyll Paper for Github主页](https://github.com/ghosind/Jekyll-Paper-Github)，登录Github账号并点击Fork，将项目复制到您的账号中。
2. 进入Fork的项目副本，打开设置页面(Setting)。
3. 将Repository name更改为`Github-用户名.github.io`，其中Github-用户名需要替换为您的用户名。
4. 访问`Github-用户名.github.io`。

# 发布新的文章

在拥有一个Jekyll博客后，随时可以发布新的文章以及进行修改、删除等操作。发布新的文章只需要进入`_posts`文件夹，以类似于`2018-03-21-xxx.md`的命名风格创建一个新的文件即可。文章内容需要使用Markdown进行编写，且在头部需要设置部分信息，具体可参考`_posts`文件夹中现有文件或参考Wiki中其它文档。

# 设置导航栏

你可以在`_data/menus.yml`文件中增加或修改导航栏内容，导航栏每个链接配置需要包括名称与URL，具体配置可参照下方。

## 导航栏配置示例

```yml
- title: "Index"
  url:   ""

- title: "About"
  url:   "about"
```

# 支持的语言列表

- 简体中文
- 繁體中文
- English (英语)
- Español (西班牙语)
- Français (法语)

# 参与项目

如果您想参与Jekyll Paper for Github的开发，可以在Fork后提交新的PR。若您有任何建议或者意见，可在[Jekyll Paper for Github Issues](https://github.com/ghosind/Jekyll-Paper-Github/issues)发布或是直接联系[我](mailto:i@ghosind.com)。