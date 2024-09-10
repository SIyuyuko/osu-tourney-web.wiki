## Introduction

`user.js` saves the personal information and custom texts of the user, which will be displayed on the homepage.

## Options

### name

- Type: `string`
- Default: `'Guest'`

Name of the project user that will be shown on the homepage. You can customize it with any text. There is no need that `name` must be same as your osu! username.

Text rendering may be affected by the browser's compatibility.

### uid

- Type: `number`
- Default: `0`

osu! user ID of the project user. The user ID is a string of numbers that directly follow the `/users/` in the URL of an osu! profile page.

When the value of `uid` is set as 0, `name` and `avatar` will use the local value in configurations.

When the value of `uid` is set as the osu! user ID of the project user, it will get the user's data of osu!. Then the value of `name` and `avatar` will be the same as osu! infomation of the project user, which rendering priority is higher than local configurations.

You can decide whether the personal infomation in project is linked to osu! information by setting the value of `uid`.

### avatar

- Type: `string`
- Default: `'/config/image/user/avatar.jpg'`

Avatar of the project user that shows on the homepage. The file saves on the path of `/config/image/user/` with default file format `.jpg` .

Please note that the `avatar.jpg` means a file formatted as `.jpg` named as `avatar`, so if your avatar file is a `.png` formatted named as `photo`, you should set the value as `/config/image/user/photo.png`.

You can decide whether this parameter is linked to osu! information by setting the value of `uid`.

### activeDate

- Type: `string`
- Default: `''`

Customize the start date of a certain event (date formatted as `YYYY-MM-DD`).This date could signify when you first started playing osu! or when you began your journey as a osu! Staff. Once you set the `activeDate` and `character`, the homepage will show the calculated total duration text.

Need `character` to be not null. If `character` is null, both parameters will be using their default values.

> Example: parameters set as follows: `activeDate: 2022-06-21'` , `character: 'Staff'`, the homepage will display the following text:
>
> *You have been Staff for 786 days ✨*

### character

- Type: `string`
- Default: `''`

Customize the role text. It's a definition you give to yourself, and it does not need to be related to osu!. Once you set the `activeDate` and `character`, the homepage will show the calculated total duration text.

Need `activeDate` to be not null. If `activeDate` is null, both parameters will be using their default values.

Text rendering may be affected by the browser's compatibility.

### dailyWords

- Type: `object`

Daily quote (or Daily Word). The homepage will display corresponding text at different periods of the day to reflect the passage of time.You can customize the quotes to decorate the homepage or to motivate yourself.

#### dailyWords.morning

- Type: `string`
- Default: `'Good morning ☕️'`

Daily words that are showing in the forenoon. (6:00 AM to 12:00 AM)

#### dailyWords.afternoon

- Type: `String`
- Default: `'Good afternoon 🍵'`

Daily words that are showing in the afternoon. (1:00 PM to 6:00 PM)

#### dailyWords.evening

- Type: `string`
- Default: `'Good evening 🌛'`

Daily words that are showing at nighttime. (7:00 PM to 12:00 PM)

#### dailyWords.night

- Type: `string`
- Default: `'Sweet dreams to good night 😴'`

Daily words that are showing before dawn. (1:00 AM to 5:00 AM)

### language

- Type: `'zh' | 'en'`
- Default: `'zh'`

The project display language supports Simplified Chinese and English, and the default display language is Simplified Chinese.

### theme

- Type: `'light' |'dark '`
- Default: `'light'`

The project theme supports both daytime and nighttime modes, and the default theme is daytime mode.

## Default Configurations

```js
// config template see here: https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js-en#default-configurations
window.user = {
  // username
  name: 'Guest',
  // user id
  uid: 0,
  // user avatar path
  avatar: '/config/image/user/avatar.jpg',
  // starting date of the event
  activeDate: '',
  // character
  character: '',
  // daily quotes
  dailyWords: {
    morning: 'Good morning ☕️',
    afternoon: 'Good afternoon 🍵',
    evening: 'Good evening 🌛',
    night: 'Sweet dreams to good night 😴',
  },
  // display language
  language: 'zh',
  // project theme
  theme: 'light',
};
```
