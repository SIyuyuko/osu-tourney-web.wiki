## Introduction

`banner.js` saves banner configurations for homepage display.

Banners are similar to widgets on mobile desktop, which can quickly display some information of applications. It is located in the upper right corner of the homepage and can serve as a decoration or reminder according to the configurations.

## Options

### bannerType

- Type: `'event' | 'cover'`
- Default: `'event'`

Banner type. The style and function of banner varies depending on the value.

- `'event'`: Countdown event banner. Used with `event`, `eventTime`, and `eventEndTips`.
- `'cover'`: Wallpaper banner. Used with `coverList`, `showOsuCover`, and `autoPlayCover`.

### event

- Type: `string`
- Default: `''`

Name of countdown event.

Need to be used with `eventTime`. If one of them is the default value, the banner will not be displayed.

### eventTime

- Type: `string`
- Default: `''`

The countdown time is formatted as 'YYYY-MM-DD hh:mm'.

Need to be used with `'event'`. If one of them is the default value, the banner will not be displayed.

> Example: At 10 pm of August 3, 2024, the value is '2024-08-03 22:00' .

### eventEndTips

- Type: `string`
- Default: `'Time is over.'`

End prompt of countdown. When the countdown ends, the text will appear.

### coverList

- Type: `array`
- Default: `[]`

Wallpaper list. The list is based on image with a string address wrapped in `''`.

The image address supports both local file path and network link, the default configurations contain each type of address as follows:

1. Local file path: The file needs to be located under `/config/image/`, and the file name and file type in the path should correspond exactly.

2. Network link: A direct link to view the image in the browser.

### showOsuCover

- Type: `boolean`
- Default: `false`

whether to add osu! profile cover to the wallpaper list. After configuring [`uid`](https://github.com/SIyuyuko/osu-tourney-web/wiki/user.js-en#uid), user can decide whether to load it by setting this option.

### autoPlayCover

- Type: `boolean`
- Default: `true`

Whether to automatically play the wallpaper list.

## Default configurations

```js
// config template see here: https://github.com/SIyuyuko/osu-tourney-web/wiki/banner.js-en#default-configurations
window.banner = {
  // banner type
  bannerType: 'event',
  // event name
  event: '',
  // eevent time
  eventTime: '',
  // the prompt when event ends
  eventEndTips: "Time is over. ",
  // wallpaper List
  coverList: ['/config/image/banner/cover.jpeg', ' https://assets.ppy.sh/user-cover-presets/21/4e70615c027f579b2a887ec492857fb342fc0fc7f5586db62a9a67f115638c94.jpeg '],
  // whether to load osu! profile cover
  showOsuCover: false,
  // whether to automatically play the wallpaper list
  autoPlayCover: true,
};
```
