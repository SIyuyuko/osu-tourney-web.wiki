## 介绍

`banner.js` 保存横幅配置，用于主页展示。

横幅与手机桌面上的小组件相似，能够快捷显示应用的部分信息。它位于主页的右上方，可以根据配置起到装饰或提醒的效果。

## 选项

### bannerType

- 类型：`'event' | 'cover'`
- 默认值：`'event'`

横幅类型。类型不同，横幅的样式和功能也不同。

- `'event'`：倒计时事件横幅。与 `event` 、 `eventTime` 、 `eventEndTips` 选项搭配使用。
- `'cover'`：壁纸横幅。与 `coverList` 、 `showOsuCover` 、 `autoPlayCover` 选项搭配使用。

### event

- 类型：`string`
- 默认值：`''`

倒计时事件名称。

该选项需要和 `eventTime` 一并使用。若其中一项为默认值，横幅将不会显示。

### eventTime

- 类型：`string`
- 默认值：`''`

倒计时事件时间，时间格式为 `YYYY-MM-DD hh:mm` 。

该选项需要和 `event` 一并使用。若其中一项为默认值，横幅将不会显示。

> 例：2024 年 8 月 3 日晚上 10 点，配置值为 `'2024-08-03 22:00'` 。

### eventEndTips

- 类型：`string`
- 默认值：`'Time is over.'`

倒计时事件结束提示语。当倒计时结束时，该文字将会出现。

### coverList

- 类型：`array`
- 默认值：`[]`

壁纸列表。列表以图片为单位，是一个字符串地址，用 `''` 包裹。

图片地址支持本地文件路径和网络链接，默认配置中各自添加了一种地址：

1.本地文件路径：文件需要位于 `/config/image/` 下，路径中的文件名以及文件类型要完全对应。

2.网络链接：能在浏览器中查看该图片的直链。

### showOsuCover

- 类型：`boolean`
- 默认值：`false`

是否将 osu! 主页封面加入壁纸列表。用户在配置了自己的 [`uid`](https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js#uid) 后，可以通过设置该选项决定是否加载osu! 主页封面。

### autoPlayCover

- 类型：`boolean`
- 默认值：`true`

是否自动播放壁纸列表。

## 默认配置

```js
// 配置模版：https://github.com/SIyuyuko/osu-tourney-web/wiki/banner.js#默认配置
window.banner = {
  // 横幅类型 
  bannerType: 'event',
  // 事件名称
  event: '',
  // 事件时间
  eventTime: '',
  // 事件结束提示语
  eventEndTips: "Time is over.",
  // 壁纸列表
  coverList: ['/config/image/banner/cover.jpeg', 'https://assets.ppy.sh/user-cover-presets/21/4e70615c027f579b2a887ec492857fb342fc0fc7f5586db62a9a67f115638c94.jpeg'],
  // 是否加载 osu! 主页封面
  showOsuCover: false,
  // 是否自动播放壁纸列表
  autoPlayCover: true,
};
```
