
# Who Can Post

*This model accepts additional fields of type array.*

## Structure

`WhoCanPost`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `?(string[])` | Optional | - | getType(): ?array | setType(?array type): void |
| `user` | `?(string[])` | Optional | - | getUser(): ?array | setUser(?array user): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": [
    "type7",
    "type8"
  ],
  "user": [
    "user8",
    "user9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

