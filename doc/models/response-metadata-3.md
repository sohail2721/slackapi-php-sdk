
# Response Metadata 3

*This model accepts additional fields of type array.*

## Structure

`ResponseMetadata3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `warnings` | `?(string[])` | Optional | **Constraints**: *Minimum Items*: `1`, *Unique Items Required* | getWarnings(): ?array | setWarnings(?array warnings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "warnings": [
    "warnings4",
    "warnings5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

