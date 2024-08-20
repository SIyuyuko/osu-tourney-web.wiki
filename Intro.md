## osu!tourney web 是如何运行的？

整个项目通过读取本地的配置信息来渲染页面、实现功能交互。这意味着你无需像制作表格那样，重复设计表格样式，以及编辑复杂的函数。

## 配置项

当你初次运行项目时，你的项目目录结构应该是这样：

```md
|-- tourney-site
    |-- favicon.ico
    |-- index.html
    |-- assets
    |-- config
        |-- banner.js
        |-- command.js
        |-- mappool.js
        |-- tournament.js
        |-- user.js
        |-- image
            |-- tournament
            |-- user
```

1. `favicon.ico` 为项目图标
2. `index.html` 为项目入口文件
3. `assets` 为项目打包好的静态资源目录
4. **`config` 为项目自定义配置目录**
   - [`banner.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/banner.js) 为横幅配置文件
   - [`command.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/command.js) 为指令配置文件
   - [`mappool.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/mappool.js) 为图池配置文件
   - [`tournamant.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/tournament.js) 为比赛配置文件
   - [`user.js`](https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js) 为用户配置文件
   - `image` 为自定义图片配置目录
     - `tournament` 存放比赛图片
	 - `user` 存放用户图片

用户的**所有配置**都通过修改 **`config`** 下的文件来保存，关于文件中具体的配置项参数及用法，请阅读下一节文章。
