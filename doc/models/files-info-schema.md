
# Files Info Schema

Schema for successful response from files.info method

*This model accepts additional fields of type array.*

## Structure

`FilesInfoSchema`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `comments` | `array[]` | Required | - | getComments(): array | setComments(array comments): void |
| `contentHtml` | `?string` | Optional | - | getContentHtml(): ?string | setContentHtml(?string contentHtml): void |
| `editor` | `?string` | Optional | **Constraints**: *Pattern*: `^[UW][A-Z0-9]{2,}$` | getEditor(): ?string | setEditor(?string editor): void |
| `file` | [`FileObject`](../../doc/models/file-object.md) | Required | - | getFile(): FileObject | setFile(FileObject file): void |
| `ok` | `string` | Required, Constant | **Value**: `'True'` | getOk(): string | setOk(string ok): void |
| `paging` | [`?PagingObject`](../../doc/models/paging-object.md) | Optional | - | getPaging(): ?PagingObject | setPaging(?PagingObject paging): void |
| `responseMetadata` | `?array` | Optional | - | getResponseMetadata(): ?array | setResponseMetadata(?array responseMetadata): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "comments": [
    {
      "key1": "val1",
      "key2": "val2"
    }
  ],
  "file": {
    "channels": [
      "channels5",
      "channels4"
    ],
    "comments_count": 56,
    "created": 220,
    "date_delete": 118,
    "display_as_bot": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ok": "True",
  "content_html": "content_html0",
  "editor": "editor6",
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
  "response_metadata": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

