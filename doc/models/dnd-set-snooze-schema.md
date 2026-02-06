
# Dnd Set Snooze Schema

Schema for successful response from dnd.setSnooze method

*This model accepts additional fields of type array.*

## Structure

`DndSetSnoozeSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `snoozeEnabled` | `bool` | Required | - | getSnoozeEnabled(): bool | setSnoozeEnabled(bool snoozeEnabled): void |
| `snoozeEndtime` | `int` | Required | - | getSnoozeEndtime(): int | setSnoozeEndtime(int snoozeEndtime): void |
| `snoozeRemaining` | `int` | Required | - | getSnoozeRemaining(): int | setSnoozeRemaining(int snoozeRemaining): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ok": "True",
  "snooze_enabled": false,
  "snooze_endtime": 8,
  "snooze_remaining": 8,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

