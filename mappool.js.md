## 介绍

`mappool.js` 保存图池配置，用于管理不同比赛的各轮图池。

## 选项

### list

- 类型：`array`
- 默认值：`[]`

图池列表。列表以比赛为单位，是一个对象，用 `{}` 包裹。比赛对象结构如下：

```js
{
  title:"",
  children:[]
}
```

#### title

- 类型：`string`
- 默认值：`''`

图池比赛名称。以卡片形式出现在图池列表中。

#### children

- 类型：`array`
- 默认值：`[]`

子图池列表。一个比赛通常有一个或多个图池，每个图池是一个对象，用 `{}` 包裹。图池对象结构如下：

```js
{
  title:"",
  map:[],
  isDefault:false
}
```

- title

  - 类型：`string`
  - 默认值：`''`

  图池名称。以标题形式出现在每轮图池上。

- map

  - 类型：`array`
  - 默认值：`[]`

  谱面列表，每轮图池至少有一张谱面，每个谱面是一个对象，用 `{}` 包裹。谱面对象结构如下：

  ```js
  {
    mod:"",
    index:"",
    id:0,
  }
  ```
  
  - mod

    - 类型：`string`
    - 默认值：`''`

    谱面模组。目前支持模组：`NM` 、 `HD` 、 `HR` 、 `DT` 、 `FM` 、 `EZ` 、 `TB` 、 `EX` 。

    图池里模组的顺序是可调的，这意味着你的图池无需每次都从 `NM` 模组开始排列。

  - index

    - 类型：`string`
    - 默认值：`''`

    谱面位置，是一个大于或等于 `1` 的数字字符串，用 `''` 包裹。网页会根据谱面列表**从上往下**的顺序，依次渲染图池。

    如果某个模组的谱面只有一张，可以将 `index` 设为默认值，渲染该谱面的模组标签时不会显示谱面位置。

    > 例：当 `TB` 模组只有一张图时，将 `index` 从 `1` 设为 `''`，则该谱面模组标签为 `TB` 而非 `TB1` 。

  - id

    - 类型：`number`
    - 默认值：`0`

    谱面 ID 。
  
- isDefault

  - 类型：`boolean`
  - 默认值：`false`
  
  是否在主页默认显示。当值为 `true` 时，该图池将会默认出现在主页上，并高亮标记。

  若所有图池的 `isDefault` 值均为 `false` ，即不设置默认显示图池，网页将会根据设置的 `homeMappool` 值将默认显示图池设置为该比赛的第一轮图池。

### homeMappool

- 类型：`string`
- 默认值：`''`

主页默认图池比赛，可以在主页快速查看该比赛的全部图池。

请确保赋值与已有的图池比赛名称对应，若值不匹配或为默认值，主页将不显示图池。

## 默认配置

```js
// 配置模版：https://github.com/SIyuyuko/osu-tourney-web/wiki/mappool.js#默认配置
window.mappool = {
  // 图池列表
  list: [
    {
      // 图池比赛名称
      title: 'YHC SE 2024',
      // 子图池列表
      children: [
        {
          // 图池名称
          title: 'Round 1',
          // 谱面 模组mod 序号index 谱面ID id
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
          isDefault: false,// 是否在主页默认显示
        },
        {
          // 图池名称
          title: 'Round 2',
          // 谱面 模组mod 序号index 谱面ID id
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
          isDefault: true,// 是否在主页默认显示
        },
      ],
    },
  ],
  // 默认图池比赛
  homeMappool: 'YHC SE 2024',
};
```
