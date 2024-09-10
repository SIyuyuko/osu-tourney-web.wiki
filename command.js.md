## 介绍

`command.js` 保存自定义比赛指令配置。

## 选项

### list

- 类型：`array`
- 默认值：`[]`

指令列表。列表以指令为单位，是一个对象，用 `{}` 包裹。指令对象结构如下：

```js
{
  name:"",
  type:"",
  cmd:""
}
```

#### name

- 类型：`string`
- 默认值：`''`

指令名称，描述指令用法。以标题形式出现在指令列表中。

#### type

- 类型：`string`
- 默认值：`''`

指令类型。每个指令类型值是唯一的，如果需要添加新的指令，应当确保新的指令类型与默认指令不同。

#### cmd

- 类型：`string`
- 默认值：`''`

指令文字。

## 默认配置

```js
// 配置模版：https://github.com/SIyuyuko/osu-tourney-web/wiki/command.js#默认配置
window.command = {
  list: [
    // 默认指令
    { name: '创建房间', type: 'create', cmd: '!mp make' },
    { name: '设置房间密码', type: 'password', cmd: '!mp password' },
    { name: '邀请玩家', type: 'invite', cmd: '!mp invite' },
    { name: '设置裁判', type: 'ref', cmd: '!mp addref' },
    { name: '设置房间属性', type: 'room', cmd: '!mp set' },
    { name: '改变谱面', type: 'map', cmd: '!mp map' },
    { name: '指定模组', type: 'mod', cmd: '!mp mods' },
    { name: '开始比赛', type: 'start', cmd: '!mp start' },
    { name: '设置倒计时', type: 'timer', cmd: '!mp timer' },
    { name: '中止比赛', type: 'abort', cmd: '!mp abort' },
    { name: '中止倒计时', type: 'timerabort', cmd: '!mp aborttimer' },
    { name: 'Pick提示语', type: 'pick', cmd: 'Next team to pick:' },
    { name: 'Ban提示语', type: 'ban', cmd: 'Next team to ban:' },
    // 自定义指令添加在下方……
  ]
};
```
