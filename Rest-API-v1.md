Represent state transfer [version 1.0]
======================================

- [REST](#rest)
    - [Restful usage](#restful-usage)
    - [Filters](#filters)
        - [Filter](#filter-filter)
        - [Paginate](#paginate-filter)
        - [Partial](#partial-filter)
        - [Sort](#sort-filter)
    - [Restful response headers](#restful-headers)
    - [Restful life cycle](#restful-life-cycle)

- [Authentication](#authentication)

- [Encoding](#encoding)
    - [JSON](#json-encoder)
    - [RDF](#rdf-encoder)
    - [XML](#xml-encoder)

- [Router adapter](#router-adapter)
    - [Slim framework](#slim)
    - [Clearfw](#clearfw)

- [Storage adapter](#storage-adapter)
    - [Array storage](#array-storage)
    - [RDF storage](#rdf-storage)
    - [QTI storage](#qti-storage)

## REST

### Filters

Any data which can be selected under the Restful protocol should have opportunity to be filtered by some criteria and returned to the receiver in the ordered slices.

***

#### Filter

Filtering data by the specified values.

##### For example

###### Data

id | title | type | form | color
---|-------|------|------|------
 1 | Potato | vegetable | circle | brown
 2 | Lemon | citrus | ellipse | yellow
 3 | Lime | citrus | ellipse | green
 4 | Carrot | vegetable | conical | orange
 5 | Orange | citrus | circle | orange

###### Request

`?type=citrus,vegetable&form=circle`

###### Result

id | title | type | form | color
---|-------|------|------|------
 5 | Orange | citrus | circle | orange

###### Response

`200` `"OK"`
 
###### Headers

`"Content-Range"` `0-1/2`

`"Accept-Range"` - `resource 50`


***

#### Paginate

Provides pagination in the REST protocol.

###### Expected responses

`200` `'Ok'` - All resources data fit in a response

`206` `'Partial Content'` - Response only part of the resources data

`400` `'Bad Request'` - Invalid requested range

###### Expected headers

- [offset - limit / count]

    `"Content-Range"` - `0-24/48`

- [resource] - type of the resources,

    `"Accept-Range"` - `resource 50`
    
    - [50] - maximum number of resources that allowed to get for the single request

- navigation links such as next page, previous page and last page

    `"Link"` - 
    
         &lt;https://api.example.com/v1/items?range=0-7&gt;; rel="first",
         &lt;https://api.example.com/v1/items?range=40-47&gt;; rel="prev",
         &lt;https://api.example.com/v1/itemss?range=56-64&gt;; rel="next",
         &lt;https://api.example.com/v1/items?range=56-64&gt;; rel="last"


##### For example

###### Data

id | title | type | form | color
---|-------|------|------|------
 1 | Potato | vegetable | circle | brown
 2 | Lemon | citrus | ellipse | yellow
 3 | Lime | citrus | ellipse | green
 4 | Carrot | vegetable | conical | orange
 5 | Orange | citrus | circle | orange

###### Request

`?range=3-4`

###### Result

id | title | type | form | color
---|-------|------|------|------
 4 | Carrot | vegetable | conical | orange
 5 | Orange | citrus | circle | orange

###### Response

`206` `"Partial Content"`
 
###### Headers

`"Content-Range"` `3-4/5`

`"Accept-Range"` - `resource 50`

`"Link"` - 

    &lt;http://localhost/resources?range=0-1&gt;; rel="first"
    &lt;http://localhost/resources?range=3-4&gt;; rel="last"
    &lt;http://localhost/resources?range=1-2&gt;; rel="prev"
    &lt;http://localhost/resources?range=0-1&gt;; rel="next"

***

#### Partial

Partial answers allow clients to retrieve only the information they need.

##### For example

###### Data

id | title | type | form | color
---|-------|------|------|------
 1 | Potato | vegetable | circle | brown
 2 | Lemon | citrus | ellipse | yellow
 3 | Lime | citrus | ellipse | green
 4 | Carrot | vegetable | conical | orange
 5 | Orange | citrus | circle | orange

###### Request

`?fields=title,type`

###### Result

id | title | type 
---|-------|------
 1 | Potato | vegetable
 2 | Lemon | citrus
 3 | Lime | citrus
 4 | Carrot | vegetable
 5 | Orange | citrus
 
###### Response

`200` `"OK"`
 
###### Headers

`"Content-Range"` `0-4/5`

`"Accept-Range"` - `resource 50`

***


#### Sort

Sorting the result of a query on a collection of resources requires two main parameters:
- **sort**: Contains the names of the attributes on which the sorting is performed.
- **desc**: By default, the sorting is done in ascending order. 
If one wishes to sort in descending order, they need to add this parameter (without any value).
In some specific cases, one may want to specify which attributes should be used as ascending
sort keys and which as descending sort keys. Then, the desc parameter should contain the
attributes that will be descending sort keys, the others will be ascending sort keys.

##### For example

###### Data

id | title | type | form | color
---|-------|------|------|------
 1 | Potato | vegetable | circle | brown
 2 | Lemon | citrus | ellipse | yellow
 3 | Lime | citrus | ellipse | green
 4 | Carrot | vegetable | conical | orange
 5 | Orange | citrus | circle | orange

###### Request

`?sort=title&desc=title`

###### Result

id | title | type 
---|-------|------
 1 | Potato | vegetable
 5 | Orange | citrus
 3 | Lime | citrus
 2 | Lemon | citrus
 4 | Carrot | vegetable
 
###### Response

`200` `"OK"`
 
###### Headers

`"Content-Range"` `0-4/5`

`"Accept-Range"` - `resource 50`


***


## Restful life cycle

Descriptions for the methods (get post put delete ...)