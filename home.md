Welcome to the Grip Wiki!

# Table of Contents
1. [Controllers](#controllers-)
2. [DSL](#dsl-)
3. [Exceptions](#exceptions-)
4. [Extensions](#extensions-)
5. [Handlers](#handlers-)
6. [Parsers](#parsers-)
7. [Pipes](#pipes-)
8. [Routers](#routers-)
9. [Support](#support-)

## Controllers [▲](#table-of-contents)

Contains all of the controller classes, which define the main handlers of HTTP context requests.

  - [Base]()
  - [Exception]()
  - [Filter]()
  - [Http]()
  - [WebSocket]()

## DSL [▲](#table-of-contents)

Contains all of the DSL functions, which define the main routing syntax.

  - [Macros]()

## Exceptions [▲](#table-of-contents)

Contains all of the Grip exception classes, which are used by the framework or by the end-user.

  - [Base]()
  - [BadRequest]()
  - [Forbidden]()
  - [InternalServerError]()
  - [MethodNotAllowed]()
  - [NotFound]()
  - [Unauthorized]()

## Extensions [▲](#table-of-contents)

Contains all of the "monkey patches", which add several features to the Crystal API to make it easier to route, handle and modify data.

  - [HTTPServerContext]()
  - [Number]()
  - [HTTPServerResponse]()
  - [String]()

## Handlers [▲](#table-of-contents)

Contains all of the core classes, which define the main handling unit of exception handling, filtering and pipeline middleware.

  - [Exception]()
  - [Filter]()
  - [Pipeline]()

## Parsers [▲](#table-of-contents)

Contains all of the parsing units, which analyze the requested context and extract possible parameters from it.

  - [ParameterBox]()
  - [FileUpload]()

## Pipes [▲](#table-of-contents)

Contains all of the pipes, which can be used in pipelines as middleware to filter, authorize, log and secure the context.

  - [Base]()
  - [ClientIp]()
  - [Jwt]()
  - [Log]()
  - [PoweredByHeader]()
  - [SecureHeaders]()

## Routers [▲](#table-of-contents)

Contains all of the router classes, which define the global routing functions for the framework.

  - [Http]()
  - [Route]()
  - [WebSocket]()

## Support [▲](#table-of-contents)

Contains all of the support classes, which define a set of helper functions.

  - [LocaleFormat]()
  - [MimeTypes]()