
# Dnd Info Schema

Schema for successful response from dnd.info method

*This model accepts additional fields of type array.*

## Structure

`DndInfoSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dndEnabled` | `bool` | Required | - | getDndEnabled(): bool | setDndEnabled(bool dndEnabled): void |
| `nextDndEndTs` | `int` | Required | - | getNextDndEndTs(): int | setNextDndEndTs(int nextDndEndTs): void |
| `nextDndStartTs` | `int` | Required | - | getNextDndStartTs(): int | setNextDndStartTs(int nextDndStartTs): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `snoozeEnabled` | `?bool` | Optional | - | getSnoozeEnabled(): ?bool | setSnoozeEnabled(?bool snoozeEnabled): void |
| `snoozeEndtime` | `?int` | Optional | - | getSnoozeEndtime(): ?int | setSnoozeEndtime(?int snoozeEndtime): void |
| `snoozeRemaining` | `?int` | Optional | - | getSnoozeRemaining(): ?int | setSnoozeRemaining(?int snoozeRemaining): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "dnd_enabled": false,
  "next_dnd_end_ts": 138,
  "next_dnd_start_ts": 198,
  "ok": "True",
  "snooze_enabled": false,
  "snooze_endtime": 96,
  "snooze_remaining": 96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

