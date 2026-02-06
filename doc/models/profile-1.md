
# Profile 1

*This model accepts additional fields of type array.*

## Structure

`Profile1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `avatarHash` | `string` | Required | **Constraints**: *Pattern*: `^[0-9a-f]{12}$` | getAvatarHash(): string | setAvatarHash(string avatarHash): void |
| `image1024` | `string` | Required | - | getImage1024(): string | setImage1024(string image1024): void |
| `image192` | `string` | Required | - | getImage192(): string | setImage192(string image192): void |
| `image24` | `string` | Required | - | getImage24(): string | setImage24(string image24): void |
| `image32` | `string` | Required | - | getImage32(): string | setImage32(string image32): void |
| `image48` | `string` | Required | - | getImage48(): string | setImage48(string image48): void |
| `image512` | `string` | Required | - | getImage512(): string | setImage512(string image512): void |
| `image72` | `string` | Required | - | getImage72(): string | setImage72(string image72): void |
| `imageOriginal` | `string` | Required | - | getImageOriginal(): string | setImageOriginal(string imageOriginal): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "avatar_hash": "avatar_hash6",
  "image_1024": "image_10242",
  "image_192": "image_1922",
  "image_24": "image_242",
  "image_32": "image_322",
  "image_48": "image_484",
  "image_512": "image_5128",
  "image_72": "image_720",
  "image_original": "image_original2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

