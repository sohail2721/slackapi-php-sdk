
# Bot Profile Object

*This model accepts additional fields of type array.*

## Structure

`BotProfileObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `appId` | `string` | Required | **Constraints**: *Pattern*: `^A[A-Z0-9]{1,}$` | getAppId(): string | setAppId(string appId): void |
| `deleted` | `bool` | Required | - | getDeleted(): bool | setDeleted(bool deleted): void |
| `icons` | [`Icons`](../../doc/models/icons.md) | Required | - | getIcons(): Icons | setIcons(Icons icons): void |
| `id` | `string` | Required | **Constraints**: *Pattern*: `^B[A-Z0-9]{8,}$` | getId(): string | setId(string id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `teamId` | `string` | Required | **Constraints**: *Pattern*: `^[T][A-Z0-9]{2,}$` | getTeamId(): string | setTeamId(string teamId): void |
| `updated` | `int` | Required | - | getUpdated(): int | setUpdated(int updated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "app_id": "app_id4",
  "deleted": false,
  "icons": {
    "image_36": "image_362",
    "image_48": "image_488",
    "image_72": "image_722",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "id": "id2",
  "name": "name2",
  "team_id": "team_id6",
  "updated": 94,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

