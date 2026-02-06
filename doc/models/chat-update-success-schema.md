
# Chat Update Success Schema

Schema for successful response of chat.update method

*This model accepts additional fields of type array.*

## Structure

`ChatUpdateSuccessSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `channel` | `string` | Required | - | getChannel(): string | setChannel(string channel): void |
| `message` | [`MessageObject1`](../../doc/models/message-object-1.md) | Required | - | getMessage(): MessageObject1 | setMessage(MessageObject1 message): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `text` | `string` | Required | - | getText(): string | setText(string text): void |
| `ts` | `string` | Required | - | getTs(): string | setTs(string ts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "channel": "channel8",
  "message": {
    "attachments": [
      {
        "key1": "val1",
        "key2": "val2"
      },
      {
        "key1": "val1",
        "key2": "val2"
      }
    ],
    "blocks": {
      "key1": "val1",
      "key2": "val2"
    },
    "text": "text0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ok": "True",
  "text": "text6",
  "ts": "ts8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

