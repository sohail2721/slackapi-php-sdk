
# Getting Started with Slack Web API

## Introduction

One way to interact with the Slack platform is its HTTP RPC-based Web API, a collection of methods requiring OAuth 2.0-based user, bot, or workspace tokens blessed with related OAuth scopes.

Learn more about the Slack Web API: [https://api.slack.com/web](https://api.slack.com/web)

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "slack-api-apimatic/slackapi-sdk:1.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "slack-api-apimatic/slackapi-sdk": "1.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/slack-api-apimatic/slackapi-sdk#1.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| authorizationCodeAuth | [`AuthorizationCodeAuth`](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |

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

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`slackAuth (OAuth 2 Authorization Code Grant)`](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/auth/oauth-2-authorization-code-grant.md)

## List of APIs

* [Admin Apps](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-apps.md)
* [Admin Apps Approved](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-apps-approved.md)
* [Admin Apps Requests](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-apps-requests.md)
* [Admin Apps Restricted](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-apps-restricted.md)
* [Admin Conversations](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-conversations.md)
* [Admin Conversations Ekm](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-conversations-ekm.md)
* [Admin Conversations Restrict Access](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-conversations-restrict-access.md)
* [Admin Emoji](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-emoji.md)
* [Admin Invite Requests](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-invite-requests.md)
* [Admin Invite Requests Approved](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-invite-requests-approved.md)
* [Admin Invite Requests Denied](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-invite-requests-denied.md)
* [Admin Teams Admins](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-teams-admins.md)
* [Admin Teams](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-teams.md)
* [Admin Teams Owners](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-teams-owners.md)
* [Admin Teams Settings](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-teams-settings.md)
* [Admin Usergroups](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-usergroups.md)
* [Admin Users](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-users.md)
* [Admin Users Session](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/admin-users-session.md)
* [Api](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/api.md)
* [Apps Event Authorizations](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps-event-authorizations.md)
* [Apps Permissions](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps-permissions.md)
* [Apps Permissions Resources](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps-permissions-resources.md)
* [Apps Permissions Scopes](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps-permissions-scopes.md)
* [Apps Permissions Users](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps-permissions-users.md)
* [Apps](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/apps.md)
* [Auth](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/auth.md)
* [Bots](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/bots.md)
* [Calls](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/calls.md)
* [Calls Participants](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/calls-participants.md)
* [Chat](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/chat.md)
* [Chat Scheduled Messages](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/chat-scheduled-messages.md)
* [Conversations](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/conversations.md)
* [Dialog](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/dialog.md)
* [Dnd](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/dnd.md)
* [Emoji](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/emoji.md)
* [Files Comments](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/files-comments.md)
* [Files](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/files.md)
* [Files Remote](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/files-remote.md)
* [Migration](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/migration.md)
* [Oauth](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/oauth.md)
* [Oauth V 2](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/oauth-v-2.md)
* [Pins](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/pins.md)
* [Reactions](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/reactions.md)
* [Reminders](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/reminders.md)
* [Rtm](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/rtm.md)
* [Search](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/search.md)
* [Stars](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/stars.md)
* [Team](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/team.md)
* [Team Profile](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/team-profile.md)
* [Usergroups](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/usergroups.md)
* [Usergroups Users](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/usergroups-users.md)
* [Users](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/users.md)
* [Users Profile](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/users-profile.md)
* [Views](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/views.md)
* [Workflows](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/controllers/workflows.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sohail2721/slackapi-php-sdk/tree/1.0.1/doc/api-response.md)

