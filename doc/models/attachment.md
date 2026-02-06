
# Attachment

*This model accepts additional fields of type array.*

## Structure

`Attachment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fallback` | `?string` | Optional | - | getFallback(): ?string | setFallback(?string fallback): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `imageBytes` | `?int` | Optional | - | getImageBytes(): ?int | setImageBytes(?int imageBytes): void |
| `imageHeight` | `?int` | Optional | - | getImageHeight(): ?int | setImageHeight(?int imageHeight): void |
| `imageUrl` | `?string` | Optional | - | getImageUrl(): ?string | setImageUrl(?string imageUrl): void |
| `imageWidth` | `?int` | Optional | - | getImageWidth(): ?int | setImageWidth(?int imageWidth): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "fallback": "fallback4",
  "id": 158,
  "image_bytes": 168,
  "image_height": 20,
  "image_url": "image_url6",
  "image_width": 146,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

