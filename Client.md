---
Object that controls what your bot does, listens for events, creates slash commands, etc.

------
### Constructor
discord.Client(token)
| Parameter  | Type   | Optional |
| ---------  | ----   | -------- |
| token      | string |   ❌    |

-----
### Properties
| Name  | Type   | Description |
| ----- | ----   | ----------- |
| token | string | Bot token you passed in constructor |
| user | User/nil | Bot's user object (is nil when not logged in) |
| application | [Application](https://discord.com/developers/docs/resources/application#application-object)/nil | Bot's application (is nil when not logged in) |

------
### Methods
#### emit(event,...)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| event | string | ❌ |

Emits event with given parameters.

**Returns** nil

---
#### on(event,function)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| event | string | ❌ |
| function | function | ❌ |

Creates new event listener.

**Returns** nil

---
#### getChannel(id)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| id | string | ❌ |

Gets channel by it's id.

**Returns** Channel

---
#### registerGuildCommand(guildId,data)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| guildId | string | ❌ |
| data | table/[Slash Command Payload](https://discord.com/developers/docs/tutorials/upgrading-to-application-commands#example-payload) | ❌ |

Registers slash command in guild.

**Returns** nil

---
#### registerCommand(data)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| data | table/[Slash Command Payload](https://discord.com/developers/docs/tutorials/upgrading-to-application-commands#example-payload) | ❌ |

Registers slash command globally

**Returns** nil

---
#### bulkEditGuildCommands(guildId,data)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| guildId | string | ❌ |
| data | array of [slash command payloads](https://discord.com/developers/docs/tutorials/upgrading-to-application-commands#example-payload) | ❌ |

Creates/Edits slash commands in a guild.

**Returns** nil

---
#### bulkEditCommands(data)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| data | array of [slash command payloads](https://discord.com/developers/docs/tutorials/upgrading-to-application-commands#example-payload) | ❌ |

Creates/Edits slash commands globally.

**Returns** nil

---