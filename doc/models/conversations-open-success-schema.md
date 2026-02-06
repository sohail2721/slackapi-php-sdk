
# Conversations Open Success Schema

Schema for successful response from conversations.open method when opening channels, ims, mpims

*This model accepts additional fields of type array.*

## Structure

`ConversationsOpenSuccessSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `alreadyOpen` | `?bool` | Optional | - | getAlreadyOpen(): ?bool | setAlreadyOpen(?bool alreadyOpen): void |
| `channel` | `array` | Required | - | getChannel(): array | setChannel(array channel): void |
| `noOp` | `?bool` | Optional | - | getNoOp(): ?bool | setNoOp(?bool noOp): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "channel": {
    "key1": "val1",
    "key2": "val2"
  },
  "ok": "True",
  "already_open": false,
  "no_op": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

