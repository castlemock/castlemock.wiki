Table Of Content
----

- [Introduction](#introduction)
- [Example](#example)
- [Expressions](#expressions)
   - [Random Boolean](#random-boolean)
   - [Random Date](#random-date)
   - [Random Date Time](#random-date-time)
   - [Random Decimal](#random-decimal)
   - [Random Double](#random-double)
   - [Random Email](#random-email)
   - [Random Enum](#random-enum)
   - [Random Float](#random-float)
   - [Random Integer](#random-integer)
   - [Random Long](#random-long)
   - [Random Password](#random-password)
   - [Random String](#random-string)
   - [Random UUID](#random-uuid)
   - [Path Parameter](#path-parameter)
   - [Query String](#query-string)
   - [Body JSON Path](#body-json-path)
   - [Body XPath](#body-xpath)
   - [URL Host](#url-host)
   - [Faker](#faker)

## Introduction

An expression is used to define how data could be randomly generated. Both mocked SOAP and REST web services supports expressions. An expression always contains five elements:
* Dollar sign ($)
* Start bracket
* Expression name
* Arguments
* End bracket

Each type of expression have predefined set of allowed arguments. An argument is always includes a name and a value. There are three types of arguments: Text, Number and Array:
* Text: The text argument is representing a String value and always starts and ends with a quotation mark.
* Number: The number argument is representing a Double value.
* Array: An array can contain multiple values with mixed types.

## Example
    <user>
       <id>${RANDOM_LONG()}</id>
       <name>${RANDOM_STRING()}</name>
       <email>${RANDOM_EMAIL(domain="castlemock",min=5,max=10,topDomain"com")}</email>
       <status>${RANDOM_ENUM(values=["active","inactive","locked"])}</status>>
    </user>

## Expressions

### Random Boolean
The Random Boolean expression will generate random boolean value.

    ${RANDOM_BOOLEAN()}

### Random Date
The Random Date expression will generate a random date.

    ${RANDOM_DATE()}

### Random Date time
The Random Date expression will generate a random date time with the following format: yyyy-MM-dd'T'HH:mm:ss.

    ${RANDOM_DATE()}

### Random Decimal
The Random Decimal will generate a random decimal value (Float).

    ${RANDOM_DECIMAL()}

### Random Double
The Random Double will generate a random double value.

Arguments:
* **min:** The min bound.
* **max:** The max bound.

<!-- Divider -->

    ${RANDOM_DOUBLE(min=0.0,max=10.0)}

### Random Email
The Random Email will generate a random email.

Arguments:
* **domain:** The domain.
* **min:** The min length of username.
* **max:** The max length of username.
* **topDomain:** The top domain.

<!-- Divider -->

    ${RANDOM_EMAIL(domain="castlemock",min=5,max=10,topDomain"com")}

### Random Enum
The Random Email will pick a random enum

Arguments:
* **values:** A text array with the available enum values.

<!-- Divider -->

    ${RANDOM_ENUM(values=["available","pending","sold"])}



### Random Float
The Random Float will generate a random float value.

<!-- Divider -->

    ${RANDOM_FLOAT()}

### Random Integer
The Random Integer will generate a random interger value.

Arguments:
* **min:** The min bound.
* **max:** The max bound.

<!-- Divider -->

    ${RANDOM_INTEGER(min=0,max=10)}

### Random Long
The Random Long will generate a random long value.

<!-- Divider -->

    ${RANDOM_LONG()}

### Random Password
The Random Password will generate a random password

Arguments:
* **min:** The min length of the password.
* **max:** The max length of the password.

<!-- Divider -->

    ${RANDOM_PASSWORD(min=0,max=10)}

### Random String
The Random String will generate a random string with a length between 5 and 15.

<!-- Divider -->

    ${RANDOM_STRING()}

### Random UUID
The Random UUID will generate a random UUID.

<!-- Divider -->

    ${RANDOM_UUID()}

<!-- Divider -->

### Path parameter
Extract a path parameter from the URL and include it in the mocked response.

Arguments:
* **parameter:** The name of the parameter that will be extracted and included as a part of the mocked response.

<!-- Divider -->

    ${PATH_PARAMETER(parameter="parameter")}

<!-- Divider -->

#### Example:
##### URL:
    /test/{param1}

##### Response:
    <user>
       <id>${PATH_PARAMETER(parameter="param1")}</id>
    </user>

<!-- Divider -->

### Query String
Extract a URL query from the URL and include it in the mocked response.

Arguments:
* **query:** The name of the query that will be extracted and included as a part of the mocked response.

<!-- Divider -->

    ${QUERY_STRING(query="query")}

<!-- Divider -->

#### Example:
##### URL:
    /test?query=Hello

##### Response:
    <user>
       <id>${QUERY_STRING(query="query")}</id>
    </user>

<!-- Divider -->

### Body JSON Path
Extract a value from the incoming JSON REST request based on the expression in the mocked response.

Arguments:
* **expression:** The JSON Path expression used to locate the value that will be extracted and used in the response instead of the actual expression.

<!-- Divider -->

    ${BODY_JSON_PATH(expression="$.store.book[?(@.price > 20)].author")}

<!-- Divider -->

#### Example:
##### Incoming JSON Request Body:
    {
        "store": {
            "book": [
            {
                "category": "fiction",
                "author": "Herman Melville",
                "title": "Moby Dick",
                "isbn": "0-553-21311-3",
                "price": 8.99
            },
            {
                "category": "fiction",
                "author": "J.R.R. Tolkien",
                "title": "The Lord of the Rings",
                "isbn": "0-395-19395-8",
                "price": 22.99
            }
            ]
        }
    }

##### Mocked response:
    {
        "result": "${BODY_JSON_PATH(expression="$.store.book[?(@.price > 20)].author")}"
    }

##### Response:
    {
        "result": "J.R.R. Tolkien"
    }

<!-- Divider -->

### Body XPath
Extract a value from the incoming XML request based on the XPath expression in the mocked response.

Arguments:
* **expression:** The XPath expression used to locate the value that will be extracted and used in the response instead of the actual expression.

<!-- Divider -->

    ${BODY_XPATH(expression="//input/value/text()")}

<!-- Divider -->

#### Example:
##### Incoming JSON Request Body:
    <input>
        <value>Test</value>
    </input>

##### Mocked response:
    <output>
        <result>${BODY_XPATH(expression="//input/value/text()")}</result>
    </output>

##### Response:
    <output>
        <result>Test</result>
    </output>

<!-- Divider -->

### URL Host
Extract the URL hostname from the incoming request and replace the expression with the hostname.

<!-- Divider -->

    ${URL_HOST()}

<!-- Divider -->

#### Example:

##### Mocked response:
    {
        "goto": "${URL_HOST()/use-castle-mock/}"
    }

##### Response:
    {
        "result": "https://castlemock.com/use-castle-mock/"
    }

<!-- Divider -->

### Faker
The Faker expression will generate fake data, such as first name, price and street address.


Arguments:
* **api:** The Faker API methods used to transform. This is a Spring Expression Language (SpEL) with a Faker instance as the root object used to evaluate an expression. For example, name().fullName() is equivalent to new Faker().name().fullName().
* **locale:** One of the Java Faker supported locales used to instanciate Faker class. This argument is optional, and if omited "en" is used by default.


<!-- Divider -->

    ${FAKER(api="api", locale="locale")}

<!-- Divider -->

#### Example:

    ${FAKER(api="name().firstName()")}
    ${FAKER(api="number().numberBetween(1, 2)")} - params int
    ${FAKER(api="number().numberBetween(2147483647000L, 2147483647001L)")} - params long with L suffix
    ${FAKER(api="commerce().price(10.5, 1000.29)")} - params double
    ${FAKER(api="address().streetAddress(true)")} - params boolean
    ${FAKER(api="address().zipCodeByState('FL')")} - param String
    ${FAKER(api="new java.text.SimpleDateFormat('YYYY-MM-dd').format(date().future(7, T(java.util.concurrent.TimeUnit).DAYS, new java.util.Date()))")}