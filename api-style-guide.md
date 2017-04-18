# Table of contents
1. [Introduction](#introduction)
2. [API Design](#design)
    1. [API Specification](#specs)
    2. [URI Composition](#composition)
       1. [Version](#version)
       2. [Name Space](#domain)
    3. [HTTP Headers](#headers)
    4. [Resource](#resource)
    5. [Resource Collection](#collection)
    6. [Sub Resource](#subresource)
    7. [Parameters](#parameters)
       1. [Path Parameters](#pathparams)
       2. [Query Parameters](#queryparams)
    8. [Operations](#operations)
3. [Appendix](#appendix)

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

## HTTP Headers <a name="headers"></a>


## Resource <a name="resource"></a>
## Resource Collection <a name="collection"></a>
## Sub Resource <a name="subresource"></a>
## Parameters <a name="parameters"></a>
### Path Parameters <a name="pathparams"></a>
### Query Parameters <a name="queryparams"></a>
## Operations (Non Resource Model) <a name="operations"></a>
# Appendix <a name="appendix"></a>
