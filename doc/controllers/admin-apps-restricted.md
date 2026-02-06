# Admin Apps Restricted

```php
$adminAppsRestrictedController = $client->getAdminAppsRestrictedController();
```

## Class Name

`AdminAppsRestrictedController`


# Admin Apps Restricted List

List restricted apps for an org or workspace.

API method documentation: [https://api.slack.com/methods/admin.apps.restricted.list](https://api.slack.com/methods/admin.apps.restricted.list)

```php
function adminAppsRestrictedList(
    string $token,
    ?int $limit = null,
    ?string $cursor = null,
    ?string $teamId = null,
    ?string $enterpriseId = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `string` | Query, Required | Authentication token. Requires scope: `admin.apps:read` |
| `limit` | `?int` | Query, Optional | The maximum number of items to return. Must be between 1 - 1000 both inclusive. |
| `cursor` | `?string` | Query, Optional | Set `cursor` to `next_cursor` returned by the previous call to list items in the next page |
| `teamId` | `?string` | Query, Optional | - |
| `enterpriseId` | `?string` | Query, Optional | - |

## Requires scope

### slackAuth

`admin.apps:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DefaultSuccessTemplate`](../../doc/models/default-success-template.md).

## Example Usage

```php
$token = 'token6';

$adminAppsRestrictedController = $client->getAdminAppsRestrictedController();
$apiResponse = $adminAppsRestrictedController->adminAppsRestrictedList($token);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DefaultSuccessTemplate:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Typical error response | [`DefaultErrorTemplateException`](../../doc/models/default-error-template-exception.md) |

