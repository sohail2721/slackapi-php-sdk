
# Prefs 1

*This model accepts additional fields of type array.*

## Structure

`Prefs1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `canThread` | [`?CanThread`](../../doc/models/can-thread.md) | Optional | - | getCanThread(): ?CanThread | setCanThread(?CanThread canThread): void |
| `whoCanPost` | [`?WhoCanPost`](../../doc/models/who-can-post.md) | Optional | - | getWhoCanPost(): ?WhoCanPost | setWhoCanPost(?WhoCanPost whoCanPost): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "can_thread": {
    "type": [
      "type1",
      "type0"
    ],
    "user": [
      "user6",
      "user7"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "who_can_post": {
    "type": [
      "type5",
      "type4"
    ],
    "user": [
      "user0",
      "user1"
    ],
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

