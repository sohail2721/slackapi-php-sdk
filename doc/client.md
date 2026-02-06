
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| authorizationCodeAuth | [`AuthorizationCodeAuth`](auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |

The API client can be initialized as follows:

```php
use SlackWebApiLib\Logging\LoggingConfigurationBuilder;
use SlackWebApiLib\Logging\RequestLoggingConfigurationBuilder;
use SlackWebApiLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use SlackWebApiLib\Environment;
use SlackWebApiLib\Authentication\AuthorizationCodeAuthCredentialsBuilder;
use SlackWebApiLib\Models\OauthScope;
use SlackWebApiLib\SlackWebApiClientBuilder;

$client = SlackWebApiClientBuilder::init()
    ->authorizationCodeAuthCredentials(
        AuthorizationCodeAuthCredentialsBuilder::init(
            'OAuthClientId',
            'OAuthClientSecret',
            'OAuthRedirectUri'
        )
            ->oauthScopes(
                [
                    OauthScope::ADMIN,
                    OauthScope::ADMIN_APPSREAD
                ]
            )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Slack Web API Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| getAdminAppsController() | Gets AdminAppsController |
| getAdminAppsApprovedController() | Gets AdminAppsApprovedController |
| getAdminAppsRequestsController() | Gets AdminAppsRequestsController |
| getAdminAppsRestrictedController() | Gets AdminAppsRestrictedController |
| getAdminConversationsController() | Gets AdminConversationsController |
| getAdminConversationsEkmController() | Gets AdminConversationsEkmController |
| getAdminConversationsRestrictAccessController() | Gets AdminConversationsRestrictAccessController |
| getAdminEmojiController() | Gets AdminEmojiController |
| getAdminInviteRequestsController() | Gets AdminInviteRequestsController |
| getAdminInviteRequestsApprovedController() | Gets AdminInviteRequestsApprovedController |
| getAdminInviteRequestsDeniedController() | Gets AdminInviteRequestsDeniedController |
| getAdminTeamsAdminsController() | Gets AdminTeamsAdminsController |
| getAdminTeamsController() | Gets AdminTeamsController |
| getAdminTeamsOwnersController() | Gets AdminTeamsOwnersController |
| getAdminTeamsSettingsController() | Gets AdminTeamsSettingsController |
| getAdminUsergroupsController() | Gets AdminUsergroupsController |
| getAdminUsersController() | Gets AdminUsersController |
| getAdminUsersSessionController() | Gets AdminUsersSessionController |
| getApiController() | Gets ApiController |
| getAppsEventAuthorizationsController() | Gets AppsEventAuthorizationsController |
| getAppsPermissionsController() | Gets AppsPermissionsController |
| getAppsPermissionsResourcesController() | Gets AppsPermissionsResourcesController |
| getAppsPermissionsScopesController() | Gets AppsPermissionsScopesController |
| getAppsPermissionsUsersController() | Gets AppsPermissionsUsersController |
| getAppsController() | Gets AppsController |
| getAuthController() | Gets AuthController |
| getBotsController() | Gets BotsController |
| getCallsController() | Gets CallsController |
| getCallsParticipantsController() | Gets CallsParticipantsController |
| getChatController() | Gets ChatController |
| getChatScheduledMessagesController() | Gets ChatScheduledMessagesController |
| getConversationsController() | Gets ConversationsController |
| getDialogController() | Gets DialogController |
| getDndController() | Gets DndController |
| getEmojiController() | Gets EmojiController |
| getFilesCommentsController() | Gets FilesCommentsController |
| getFilesController() | Gets FilesController |
| getFilesRemoteController() | Gets FilesRemoteController |
| getMigrationController() | Gets MigrationController |
| getOauthController() | Gets OauthController |
| getOauthV2Controller() | Gets OauthV2Controller |
| getPinsController() | Gets PinsController |
| getReactionsController() | Gets ReactionsController |
| getRemindersController() | Gets RemindersController |
| getRtmController() | Gets RtmController |
| getSearchController() | Gets SearchController |
| getStarsController() | Gets StarsController |
| getTeamController() | Gets TeamController |
| getTeamProfileController() | Gets TeamProfileController |
| getUsergroupsController() | Gets UsergroupsController |
| getUsergroupsUsersController() | Gets UsergroupsUsersController |
| getUsersController() | Gets UsersController |
| getUsersProfileController() | Gets UsersProfileController |
| getViewsController() | Gets ViewsController |
| getWorkflowsController() | Gets WorkflowsController |
| getOauthAuthorizationController() | Gets OauthAuthorizationController |

