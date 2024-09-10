## Introduction

`command.js` saves custom tournament command configurations.

## Options

### list

- Type: `array`
- Default: `[]`

Command list, an array of objects. Each object in array stands for one command and is wrapped by `{}`. A typical structure of the object is as follows:

```js
{
  name:"",
  type:"",
  cmd:""
}
```

#### name

- Type: `string`
- Default: `''`

Command name that describes the usage of it. It appears in the command list as a title.

#### type

- Type: `string`
- Default: `''`

Command type. Each command type value is unique, and if a new command needs to be added, it should be ensured that the new command type is different from the default command.

#### cmd

- Type: `string`
- Default: `''`

Command text.

## Default Configurations

```js
// config template see here: https://github.com/SIyuyuko/osu-tourney-web/wiki/command.js-en#default-configurations
window.command = {
  list: [
    // default commands
    { name: 'create room', type: 'create', cmd: '!mp make' },
    { name: 'set password', type: 'password', cmd: '!mp password' },
    { name: 'invite player to the room', type: 'invite', cmd: '!mp invite' },
    { name: 'set referee', type: 'ref', cmd: '!mp addref' },
    { name: 'set various room properties', type: 'room', cmd: '!mp set' },
    { name: 'change the beatmap', type: 'map', cmd: '!mp map' },
    { name: 'apply mods', type: 'mod', cmd: '!mp mods' },
    { name: 'start the match', type: 'start', cmd: '!mp start' },
    { name: 'set a timer', type: 'timer', cmd: '!mp timer' },
    { name: 'abort the match', type: 'abort', cmd: '!mp abort' },
    { name: 'abort the timer', type: 'timerabort', cmd: '!mp aborttimer' },
    { name: 'tip words for pick', type: 'pick', cmd: 'Next team to pick:' },
    { name: 'tip words for ban', type: 'ban', cmd: 'Next team to ban:' },
    // custom commands add here...
  ]
};
```
