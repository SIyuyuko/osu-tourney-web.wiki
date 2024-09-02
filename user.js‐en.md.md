## Introduction

`user.js`saves the personal information and custom texts of the user, which will be displayed on the homepage.

## Optional Parameters

### name

- Type: `string`
- Default value: `'Guest'`

this parameter will be shown on the homepage. You can customize it with any name. (which means it has nothing to do with your osu! username.)
Text rendering may be affected by the web browser's compatibility.

### uid

- Type: `number`
- Default value: `0`

osu! user id of the project user.

when the value of `uid` is set as 0, `name` and `avatar` will use the default value as well.
when the value of `uid` is set as the osu! ID of the project user, it will automatically retrieve the osu! stats. if the value of `name` and `avatar` is the same as osu! stats, it will overwrite the local configurations.


You can decide whether this parameter is linked to osu! information by setting the value of `uid`.

### avatar

- Type: `string`
- Default value: `'/config/image/user/avatar.jpg'`

Path to the avatar of the user, shown on the homepage.
Avatar file saves on the path of  `/config/image/user/`.
Default format: `.jpg` .

please note that the `avatar.jpg` means a file formatted as `.jpg` and named as `avatar`, so if your avatar file is a `.png` formatted named as `photo`, you should set the value as `/config/image/user/photo.png`.


You can decide whether this parameter is linked to osu! information by setting the value of `uid`.

### activeDate

- Type: `string`
- Default value: `''`

Customize the start date of a certain event (date formatted as `YYYY-MM-DD`). 
This date could signify when you first started playing osu! or when you began your journey as a osu! Staff.
Once you set the `activeDate` and `character`, the homepage will show the calculated total duration text.

Need `character` to be not null. If `character` is null, both parameters will be using their default values.

> Example: parameters set as follows: `activeDate: 2022-06-21'` `character: 'Staff' `, the homepage will display the following text: 
> *786 days have elapsed since you first became Staff*

### character

- Type: `string`
- Default value: `''`

Customize the role text. It's a definition you give to yourself. and it does not need to be related to osu!.
Once you set the `activeDate` and `character`, the homepage will show the calculated total duration text.
Need `activeDate` to be not null. If `activeDate` is null, both parameters will be using their default values.
Text rendering may be affected by the web browser's compatibility.

### dailyWords

- Type: `object`

Daily quote (or Daily Word). The homepage will display corresponding text at different periods of the day to reflect the passage of time.
You can customize the quotes to decorate the homepage or to motivate yourself.

#### dailyWords.morning

- Type: `string`
- Default value: `'一日之计在于晨'`

Daily words that are showing in the forenoon. (6:00 AM to 12:00 AM)
#### dailyWords.afternoon

- Type: `String`
- Default value: `'蝉在叫，Staff坏掉'`

Daily words that are showing in the afternoon. (1:00 PM to 6:00 PM)
#### dailyWords.evening

- Type: `string`
- Default value: `'夜深了，还在努力肝主表格吗'`

Daily words that are showing at nighttime. (7:00 PM to 12:00 PM)
#### dailyWords.night

- Type: `string`
- Default value: `'Good night 😴'`

Daily words that are showing before dawn. (1:00 AM to 5:00 AM)

## Default Configurations

```js
window.user = {
  // username
  name: 'Guest',
  // user id
  uid: 0,
  // user avatar path
  avatar: '/config/image/user/avatar.jpg',
  // Starting date of the event
  activeDate: '',
  // character
  character: '',
  // daily quotes
  dailyWords: {
    morning: '一日之计在于晨',
    afternoon: '蝉在叫，Staff坏掉',
    evening: '夜深了，还在努力肝主表格吗',
    night: 'Good night 😴',
  },
};
```
