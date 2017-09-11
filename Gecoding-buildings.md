## Using Carto Builder geocoder
Carto has relatively good documentation for geocoding datasets. To use the Carto Builder web interface, see this [link](https://carto.com/learn/guides/analysis/convert-text-into-city-and-admin-region-geometries) for an overview. For Location Data Services API usage, see these links: [overview](https://carto.com/location-data-services/geocoding/) and [documentation](https://carto.com/docs/carto-engine/dataservices-api/geocoding-functions/).

## Using Google Maps
To geocode a few addresses, using [Google Maps](https://www.google.com/maps) is a quick solution. Just enter the address in the search input on Google Maps. Once the result is shown and verified to be correct, find the latitude and longitude in URL and enter the values into the corresponding columns in your data CSV file.

For example, the latitude and longitude would be `38.8969188,-77.0311909` for this result.
```
https://www.google.com/maps/place/555+13th+St+NW+%23420,+Washington,+DC+20004/@38.8969188,-77.0311909,17z/data=!4m13!1m7!3m6!1s0x89b7b79713063033:0x49e2bc713bd36729!2s555+13th+St+NW+%23420,+Washington,+DC+20004!3b1!8m2!3d38.8969188!4d-77.0290022!3m4!1s0x89b7b79713063033:0x49e2bc713bd36729!8m2!3d38.8969188!4d-77.0290022
```