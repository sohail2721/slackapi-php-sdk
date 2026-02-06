
# Team Integration Logs Schema

Schema for successful response from team.integrationLogs method

*This model accepts additional fields of type array.*

## Structure

`TeamIntegrationLogsSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `logs` | [`Log[]`](../../doc/models/log.md) | Required | **Constraints**: *Minimum Items*: `1`, *Unique Items Required* | getLogs(): array | setLogs(array logs): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `paging` | [`PagingObject`](../../doc/models/paging-object.md) | Required | - | getPaging(): PagingObject | setPaging(PagingObject paging): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "logs": [
    {
      "admin_app_id": "admin_app_id6",
      "app_id": "app_id8",
      "app_type": "app_type2",
      "change_type": "change_type8",
      "channel": "channel6",
      "date": "date4",
      "scope": "scope6",
      "service_id": "service_id8",
      "service_type": "service_type4",
      "user_id": "user_id6",
      "user_name": "user_name4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "ok": "True",
  "paging": {
    "count": 56,
    "page": 26,
    "pages": 150,
    "per_page": 194,
    "spill": 246,
    "total": 6,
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

