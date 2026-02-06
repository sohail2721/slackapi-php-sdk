
# Reminders Info Schema

Schema for successful response from reminders.info method

*This model accepts additional fields of type array.*

## Structure

`RemindersInfoSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `reminder` | [`ObjsReminder`](../../doc/models/objs-reminder.md) | Required | - | getReminder(): ObjsReminder | setReminder(ObjsReminder reminder): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ok": "True",
  "reminder": {
    "complete_ts": 136,
    "creator": "creator8",
    "id": "id0",
    "recurring": false,
    "text": "text0",
    "time": 38,
    "user": "user0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

