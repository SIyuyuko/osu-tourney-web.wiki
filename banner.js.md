## 介绍

`banner.js` 保存横幅配置，用于主页展示。

横幅与手机桌面上的小组件相似，能够快捷显示应用的部分信息。它位于主页的右上方，可以根据配置起到装饰或提醒的效果。

## 选项

### bannerType

- 类型：`'event' ｜ 'image'`
- 默认值：`'event'`

横幅类型。类型不同，横幅的样式和功能也不同。

- `'event'`：倒计时事件横幅。与 `event` 、 `eventTime` 、 `eventEndTips` 选项搭配使用。
~~- `'image'`：壁纸横幅。~~（未完成）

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

## 默认配置

```js
window.banner = {
  // 横幅类型 
  bannerType: 'event',
  // 事件名称
  event: '',
  // 事件时间
  eventTime: '',
  // 事件结束提示语
  eventEndTips: "Time is over.",
};
```
