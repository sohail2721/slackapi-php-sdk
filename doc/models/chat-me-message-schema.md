
# Chat Me Message Schema

Schema for successful response from chat.meMessage method

*This model accepts additional fields of type array.*

## Structure

`ChatMeMessageSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `channel` | `?string` | Optional | **Constraints**: *Pattern*: `^[CGD][A-Z0-9]{8,}$` | getChannel(): ?string | setChannel(?string channel): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `ts` | `?string` | Optional | **Constraints**: *Pattern*: `^\d{10}\.\d{6}$` | getTs(): ?string | setTs(?string ts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "ok": "True",
  "channel": "channel0",
  "ts": "ts6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

