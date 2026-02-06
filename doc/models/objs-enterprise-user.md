
# Objs Enterprise User

*This model accepts additional fields of type array.*

## Structure

`ObjsEnterpriseUser`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `enterpriseId` | `string` | Required | **Constraints**: *Pattern*: `^[E][A-Z0-9]{8,}$` | getEnterpriseId(): string | setEnterpriseId(string enterpriseId): void |
| `enterpriseName` | `string` | Required | - | getEnterpriseName(): string | setEnterpriseName(string enterpriseName): void |
| `id` | `string` | Required | **Constraints**: *Pattern*: `^[WU][A-Z0-9]{8,}$` | getId(): string | setId(string id): void |
| `isAdmin` | `bool` | Required | - | getIsAdmin(): bool | setIsAdmin(bool isAdmin): void |
| `isOwner` | `bool` | Required | - | getIsOwner(): bool | setIsOwner(bool isOwner): void |
| `teams` | `string[]` | Required | **Constraints**: *Unique Items Required*, *Pattern*: `^[T][A-Z0-9]{2,}$` | getTeams(): array | setTeams(array teams): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "enterprise_id": "enterprise_id0",
  "enterprise_name": "enterprise_name0",
  "id": "id0",
  "is_admin": false,
  "is_owner": false,
  "teams": [
    "teams3",
    "teams4",
    "teams5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

