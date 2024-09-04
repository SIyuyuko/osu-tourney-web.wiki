## Introduction

`mappool.js` saves mappool configurations and is used to manage rounds of mappools for different tournaments.

## Options

### list

- Type: `array`
- Default: `[]`

Tournament list, an array of objects. Each object in array stands for one tournament and is wrapped by `{}`. A typical structure of the object is as follows:

```js
{
  title: "",
  children: []
}
```

#### title

- Type: `string`
- Default: `''`

Name of the tournament that appears within mappool list as a card.

#### children

- Type: `array`
- Default: `[]`

Round list, an array of objects. A tournament usually has one or more mappools. Each object in array stands for one round of mappool and is wrapped by `{}`. A typical structure of the object is as follows:

```js
{
  title:"",
  map:[],
  isDefault:false
}
```

- title

  - Type: `string`
  - Default: `''`

  Round name that appears above each round of mappool as title.

- map

  - Type: `array`
  - Default: `[]`

  Mappool list, an array of objects. Each object stands for a beatmap wrapped by `{}`. Each list should contain at least one beatmap. The structure of beatmap object is as follows:

	```js
	{
          mod: "",
          index: "",
          id: 0,
	}
	```

  - mod

    - Type: `string`
    - Default: `''`

    Mod, which the beatmap should be played with. Currently `NM`, `HD`, `HR`, `DT`, `FM`, `TB` and `EX` are supported.

    The order of mods doesn't matter, which means you can arrange your mappool starting from arbitrary mods instead of always `NM`.
  
  - index

    - Type: `string`
    - Default: `''`

    Position of beatmap. It should be a string of a number larger or equal to `1` and wrapped by `''`. The website will render mappool in the order of map list in **top-down**.

    If there's only one beatmap corresponding to the mod, `index` could be set as default and beatmap position won't be rendered.

    > Example: If there's only one beatmap in `TB` mod, set `index` from `1` to `''` then it will render the beatmap mod tag as `TB` instead of `TB1`.

  - id

    - Type: `number`
    - Default: `0`

    Beatmap ID.

- isDefault

  - Type: `boolean`
  - Default: `false`

  Whether this mappool is displayed at homepage by default. When set as `true`, this mappool will be displayed at homepage first and highlighted.

  If `isDefault` of all mappools were set to `false`, i.e. not setting default displayed mappool, the website will set the displayed mappool with the first mappool of the tournament which depends on the value of `homeMappool`.

### homeMappool

- Type: `string`
- Default: `''`

Tournament displayed at homepage by default. All rounds of mappools can be checked conveniently at homepage.

Please ensure its value in line with the name of existing tournaments. If there's a mismatch or its value was set to default, no mappool will be displayed at homepage.

## Default Configurations

```js
// config template see here: https://github.com/SIyuyuko/osu-tourney-web/wiki/mappool.js-en#default-configurations
window.mappool = {
  // Tournament list
  list: [
    {
      // Name of Tournament
      title: 'YHC SE 2024',
      // Round list
      children: [
        {
          // Name of Round
          title: 'Round 1',
          // Beatmap list: Mod, Index, Beatmap ID
          map: [
            { mod: 'HD', index: 1, id: 3448524 },
            { mod: 'HD', index: 2, id: 2246286 },
            { mod: 'HD', index: 3, id: 3996306 },
            { mod: 'HD', index: 4, id: 4348480 },
            { mod: 'HD', index: 5, id: 4637992 },
            { mod: 'HD', index: 6, id: 4570592 },
            { mod: 'NM', index: 1, id: 4150055 },
            { mod: 'NM', index: 2, id: 1988775 },
            { mod: 'DT', index: 1, id: 2691260 },
            { mod: 'DT', index: 2, id: 2709933 },
            { mod: 'FM', index: 1, id: 4493040 },
            { mod: 'FM', index: 2, id: 2043907 },
            { mod: 'FM', index: 3, id: 3871651 },
            { mod: 'EX', index: '', id: 4285919 },
          ],
          isDefault: false,// whether displayed at homepage first
        },
        {
          // Name of Round
          title: 'Round 2',
          // Beatmap list: Mod, Index, Beatmap ID
          map: [
            { mod: 'HD', index: 1, id: 2515480 },
            { mod: 'HD', index: 2, id: 4343206 },
            { mod: 'HD', index: 3, id: 4316845 },
            { mod: 'HD', index: 4, id: 2831914 },
            { mod: 'HD', index: 5, id: 2900096 },
            { mod: 'HD', index: 6, id: 3994398 },
            { mod: 'NM', index: 1, id: 4414842 },
            { mod: 'NM', index: 2, id: 2650194 },
            { mod: 'DT', index: 1, id: 4483498 },
            { mod: 'DT', index: 2, id: 2443502 },
            { mod: 'FM', index: 1, id: 3763493 },
            { mod: 'FM', index: 2, id: 4444344 },
            { mod: 'FM', index: 3, id: 2169428 },
            { mod: 'TB', index: '', id: 2140353 },
          ],
          isDefault: true,// whether displayed at homepage first
        },
      ],
    },
  ],
  // Default tournament
  homeMappool: 'YHC SE 2024',
};
```
