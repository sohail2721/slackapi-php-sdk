
# Prefs

*This model accepts additional fields of type array.*

## Structure

`Prefs`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `channels` | `string[]` | Required | **Constraints**: *Pattern*: `^[C][A-Z0-9]{2,}$` | getChannels(): array | setChannels(array channels): void |
| `groups` | `string[]` | Required | **Constraints**: *Pattern*: `^[G][A-Z0-9]{8,}$` | getGroups(): array | setGroups(array groups): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "channels": [
    "channels3",
    "channels4",
    "channels5"
  ],
  "groups": [
    "groups6",
    "groups7"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

