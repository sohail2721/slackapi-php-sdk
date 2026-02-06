
# Current

*This model accepts additional fields of type array.*

## Structure

`Current`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dateStarted` | `int` | Required | - | getDateStarted(): int | setDateStarted(int dateStarted): void |
| `teamId` | `string` | Required | - | getTeamId(): string | setTeamId(string teamId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date_started": 30,
  "team_id": "team_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

