## 介绍

`tournament.js` 保存比赛配置，用于管理不同比赛的参赛玩家、比赛信息展示。

## 选项

### list

- 类型：`array`
- 默认值：`[]`

比赛列表。列表以比赛为单位，是一个对象，用 `{}` 包裹。比赛对象结构如下：

```js
{
	title: '',
	fullTitle: '',
	poster: '',
	time: '',
	mode: '',
	type: '',
	mainSheetUrl: '',
	status: '',
	players: 0,
	team: []
}
```

#### title

- 类型：`string`
- 默认值：`''`

比赛的简写名称。

> 例：OWC 2023

#### fullTitle

- 类型：`string`
- 默认值：`''`

比赛的完整名称。

> 例：osu! World Cup 2023

#### poster

- 类型：`string`
- 默认值：`''`

比赛图片，如海报、宣传图等。文件存放路径在 `/config/image/tournament/` 下。

#### time

- 类型：`string`
- 默认值：`''`

比赛时间，描述整个比赛举办时间段。

#### mode

- 类型：`string`
- 默认值：`''`

游戏模式。

#### type

- 类型：`string`
- 默认值：`''`

比赛类型，简要描述比赛性质（个人赛、团队赛、组队规模等）。

#### mainSheetUrl

- 类型：`string`
- 默认值：`''`

比赛主表格/网站链接。可通过配置该值快速跳转至比赛相关网页。

#### status

- 类型：`string`
- 默认值：`''`

比赛状态，描述当前比赛是否进行或结束。内置选项为：`active`、`concluded`。

#### players

- 类型：`number`
- 默认值：`0`

参赛玩家数量。

#### team

- 类型：`array`
- 默认值：`[]`

参赛队伍。每个队伍是一个对象，用 `{}` 包裹。队伍对象结构如下：

```js
{
	name:"",
	player:[]
}
```

- name

  - 类型：`string`
  - 默认值：`''`

  队伍名称。以标题形式出现在每个队伍上。

- player

  - 类型：`array`
  - 默认值：`[]`

  玩家列表。将玩家 ID 逐个放入 `[]`，并用 `,` 隔开。网页会根据玩家列表**从左往右**的顺序，依次渲染，同时提供快速跳转玩家主页和邀请进入房间指令的功能。

  当玩家因为某些原因导致账号不存在时，邀请进入房间指令不可用。

### homeMappool

- 类型：`string`
- 默认值：`''`

主页默认比赛，可以在主页快速查看该比赛信息。

请确保赋值与已有的比赛名称对应，若值不匹配或为默认值，主页将不显示比赛。

## 默认配置

```js
// 配置模版：https://github.com/SIyuyuko/osu-tourney-web/wiki/tournament.js#默认配置
window.tournament = {
	// 比赛列表
	list: [{
		// 比赛名称
		title: 'YHC SE 2024',
		// 比赛全称
		fullTitle: "Yuyuko's Hidden Cup Season Experimental 2024",
		// 比赛图片
		poster: '/config/image/tournament/yhcse2024.png',
		// 比赛时间
		time: '2024.7 - 2024.8',
		// 游戏模式
		mode: 'osu',
		// 比赛形式
		type: '2v2 Team VS',
		// 主表格/网站链接
		mainSheetUrl: 'https://docs.qq.com/sheet/DUlFBamNmeWFMVFZV',
		// 比赛状态
		status: 'active',
		// 玩家数量
		players: 16,
		// 队伍
		team: [
			{
				name: 'Oh Bhou',
				player: [13795588, 20971891, 32620473, 15525823]
			},
			{
				name: 'Pata-Mon 粉丝团',
				player: [13013147, 15868788, 1814662, 32289237]
			},
			{
				name: '汉堡王粉丝团',
				player: [6149313, 9037287, 13888511, 16849347]
			},
			{
				name: '未命名',
				player: [17823832, 19244792, 6911753, 32620473]
			}
		]
	}, {
		// 比赛名称
		title: 'YHC S4',
		// 比赛全称
		fullTitle: "Yuyuko's Hidden Cup Season 4",
		// 比赛图片
		poster: '/config/image/tournament/yhcs4.png',
		// 比赛时间
		time: '2024.1 - 2024.2',
		// 游戏模式
		mode: 'osu',
		// 比赛形式
		type: '4v4 Team VS',
		// 主表格/网站链接
		mainSheetUrl: '',
		// 比赛状态
		status: 'concluded',
		// 玩家数量
		players: 58,
	}],
	// 主页默认比赛
	homeTournament: 'YHC SE 2024'
};
```
