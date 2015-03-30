## Introduction
In this article are described principles of Services in Quark.
* Name convention
* Available service interfaces
* Routing
* Authorization
* Anti-CSRF protection
* Service configuration
* Best practicies

> All HTTP-methods hooks accept `QuarkDTO $request` as first argument and `QuarkSession $session` as second

## Name convention
Name convention requires that all services need to match the rule:

    [any valid string with first letter in uppercase]Service

Example: `IndexService`, `CreateService`, `MySuperService` etc.

Filenames of services must be formed as service' class name + `.php`. E.g.: `IndexService.php`, `CreateService.php`, `MySuperService.php` etc.

## Available service interfaces
In core are defined next service interfaces:

* `IQuarkService` - generic service interface used for type checking
* `IQuarkAuthorizableService` - service with authorization control
* `IQuarkAuthorizableLiteService` - service with supporting of authorization
* `IQuarkAnyService` - service with hook on any request method
* `IQuarkGetService` - service with hook on GET request method
* `IQuarkPostService` - service with hook on POST request method
* `IQuarkServiceWithCustomProcessor` - service, with definition of both request and response data processors
* `IQuarkServiceWithCustomRequestProcessor` - service with definition of request processor
* `IQuarkServiceWithCustomResponseProcessors` - service with definition of response processor
* `IQuarkStrongService` - service with strong control of input data. Only allowed fields will be presented in `$request`
* `IQuarkServiceWithAccessControl` - service, which allow manipulation of `CORS`
* `IQuarkSignedAnyService` - `IQuarkAnyService` with check of CSRF token
* `IQuarkSignedGetService` - `IQuarkGetService` with check of CSRF token
* `IQuarkSignedPostService` - `IQuarkPostService` with check of CSRF token
* `IQuarkTask` - special kind of service, which represent CLI command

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
Basic set of authorization need implementing of `IQuarkAuthorizableService` methods:
* `AuthorizationProvider` - return `string` key of registered in `index.php` auth provider
* `AuthorizationCriteria` - return `bool` value, computed of result of business logic
* `AuthorizationFailed` - return `mixed` value, which be continued to data processor in case of authorization failure

There is also support of "lite" authorization, in case when You only need access to current session, without permission checks: `IQuarkAuthorizableLiteService` with only one method `AuthorizationProvider` (same value as in full case)

## Anti-CSRF protection
Quark have in-the-box support of anti-CSRF protection. All what You need to do for protecting service - implementation of `IQuarkSigned<HTTP_METHOD>Service`, where `<HTTP_METHOD>` is one of allowed `core` methods

> Note: For now, there are no anti-CSRF protection for WebDAV, because of `developing` status of that mechanism in Quark

`IQuarkSigned<HTTP_METHOD>Service` have one method to implement: `SignatureCheckFailedOn<HTTP_METHOD>`, which behave like `AuthorizationFailed`, but in context of CSRF

> Note: The implementation of this interface only enables support of anti-CSRF. You need to pass `_signature` request parameter, which contains valid CSRF session token. `QuarkView` component has built-in support of easy transmission of that parameter (in most cases in forms) by calling `echo $this->Signature();` in view

## Service configuration
By default, all Quark apps have `QuarkFormIOProcessor` on request and `QuarkHTMLIOProcessor` on response, but there is config method to change global default request and response processors `QuarkConfig->Processor(string $direction, IQuarkIOProcessor $processor)`. `$direction` support values:
* `QuarkConfig::REQUEST` = '_processorRequest'
* `QuarkConfig::RESPONSE` = '_processorResponse'
* `QuarkConfig::BOTH` = '_processorBoth'

## Best practicies
* For projects, in which number of services with custom processors is big, it's recommended to set up global default processors
* Most likely to determine key of `AuthorizationProvider` as const in the `index.php`
* For services, which manipulate critical data, it's recommended to implement `IQuarkStrongService` for defining data filter