# Table of contents
- [Introduction](#introduction)
- [Importance](#introduction_why)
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
    - [Error Status Codes](#error)
- [Appendix](#appendix)

# What is this <a name="introduction"></a>

This document provides guidelines and best practices for creating an API. In current state these are mere guide lines. Once it is approved and accepted, it will be turned into API design constructs for validation.

API Style guide doesn't depend on

1. Implementation stack and recommendation
2. API Management tool capabilities
3. Cloud/ On-premise hosting decision

This style guide has been sourced from various industry standards and published style guides. Details of source standards are available in [Appendix](https://github.com/balajisetty/api-platform/wiki/api-style-guide/#Appendix) section for reference.

# Why is it important <a name="introduction_why"></a>

TBD

# Elements of API Design <a name="design"></a>

Consistent casing (camel / pascal / delimiter) in API styles play important role from readability aspect. URI that's used for accessing API is case sensitive based on type of server hosting. Unix/Linux based servers makes it case sebnsitive. In such cases, using camel/pascal case is error prone for constructing URI. Exception to this will be domain name which is ideally case insensitive.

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

There are multiple API specification standards available. Following a standard will eliminates guesswork and can be processed programmatically.

- Swagger / OpenAPI (OAI)
- API Blueprint
- RAML
- OData

Of all these, Swagger is recommended API specification standard to be followed. It's supported by most API platforms and management tools. Swagger specification is now part of open source [OpenAPI(OAI)](https://www.openapis.org/) and is backed by industry leaders.

## Security <a name="security"></a>

TBD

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

**Custom Headers** : All SSGA custom headers should have following namespace. 

_COM.SSGA.BAPI._ It's strongly recommended to include following custom headers.

`COM.SSGA.BAPI.ENV: PROD // Response header to identify environment serving the request.`

`COM.SSGA.BAPI.MASKED: {“elements”:[“ssn”]} // Response header to identify PII elements that will be masked.`

## URI Composition <a name="composition"></a>

URI plays key role in REST based API Design. As per REST principles, URI should represent a resource or collection of resources in same category. Recommended URL template will be

`/v{version}/{namespace/domain}/{resource}/{resource-id}`

Let's drill down... 

### Version <a name="version"></a>

Change is imminent when designing API's. This can be due to change in business model, end user requirement or rarely due to technical limitation. Addressing changes in API at design level by adding version number consistently will speak of agility. Making API's backward compatible is highly recommended to ensure seamless working of application consuming API's.

Every API end point is recommended to start with version detail. Start with major version and add minor version if required.

**URI Template**

`/v{major_version}.{minor_version}/...`

**example**

`/v1.0/`

Version numbers also helps to segregate API's. In case of Google, [api explorer](https://developers.google.com/apis-explorer/#p/) is provided to filter all API's by major version number.

What qualifies to be a major version and minor version needs further debate.

### Name Space / Domain <a name="domain"></a>

Adding namespace helps to segregate API endpoints by business domains. This also represent first noun in URI. Namespace can take both singular or plural form.

**URI Template**

`/v{version}/{namespace/domain}/`

**example**

`/v1.0/products/`

`/v1.0/performance/`

### Resource <a name="resource"></a>

Resource should be in noun form and ideally should be second noun in URI template. It's best expressed in plural form and gives clean segway for resource collection. Secondary or sub-namespace should be avoided.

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

For updating a resource, PATCH HTTP method should be used. This is not an idempotent operation as resource is modified partially.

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
Resource collection should be used to serve the request without any specific identifier for resource. This paradigm will be applicable for most cases except incases of resources that are subjected to security constraints. For example, resource collection can't be used for clients API or trades.

When more than one resource is returned, it's recommended to wrap in collection response template. Resources will be wrapped in  label. For examples for funds, it will be wrapped in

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

**Pagination**

There are two options to sending pagination information (metadata). First option is to send through response headers and other option is add it to message body.

In case of first option, total items, items per page and hyper links to first, next, prev and final are sent in response headers. Though there is a [RFC-5988](https://tools.ietf.org/html/rfc5988)  pending, it is yet to be standardized.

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

SPDY/2 based HTTP/2 protocol has strong support for using links in header to help web clients pre-fetch content along with [server-push](https://blog.cloudflare.com/announcing-support-for-http-2-server-push-2/) model. In its current form, it has very poor adoption except from few like [Github](https://developer.github.com/guides/traversing-with-pagination/)

Second option is to send pagination data as part of collection resource by adding few standard elements

```
{
  "total_items": 0,
  "total_pages": 0,
   "funds": [
     {
        // Fund 1
     } 
     {
        // Fund 2
     }
    ]
    "links": [
      {
        "href":"https://api.ssga.com/v1.0/product/funds/?page=1"
         "rel":"first_page"
         "method": "GET"    
      }
      {
        "href":"https://api.ssga.com/v1.0/product/funds/?page=20"
         "rel":"last_page"
         "method": "GET"    
      }
     ]
}
```

Links should be provided with `rel` of `next`, `previous`, `first`, `last` by standard. These are standard but not limited other cases. `page_size` a query parameter should be used change the number of resources returned for each page. By default it's set to 20. 

There is no conclusive recommendation on pagination option to be adopted. 

**Sorting**

Sorting of resources can be done by sending query parameters. `sort_by` should be used to sort by specific element (not complex model) and `sort_order` should take `asc` or `dsc` values.

### Sub Resource <a name="subresource"></a>

In case resource is complex and carry huge payload, it's in best interest of consumer and provider to access partial resource. As a best practice partial resource should be limited to first level of breaking.

**URI Template**

`/v{version}/{namespace/domain}/{resource}/{resource_id}/{sub_resource}`

**example**

`/v1.0/client/investment_programs/ip02111/mandates`

In above example, mandate is sub resource for given investment program. In case relation between sub resource and resource is one to many, a sub resource should be specified for specific one.

**URI Template**

`/v{version}/{namespace/domain}/{resource}/{resource_id}/{sub_resource}/{sub_resource_id}`

**example**

`/v1.0/client/investment_programs/ip02111/mandates/m100sum`

Though it's possible to use {resource_id}/{sub_resource_id}, it creates conflict in interpretation of these implicit id's and should be avoided.

## Parameters <a name="parameters"></a>

Parameters can be sent as part of path, query, header or in payload itself. These are few guide lines based on best practices followed by successful leaders in API space.

Sending parameters in payload is only recommended for resource creation using method POST or replacing resource using method PUT. In rest of cases, it should be in query/path parameter.

Parameters can also be sent in header but is not considered as best practice. Very few cases fit the bill of sending parameters in header like sending token in Authorize header. _TBD: Need more justification_

### Path Parameters <a name="pathparams"></a>

These are typically used to identify the resource. They also carry advantage of ability to cache payload. Thumb rule is a resource should be identified completely by path without any query parameters. Resource identification approach needs to be revisited if a resource needs the help of query parameters to identify.

:) Exceptions are always there !!!

### Query Parameters <a name="queryparams"></a>

Query parameters represent modifiers for given resource along with partial answers / filters. In case the objective is to mask relation among resources and make room for future changes, query is more preferred.

## Operations (Non Resource Model) <a name="operations"></a>

Every opportunity should be used to promote an entity with an unique identifier to Resource. This is based on entity and domain based design model. At same time, not every business scenario falls into resource representation. Examples and best practices are described in below link.

[operation](https://github.com/paypal/api-standards/blob/master/api-style-guide.md#complex-operation)

## Error Status Codes <a name="error"></a>

HTTP provides rich set of error codes. Most of error scenarios can be covered using status codes. Creating custom error code creation should be avoided. Details of error description should also be sent in payload.

Few common error generating scenarios are

- Insufficient entitlements

| Status Code | Description              | Verbs     |
|-------------|--------------------------|-----------|
| 401         | Un authenticated because Authorize header is missing | GET, POST, PUT, PATCH |
| 403         | Not enough permission to perform the operation | GET, POST, PUT, PATCH |

- Bad Request 
  - Insufficient parameters for creation of resource
  - Error in validation of parameters
  - Invalid filter parameters

| Status Code | Description              | Verbs     |
|-------------|--------------------------|-----------|
| 400         | Should be returned for invalid parameters or bad requests | GET, POST, PUT, PATCH |



- Resource Not found
  - Partial response

Along with returning correct HTTP status code, it's also recommended to return error payload with further details.

```
{
  "status": 400,
  "code": 123455,
  "type": "Invalid Request",
  "description": "The request body is not valid.",
  "errors": [
    {
      "parameter": "page_size",
      "messages": [
	    "Value can not be more than 100",
	    "Names may not contain numbers"
      ]
    },
    {
      "parameter": "sort_order",
      "messages": [
        "Options should be either desc or asc"
      ]
    }
    {
      "request": "trade",
      "messages": [
        "Missing parameter ..."
      ]
    }
  ]
}
```


# Appendix <a name="appendix"></a>

Some of these publicly available style guides were studied in addition to experience for creating this style guide. 
- [Paypal](https://github.com/paypal/api-standards/blob/master/api-style-guide.md)
- [Cloud Foundary](https://github.com/cloudfoundry/cc-api-v3-style-guide)
- [Cisco](https://github.com/CiscoDevNet/api-design-guide)
- [Google](https://cloud.google.com/apis/design/)
- [Haufe-Lexware](https://github.com/Haufe-Lexware/api-style-guide)
- [Heroku](https://geemus.gitbooks.io/http-api-design/content/en/index.html)
- [WhiteHouse](https://github.com/WhiteHouse/api-standards)
- [Microsoft API Style guide](https://github.com/microsoft/api-guidelines)
- [API-Explorer](https://developers.google.com/apis-explorer/#p/)
