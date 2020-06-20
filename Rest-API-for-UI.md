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

### 