
# Scopes

*This model accepts additional fields of type array.*

## Structure

`Scopes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `appHome` | `?(string[])` | Optional | - | getAppHome(): ?array | setAppHome(?array appHome): void |
| `channel` | `?(string[])` | Optional | - | getChannel(): ?array | setChannel(?array channel): void |
| `group` | `?(string[])` | Optional | - | getGroup(): ?array | setGroup(?array group): void |
| `im` | `?(string[])` | Optional | - | getIm(): ?array | setIm(?array im): void |
| `mpim` | `?(string[])` | Optional | - | getMpim(): ?array | setMpim(?array mpim): void |
| `team` | `?(string[])` | Optional | - | getTeam(): ?array | setTeam(?array team): void |
| `user` | `?(string[])` | Optional | - | getUser(): ?array | setUser(?array user): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "app_home": [
    "app_home2",
    "app_home1",
    "app_home0"
  ],
  "channel": [
    "channel0",
    "channel9"
  ],
  "group": [
    "group9"
  ],
  "im": [
    "im1",
    "im0",
    "im9"
  ],
  "mpim": [
    "mpim0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

