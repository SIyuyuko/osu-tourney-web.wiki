## 介绍

`user.js` 保存项目使用者的个人信息、自定义文字，用于主页展示。

## 选项

### name

- 类型： `string`
- 默认值：`'Guest'`

项目使用者的名称，出现在项目主页。你可以为自己自定义任何名称，和 osu! 用户名不同。

文本能否正常显示与浏览器版本是否支持有关。

### uid

- 类型： `number`
- 默认值：`0`

项目使用者的 osu! ID (即玩家个人主页链接 `/users/` 之后的一串数字)。

当 `uid` 的值为 0 时，`name` 和 `avatar` 将使用本地配置值。

当 `uid` 的值被设为项目使用者的 osu! ID 时，网页会获取该玩家的 osu! 数据。此时，`name` 和 `avatar` 的值与项目使用者的 osu! 信息一致，优先级高于本地配置。

你可以通过设置 `uid` 的值来决定项目个人信息是否与 osu! 信息关联。

### avatar

- 类型： `string`
- 默认值：`'/config/image/user/avatar.jpg'`

项目使用者的头像，出现在项目主页。头像文件存放路径在 `/config/image/user/` 下，文件格式默认为 `.jpg` 。

如果你的头像文件格式与默认格式不一致（或文件名不一致），在替换文件时请一并修改配置值。

> 例：新的头像文件为 `photo.png` ，配置值应修改为 `/config/image/user/photo.png` 。

你可以通过设置 `uid` 的值来决定头像是否与 osu! 信息关联。

### activeDate

- 类型： `string`
- 默认值：`''`

自定义活动起始日期，日期格式为 `YYYY-MM-DD` 。这个日期或许是你开始游玩 osu! 的那一天，也可能是你开始比赛 Staff 生涯的那一天。当你设置好日期和 `character` 时，主页上将会计算并显示总计时长文字。

该选项需要和 `character` 一并使用。若不使用，请将这两个选项都设置为默认值。

> 例：当 `activeDate` 设置为 `'2022-06-21'` ，`charater` 设置为 `'Staff'` 时，主页显示文字如下：
> *今天距离你第一次成为 Staff 已经过去了 786 天 ✨*

### character

- 类型： `string`
- 默认值：`''`

自定义角色文字。你可以为自己自定义任何身份，不一定要与 osu! 有关。当你设置好角色文字和 `activeDate` 时，主页上将会计算并显示总计时长文字。

该选项需要和 `activeDate` 一并使用。若不使用，请将这两个选项都设置为默认值。

文本能否正常显示与浏览器版本是否支持有关。

### dailyWords

- 类型： `object`

每日一句。主页将在不同的时段显示对应的文字作为时间过渡的体现。项目使用者可以自定义语句来装饰项目主页，或者激励自己。

#### dailyWords.morning

- 类型： `string`
- 默认值：`'一日之计在于晨 🌅'`

上午的每日一句，出现时段为上午 6 点至中午 12 点。

#### dailyWords.afternoon

- 类型： `String`
- 默认值：`'蝉在叫，Staff坏掉 🍃'`

下午的每日一句，出现时段为下午 1 点至下午 6 点。

#### dailyWords.evening

- 类型： `string`
- 默认值：`'夜深了，还在努力肝主表格吗 🌙'`

晚上的每日一句，出现时段为晚上 7 点至晚上 12 点。

#### dailyWords.night

- 类型： `string`
- 默认值：`'Good night 😴'`

凌晨的每日一句，出现时段为凌晨 1 点至凌晨 5 点。

### language

- 类型： `'zh' | 'en'`
- 默认值：`'zh'`

项目显示语言，支持简体中文和英文，默认显示语言为简体中文。

### theme

- 类型： `'light' | 'dark'`
- 默认值：`'light'`

项目主题，支持日间模式和夜间模式，默认显示主题为日间模式。

## 默认配置

```js
// 配置模版：https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js#默认配置
window.user = {
  // 用户名
  name: 'Guest',
  // 玩家uid
  uid: 0,
  // 用户头像
  avatar: '/config/image/user/avatar.jpg',
  // 活动起始日期
  activeDate: '',
  // 角色
  character: '',
  // 每日一句
  dailyWords: {
    morning: '一日之计在于晨 🌅',
    afternoon: '蝉在叫，Staff坏掉 🍃',
    evening: '夜深了，还在努力肝主表格吗 🌙',
    night: 'Good night 😴',
  },
  // 项目语言
  language: 'zh',
  // 项目主题
  theme: 'light',
};
```
