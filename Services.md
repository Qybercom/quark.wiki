## Detailed description of services:
* [FPM (HTTP) environment](https://github.com/Qybercom/quark/wiki/Services.FPM)
* [CLI environment](https://github.com/Qybercom/quark/wiki/Services.CLI)
* [Stream environment](https://github.com/Qybercom/quark/wiki/Services.Streams)

> All HTTP-methods hooks and some stream hooks accept `QuarkDTO $request` as first argument and `QuarkSession $session` as second

## Introduction
In this article are described principles of Services in Quark.
* Name convention
* Available service interfaces
* Routing
* Authorization
* Anti-CSRF protection
* Service configuration
* Best practicies

## Name convention
Name convention requires that all services need to match the rule:

    [any valid string with first letter in uppercase]Service

Example: `IndexService`, `CreateService`, `MySuperService` etc.

Filenames of services must be formed as service' class name + `.php`. E.g.: `IndexService.php`, `CreateService.php`, `MySuperService.php` etc.

## Available service interfaces
In core are defined next service interfaces:

* `IQuarkService` - generic service interface used for type checking
* `IQuarkAuthorizableService` - service with supporting of authorization
* `IQuarkAuthorizableServiceWithAuthentication` - service with authorization control
* `IQuarkAnyService` - service with hook on any request method
* `IQuarkGetService` - service with hook on GET request method
* `IQuarkPostService` - service with hook on POST request method
* `IQuarkServiceWithCustomProcessor` - service, with definition of both request and response data processors
* `IQuarkServiceWithCustomRequestProcessor` - service with definition of request processor
* `IQuarkServiceWithCustomResponseProcessor` - service with definition of response processor
* `IQuarkServiceWithFilter` - service, with definition of both request and response data filters
* `IQuarkServiceWithRequestFilter` - service with definition of request filter
* `IQuarkServiceWithResponseFilter` - service with definition of response filter
* `IQuarkServiceWithAccessControl` - service, which allow manipulation of `CORS`
* `IQuarkSignedAnyService` - `IQuarkAnyService` with check of CSRF token
* `IQuarkSignedGetService` - `IQuarkGetService` with check of CSRF token
* `IQuarkSignedPostService` - `IQuarkPostService` with check of CSRF token
* `IQuarkTask` - special kind of service, which represent CLI command
* `IQuarkScheduledTask` - same as `IQuarkTask`, but with ability of controlling running criteria, when entire app is started in CLI in event loop
* `IQuarkAsyncTask` - same as `IQuarkTask`, but with additional ability of calling it from async-API
* `IQuarkApplicationStartTask` - a special kind of service, which called when entire app is started in CLI event loop
* `IQuarkStream` - service with hook on a stream-based calling from a client (e.g. over TCP, WebSocket or any other non-fpm connection)
* `IQuarkStreamNetwork` - service with hook on a stream-based calling from internal app network (more about clustering see in `Streams` section)
* `IQuarkStreamConnect` - service with hook on client connection event
* `IQuarkStreamClose` - service with hook on client disconnection event
* `IQuarkStreamUnknown` - service, wich will be invoked when stream environment doesn't recognized called service over the stream

## Routing
In contrast of many other frameworks, routing in Quark is based on native service location in filesystem.
For example, we have next file structure of `Services` directory:

    + Services
    +----+ User
    |    +----+ Message
    |    |    +---- CreateService.php
    |    |    +---- ViewService.php
    |    +---- CreateService.php
    |    +---- LoginService.php
    |    +---- IndexService.php
    +---- IndexService.php

In this case, by accessing:
* `/` will be invoked `Services\IndexService`
* `/user/login` will be invoked `Services\User\LoginService`
* `/user` will be invoked `Services\User\IndexService`

Service caller try to call maximal available service by this path. If there is conflict between services (e.g. `Services\User\IndexService` and `Services\UserService`), first will be invoked `Service\UserService`, else `Services\User\IndexService`

All "virtual" path components in request (for example /user/`MyName`), are present in `$request` object and accessible by ->Route() method

## Authorization
Basic set of authorization need implementing of `IQuarkAuthorizableServiceWithAuthentication` methods:
* `AuthorizationProvider` - return `string` key of registered auth provider
* `AuthorizationCriteria` - return `bool` or `mixed` value, computed of result of business logic. In case when returned value `!==true`, it will be passed as `$criteria` parameter in `AuthorizationFailed` method
* `AuthorizationFailed` - return `mixed` value, which will be passed to data processor in case of authorization failure

There is also support of "lite" authorization, in case when You only need access to current session, without permission checks: `IQuarkAuthorizableService` with only one method `AuthorizationProvider` (same meaning as in full case)

## Anti-CSRF protection
Quark have in-the-box support of anti-CSRF protection. All what You need to do for protecting service - implementation of `IQuarkSigned<HTTP_METHOD>Service`, where `<HTTP_METHOD>` is one of implemented HTTP methods or `Any`. You are able to implement your own HTTP method interfaces, except correlated with `CLI` and `Streams` methods, by creating interface extended from `IQuarkHTTPService`

`IQuarkSigned<HTTP_METHOD>Service` have one method to implement: `SignatureCheckFailedOn<HTTP_METHOD>`, which behave like `AuthorizationFailed`, but in context of CSRF

> Note: The implementation of this interface only enables support of anti-CSRF. You need to pass `_s` request parameter, which contains valid CSRF session token. `QuarkView` component has built-in support of easy transmission of that parameter (in most cases in forms) by calling `echo $this->Signature();` in view

## Service configuration
By default, all Quark apps have `QuarkFormIOProcessor` on request and `QuarkHTMLIOProcessor` on response, but there is config method in `QuarkFPMEnvironment` to change default request and response processors `QuarkFPMEnvironment->Processor(string $direction, IQuarkIOProcessor $processor)`. `$direction` support values:
* `QuarkFPMEnvironment::REQUEST` = 'Request'
* `QuarkFPMEnvironment::RESPONSE` = 'Response'
* `QuarkFPMEnvironment::BOTH` = 'Both'

Also, You can set default request and response filters by calling `QuarkFPMEnvironment->Filter(string $direction, IQuarkIOFilter $filter)`. `$direction` support same values as `Processor` property

## Best practicies
* For projects, in which number of services with custom processors is big, it's recommended to set up global default processors
* Most likely to determine key of `AuthorizationProvider` as const in the app entry point file
* For services, which manipulate critical data, it's recommended to implement `IQuarkServiceWithFilter` or its inheritors for defining data filter