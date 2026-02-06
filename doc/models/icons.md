
# Icons

*This model accepts additional fields of type array.*

## Structure

`Icons`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `image36` | `string` | Required | - | getImage36(): string | setImage36(string image36): void |
| `image48` | `string` | Required | - | getImage48(): string | setImage48(string image48): void |
| `image72` | `string` | Required | - | getImage72(): string | setImage72(string image72): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "image_36": "image_360",
  "image_48": "image_480",
  "image_72": "image_726",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

