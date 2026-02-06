
# External Org Migrations

*This model accepts additional fields of type array.*

## Structure

`ExternalOrgMigrations`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `current` | [`Current[]`](../../doc/models/current.md) | Required | - | getCurrent(): array | setCurrent(array current): void |
| `dateUpdated` | `int` | Required | - | getDateUpdated(): int | setDateUpdated(int dateUpdated): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "current": [
    {
      "date_started": 84,
      "team_id": "team_id0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "date_updated": 8,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

