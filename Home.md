# Wiki
Welcome to the Grip Wiki!

# Table of Contents
1. [Controllers](#controllers)
2. [DSL](#dsl)
3. [Exceptions](#exceptions)
4. [Extensions](#extensions)
5. [Handlers](#handlers)
6. [Parsers](#parsers)
7. [Pipes](#pipes)
8. [Routers](#routers)
9. [Support](#support)

## Controllers

Contains all of the controller classes, which define the main handlers of HTTP context requests.

  - [Controllers::Base]()
  - [Controllers::Exception]()
  - [Controllers::Filter]()
  - [Controllers::Http]()
  - [Controllers::WebSocket]()
  
[Back to the top](#table-of-contents)

## DSL

Contains all of the DSL functions, which define the main routing syntax.

  - [DSL::Macros]()
  
[Back to the top](#table-of-contents)

## Exceptions

Contains all of the Grip exception classes, which are used by the framework or by the end-user.

  - [Exceptions::Base]()
  - [Exceptions::BadRequest]()
  - [Exceptions::Forbidden]()
  - [Exceptions::InternalServerError]()
  - [Exceptions::MethodNotAllowed]()
  - [Exceptions::NotFound]()
  - [Exceptions::Unauthorized]()

[Back to the top](#table-of-contents)

## Extensions

Contains all of the "monkey patches", which add several features to the Crystal API to make it easier to route, handle and modify data.

  - [Extensions::HTTPServerContext]()
  - [Extensions::Number]()
  - [Extensions::HTTPServerResponse]()
  - [Extensions::String]()

[Back to the top](#table-of-contents)

## Handlers

Contains all of the core classes, which define the main handling unit of exception handling, filtering and pipeline middleware.

  - [Handlers::Exception]()
  - [Handlers::Exception]()
  - [Handlers::Exception]()

[Back to the top](#table-of-contents)

## Parsers

Contains all of the parsing units, which analyze the requested context and extract possible parameters from it.

  - [Parsers::ParameterBox]()
  - [Parsers::FileUpload]()

[Back to the top](#table-of-contents)

## Pipes

Contains all of the pipes, which can be used in pipelines as middleware to filter, authorize, log and secure the context.

  - [Pipes::Base]()
  - [Pipes::ClientIp]()
  - [Pipes::Jwt]()
  - [Pipes::Log]()
  - [Pipes::PoweredByHeader]()
  - [Pipes::SecureHeaders]()

[Back to the top](#table-of-contents)

## Routers

Contains all of the router classes, which define the global routing functions for the framework.

  - [Routers::Http]()
  - [Routers::Route]()
  - [Routers::WebSocket]()

[Back to the top](#table-of-contents)

## Support

Contains all of the support classes, which define a set of helper functions.

  - [Support::LocaleFormat]()
  - [Support::MimeTypes]()

[Back to the top](#table-of-contents)