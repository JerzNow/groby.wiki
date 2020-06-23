# REST API

## Operations
### Grave list
Input parameters:
* Query (one item below):
** Cemetery
** City
** Location (lat lon)+radius in KM
* Filter (may be multiple, combined)
** Profession
** First/last name filter as string
* Order (one selected)
** Impact/importance score (default filter), ascending
** Distance from point (lat/lon), ascending
** Last name (asc/desc)
* Paging (for infinite scroll, required)
** firstRow - first row to be returned (starting from 0)
** rowsToFetch - page size for single download
Response:
List of person records for short display, include:
* First/last name


### Cemetery list
Operation to get list of cemeteries with some criteria. This included also information on the known graves on these.


### Map backend

### Person/grave details

### Accessing static resources


## Data types
### Grave list request
Here is an example of the grave list request:
```
{
//query parameters, use one only:
  "cemetery_id": 123, //id of the cemetery in database, 
  "city": "Warszawa", //use city name in local language,
  "origin": [21.123, 51.001], // use coordinates in WGS84 across the system. This may be present even if other query is defined (for sorting)
  "radius": 1000, //distance from origin coordinates, optional, if not defined use some reasonable default
//filters, may be applied regardless of the query. If not presents, then no filtering to be applied.
  "filter": {
    "occupation": ["writer", "sportsman"],
    "last_name": "Prus", //interpreted as 'like'
    "first_name": "Bolesław"
  },
// sorting, optional: if no sorting sent, then reasonable sorting should be provided by default by the backend
  "sort_by": "fame", //May be: "fame" (default sort is desc), "distance" (default is asc) or "last_name"
  "sort_order": "asc", //Values: asc/ascending desc/descending, case insensitive.
// paging:
  "first_row": 0, //first row to fetch, 0 is default
  "fetch_rows": 100 //number of rows to fetch, if not present then default is used (100?), if too big, then request fails
}
```
Grave list response:
```
{
  "first_row": 10,
  "last_row": 19,
  "response_status": "success", //if "error" then other data may not be present
  "error_message": "", //only if request is failure, should fail together with appropriate error code in http response
  "values": [
      {
        "grave_id": "some_id",
        "name": "Bolesław Prus",
        "picture": "1232asdfasdf.jpg", //picture if present
        "birth_date": "1812-10-02", // date of birth (if known)
        "death_date": "1930-01-02", // date of death (if known)
        "occupation": ["writer", "politician"], //occupations by dictionary available
        "tags": ["nobel"] //set of tags used to filter 
      },
      ...
  ]

}
```
### 