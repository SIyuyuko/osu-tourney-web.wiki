## Introduction

`tournament.js` saves tournament configurations and is used to manage participating players or display information of different tournaments.

## Options

### list

- Type: `array`
- Default: `[]`

Tournament list, an array of objects. Each object in array stands for one tournament and is wrapped by `{}`. A typical structure of the object is as follows:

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

- Type: `string`
- Default: `''`

The abbreviated name of the tournament.

> Example: OWC 2023

#### fullTitle

- Type: `string`
- Default: `''`

The complete name of the tournament.

> Example: osu! World Cup 2023

#### poster

- Type: `string`
- Default: `''`

Tournament covers, such as posters, promotional images. The file path is under `/config/image/tournament/`.

#### time

- Type: `string`
- Default: `''`

Tournament time that describes the entire duration of the tournament.

#### mode

- Type: `string`
- Default: `''`

Game mode.

#### type

- Type: `string`
- Default: `''`

Type of tournament that briefly describes the nature of the tournament (solo tournament, team tournament, team size, etc).

#### mainSheetUrl

- Type: `string`
- Default: `''`

Mainsheet/website link of the tournament. This value can be configured to quickly redirect to web pages related with tournament.

#### status

- Type: `string`
- Default: `''`

Tournament status that describes whether the current one is ongoing or has ended. The built-in options are: `active` and `concluded`.

#### players

- Type: `number`
- Default: `0`

Number of participating players.

#### team

- Type: `array`
- Default: `[]`

Participating teams, an array of objects. Each object in array stands for one team and is wrapped by `{}`. A typical structure of the object is as follows:

```js
{
	name:"",
	player:[]
}
```

- name

  - Type: `string`
  - Default: `''`

  Team name that appears in the form of titles on each team.

- player

  - Type: `array`
  - Default: `[]`

  Player list. Place player IDs one by one into the `[]` and separate them with `,`. The webpage will be rendered in the order of player list **from left to right**, while providing the function of quickly jumping to the player homepage and inviting to enter the room command.

  When a player's account does not exist for some reason, the invitation command is not available.

### homeMappool

- Type: `string`
- Default: `''`

The default tournament on the homepage allows for quick viewing of the tournament information.

Please ensure that the assigned value corresponds to the existing tournament name. If the value does not match or is the default value, the homepage will not display the tournament.

## Default Configurations

```js
// config template see here: https://github.com/SIyuyuko/osu-tourney-web/wiki/tournament.js-en#default-configurations
window.tournament = {
	// tournament list
	list: [{
		// abbreviated name of the tournament
		title: 'YHC SE 2024',
		// complete name of the tournament
		fullTitle: "Yuyuko's Hidden Cup Season Experimental 2024",
		// tournament covers
		poster: '/config/image/tournament/yhcse2024.png',
		// tournament time
		time: '2024.7 - 2024.8',
		// game mode
		mode: 'osu',
		// match type
		type: '2v2 Team VS',
		// mainsheet/website link of the tournament
		mainSheetUrl: 'https://docs.qq.com/sheet/DUlFBamNmeWFMVFZV',
		// tournament status
		status: 'active',
		// number of participating players
		players: 16,
		// participating teams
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
		// abbreviated name of the tournament
		title: 'YHC S4',
		// complete name of the tournament
		fullTitle: "Yuyuko's Hidden Cup Season 4",
		// tournament covers
		poster: '/config/image/tournament/yhcs4.png',
		// tournament time
		time: '2024.1 - 2024.2',
		// game mode
		mode: 'osu',
		// match type
		type: '4v4 Team VS',
		// mainsheet/website link of the tournament
		mainSheetUrl: '',
		// tournament status
		status: 'concluded',
		// number of participating players
		players: 58,
	}],
	// 主页默认比赛
	homeTournament: 'YHC SE 2024'
};
```
