
# Migration Exchange Success Schema

Schema for successful response from migration.exchange method

*This model accepts additional fields of type array.*

## Structure

`MigrationExchangeSuccessSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `enterpriseId` | `string` | Required | - | getEnterpriseId(): string | setEnterpriseId(string enterpriseId): void |
| `invalidUserIds` | `?(string[])` | Optional | - | getInvalidUserIds(): ?array | setInvalidUserIds(?array invalidUserIds): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `teamId` | `string` | Required | **Constraints**: *Pattern*: `^[T][A-Z0-9]{2,}$` | getTeamId(): string | setTeamId(string teamId): void |
| `userIdMap` | `?array` | Optional | - | getUserIdMap(): ?array | setUserIdMap(?array userIdMap): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "enterprise_id": "enterprise_id8",
  "ok": "True",
  "team_id": "team_id8",
  "invalid_user_ids": [
    "invalid_user_ids6"
  ],
  "user_id_map": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

