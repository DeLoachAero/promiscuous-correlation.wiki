# Welcome to the promiscuous-correlation wiki!

## What it is
A message handler for ASP.NET Web API 2.0 that accepts correlation IDs using an extensible list of HTTP headers to look for. This is most notably needed when your Web API service is a microservice that is called by various cross-platform, heterogeneous clients, each of which had their own theory as to how correlation IDs should be passed around.

Extensions on the HttpRequestMessage let you grab either the "best" correlation ID found (based on priority order of the headers you are willing to accept), or a set of correlation ID headers that are deemed "required" to be returned in HTTP responses, or as request headers when calling another microservice from your own service.

## Who is it for
Microservice authors who need to support various clients or calls to external services that have not standardized on a single correlation ID header name.

## License
MIT - Use it freely as you see fit, personal or commercial use.  It would be friendly to add a comment with a link back to this project in your code (if for no other reason than to know where to go for updates), but not required.
