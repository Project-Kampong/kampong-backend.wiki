## Useful links

[Repo README](https://github.com/Project-Kampong/kampong-backend/blob/master/README.md)

[Changelog](https://github.com/Project-Kampong/kampong-backend/blob/master/CHANGELOG.md)

[Latest API Docs](https://github.com/Project-Kampong/kampong-backend/blob/master/public/api-docs/index.md)

## REST API Service

### Default Query Params

The default query params input is supported on all `GET ALL...` endpoints (excluding `GET ALL...FOR...` eg. `Get all FAQs for a listing`)

The default query params accepted are:
1. `page`
2. `limit`
3. `sort`
4. Filter queries

#### `page` (eg. `page=2`)

Page number. 

Default: 1. 

For instance, with a `limit` of 25. Page 1 shows the 1st 25 entries, page 2 shows the next 25 entries. 

#### `limit` (eg. `limit=20`)

Number of entries to show. 

Default: 25. 

A `limit` of 25 will show 25 entries in the response data.

#### `select` (eg. `select=name,email`)

Object properties from response `data` to show. 

Default: all. 

If object property does not exist in `data`, throws an error.

#### `sort` (eg. `sort=name desc`)

*Sort criteria* (from property in response `data`) and *sort order* (`ASC` or `DESC`), separated by a single whitespace. 

Default: No sort criteria. If sort criteria is provided but no sort order, sort order defaults to `ASC`. 

If sort criteria does not exist in `data`, throws an error. If invalid sort order provided, will sort by ascending order.

#### Filter queries (eg. `name=Ron&email=ron@gmail.com`)

Exact keyword to filter by. Multiple filters can be stacked (see `eg` above) to achieve an `AND` filter. Format: `<field>=<keyword>`

#### Example URI with all query params 

```bash
/api/users?page=2&limit=10&select=name,email&sort=name desc&name=Ron&email=ron@gmail.com
```

#### Pagination

Pagination information is provided in all endpoints that accept the default query params.

##### Sample response body with pagination info
Request URI: `/api/faqs?page=2&limit=3`

Response body:
```json
{
    "success": true,
    "count": 8,
    "pagination": {
        "prev": {
            "page": 1,
            "limit": 3
        },
        "next": {
            "page": 3,
            "limit": 3
        }
    },
    "data": [
        {
            "faq_id": 4,
            "listing_id": 8,
            "question": "consequat nulla nisl nunc nisl duis bibendum felis",
            "answer": "24/7"
        },
        {
            "faq_id": 5,
            "listing_id": 5,
            "question": "mus vivamus vestibulum sagittis sapien cum sociis natoque penatibus et magnis dis",
            "answer": "Graphic Interface"
        },
        {
            "faq_id": 6,
            "listing_id": 15,
            "question": "mauris vulputate elementum nullam varius nulla facilisi cras",
            "answer": "conglomeration"
        }
    ]
}
```