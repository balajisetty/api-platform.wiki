# Table of contents
- [Introduction](#introduction)
- [API Design](#design)
    - [API Specification](#specs)
    - [Security](#security)
    - [HTTP Headers](#headers)
    - [URI Composition](#composition)
       - [Version](#version)
       - [Name Space](#domain)
       - [Resource](#resource)
       - [Resource Collection](#collection)
       - [Sub Resource](#subresource)
    - [Parameters](#parameters)
       - [Path Parameters](#pathparams)
       - [Query Parameters](#queryparams)
    - [Operations](#operations)
- [Appendix](#appendix)

# What is this <a name="introduction"></a>

This document provides guidelines and best practices for creating an API. In current state these are mere guide lines. Once it is approved and accepted, it will be turned into API design constructs for validation.

API Style guide doesn't depend on

1. Implementation stack and recommendation
2. API Management tool capabilities
3. Cloud/ On-premise hosting decision

# Elements of API Design <a name="design"></a>

This style guide has been resourced from various industry standards and published style guides. Details are of the source that are available in [Appendix](https://github.com/balajisetty/api-platform/wiki/api-style-guide/#Appendix) section for reference. 

Consistent casing (camel / pascal / delimiter) in API styles play important role from readability aspect. URI is case sensitive if hosted in Unix/Linux based servers. In such cases, using camel/pascal case is error prone for constructing URI. Exception to this will be domain name which is ideally case insensitive. 

For example, 

- Example 1: www.ssga.com/financialAdvisor
- Example 2: www.ssga.com/FinancialAdvisor
- Example 3: www.ssga.com/financial%20advisor
- Example 4: www.ssga.com/financial-advisor
- Example 5: www.ssga.com/financial_advisor

In above examples,  

1. protocol http/https
2. domain www.ssga.com 

are case insensitive. However URI financialAdvisor is case sensitive based on hosted servers. Constructing anything in example 1, 2 and 3 is error prone. 

Example 4 uses hyphen for breaking up complex words. Hyphen are treated differently by search engines. In this case word financial-advisor is treated as two different words and indexed/ranked accordingly. Though there are advantages with hyphen, some of API spec descriptors don't support them. For example swagger/OpenAPI doesn't support usage of hyphen in payloads.

Example 5 uses underscore. Though not as pleasing for reading as camel case / hyphen, it server the purpose and widely accepted in industry.

|            | Google | Facebook | Twitter | Paypal | Amazon | Dropbox | Github |
|------------|--------|----------|---------|--------|--------|---------|--------|
| Underscore | X      | X        | X       |        |        | X       | X      |
| Hyphen     | X      |          |         | X      |        |         |        |
| camelCase  | X      |          |         |        |        |         |        |

Based on above observation, use of underscore across URI and payload is recommended. 

## API Specification Description <a name="specs"></a>

There are multiple API specification standards available. Following one of the standard eliminates guesswork.

- Swagger / OpenAPI (OAI)
- API Blueprint
- RAML
- OData

Of all these, Swagger is recommended API specification standard to be followed. It's supported by most API platforms and management tools. Swagger specification is now part of open source [OpenAPI(OAI)](https://www.openapis.org/) and is backed by industry leaders.

## Security <a name="security"></a>
## HTTP Headers <a name="headers"></a>

HTTP headers are typically used for sending metadata about payload. For performance and compatibility reasons, few standard HTTP headers are recommended.

**Compression** : All service responses should support standard compression as per HTTP spec. Service should intercept 'Accept-Encoding' in request and include 'Content-Encoding' in response. 

Request headers for compression
`Accept-Encoding: gzip, deflate`

Response headers for compression
`Content-Encoding: gzip,deflate`

**Caching** : Services should support _ETag_ as standard header in response as validation token (message digest of actual response) to denote last time when resource was modified. In addition to these response header, it should accept _if-Match_ and _If-None-Match_ header in request where cache is supported. HTTP status code 304 should be returned for unmodified resource. In case cache is not supported for specific resource, following headers to be included instead of _ETag_.

`Cache-Control: private; max-age=0; no-cache; no-store`

**CORS** : Services must support CORS header by returning `Access-Control-Allow-Origin:**`. 

**Custom Headers** : All SSGA custom headers will have under following namespace. 

_COM.SSGA.BAPI._ It's strongly recommended to include following custom headers.

`COM.SSGA.BAPI.ENV: PROD // Response heard to identify environment serving the request.`

`COM.SSGA.BAPI.MASKED: {“elements”:[“ssn”]} // Response hearder to identify environment serving the request.`

## URI Composition <a name="composition"></a>

URI plays key role in REST based API Design. As per REST principles, URI should represent a resource or collection of resources of same category. Recommended URL template will be 

/v{version}/{namespace/domain}/{resource}/{resource-id}

Let's drill down 

### Version <a name="version"></a>

Change in imminent when designing API's. This can be due to change in business model, end user requirement or rarely due to technical limitation. Addressing changes in API at design level by adding version number consistently will speak of agility. Making API's backward compatible is highly recommended to ensure seamless working of application consuming API's. 

Every API end point is recommended to start with version detail. To start with major version and minor version if required.

**URI Template**

`/v{major_version}.{minor_version}/...`

**example**

`/v1.0/`

Version numbers also help to segregate API's. In case of Google, [api explorer](https://developers.google.com/apis-explorer/#p/) is provided to filter all API's by major version number.

What qualifies to be a major version and minor version needs further debate.

### Name Space / Domain <a name="domain"></a>

Adding namespace helps to segregate API endpoints by business domains. This also represent first noun in URI. Namespace can take both singular or plural form. 

**URI Template**

`/v{version}/{namespace/domain}/`

**example**

`/v1.0/products/`

`/v1.0/performance/`

### Resource <a name="resource"></a>

Resource should be of noun form and ideally should be second noun in URI template. It's best expressed in plural form and gives clean Segway in case of collection resource. Secondary or sub-namespace should be avoided. 

**URI Template**

`/v{version}/{namespace/domain}/{resource}`

**example**

`/v1.0/performance/funds`

Above example should return performance return of all funds. In case of specific fund, include resource identifier after resource. 

**URI Template**

`/v{version}/{namespace/domain}/{resource}/{resource_id}`

**example**

`/v1.0/performance/funds/spy`

For creating a resource, POST HTTP method should be used. Resource attributes should be sent in a POST payload. For example, to create a trade

```
POST /v1.0/tsi/trade
{
}

```

For updating a resource, PATCH HTTP method can be used. This is not an idempotent operation as resource is modified partially.

```
PATCH /v1.0/tsi/trade/td-1234
{
}
```

In case entire resource is updated with all attributes of resource, PUT should be used. PUT method is idempotent operation. Payload of PUT request should be in parity with GET method response.

```
PUT /v1.0/tsi/trade/td-1234
{
}
```

### Resource Collection <a name="collection"></a>
Resource collection should be used to serve the request without any specific identifier for resource. This paradigm will be applicable for most cases except security constraints. For example, resource collection can't be used for clients API or trades. 

When more than one resource returned, it's recommended to wrap in collection response template. Resources will be wrapped in <resource> label. For examples for funds, it will be wrapped in 

```
funds: [ 
 {
  // Fund 1 information
 }
 {
  // Fund 2 information
 }
]
``` 
There are two options to sending pagination information (metadata). First option is to send through response headers and other option is add it to message body.

In case of first option, total items, items per page and hyper links to first, next, prev and final are sent in response headers. Though there is a [RFC-5988](https://tools.ietf.org/html/rfc5988) pending, it is yet to be standardized.

```
COM.SSGA.BAPI.Pagination-Per-Page: 20
COM.SSGA.BAPI.Pagination-Current-Page: 14
COM.SSGA.BAPI.Pagination-Total-Pages: 20
COM.SSGA.BAPI.Pagination-Total-Entries: 400

Link: <https://api.ssga.com/v1.0/product/funds/?page=15>; rel="next",
      <https://api.ssga.com/v1.0/product/funds/?page=20>; rel="last",
      <https://api.ssga.com/v1.0/product/funds/?page=1>; rel="first",
      <https://api.ssga.com/v1.0/product/funds/?page=13>; rel="prev"
```

SPDY/2 based HTTP/2 protocol has strong support for using links in header to help web clients pre-fetch content along with [server-push](https://blog.cloudflare.com/announcing-support-for-http-2-server-push-2/) model. In its current form, it has very poor adoption except for few like [Github](https://developer.github.com/guides/traversing-with-pagination/)


### Sub Resource <a name="subresource"></a>
## Parameters <a name="parameters"></a>
### Path Parameters <a name="pathparams"></a>
### Query Parameters <a name="queryparams"></a>
## Operations (Non Resource Model) <a name="operations"></a>
# Appendix <a name="appendix"></a>
