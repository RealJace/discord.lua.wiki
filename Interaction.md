---
Object that represents interaction.

-----
### Properties
| Name  | Type   | Description |
| ----- | ----   | ----------- |
| id | string | Interaction's id |
| applicationId | string | Interaction's application id |
| type | enum/integer | Interaction's type

------
### Methods
#### reply(content)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| content | string/table | ❌ |

Responds the interaction.

**Returns** nil

---
#### createFollowup(content)
| Parameter | Type | Optional |
| --------- | ---- | -------- |
| content | string/table | ❌ |

Creates followup to interaction.

**Returns** nil