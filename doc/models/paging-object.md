
# Paging Object

*This model accepts additional fields of type array.*

## Structure

`PagingObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `count` | `?int` | Optional | - | getCount(): ?int | setCount(?int count): void |
| `page` | `int` | Required | - | getPage(): int | setPage(int page): void |
| `pages` | `?int` | Optional | - | getPages(): ?int | setPages(?int pages): void |
| `perPage` | `?int` | Optional | - | getPerPage(): ?int | setPerPage(?int perPage): void |
| `spill` | `?int` | Optional | - | getSpill(): ?int | setSpill(?int spill): void |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "count": 190,
  "page": 160,
  "pages": 28,
  "per_page": 72,
  "spill": 132,
  "total": 140,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

