A location type represents the definition of a location. It provides information on:
* item attributes accepted by a location
* location attributes accepted by a location
* pack sizes accepted by a location
* the maximum volume a location can handle

Since location types need to allow setting up of multiple combinations of the attributes and pack sizes, it's easier to represent the the relationships between the different sections with a diagram.

![Location Types Database Structure](https://github.com/biggercommerce/WMS-images/blob/master/location_types_db.png)

From the diagram above it's important to note:
- item attributes are dynamic in that new ones can be added/edited ad hoc. So we should not really have functionality tied to specific variation attributes in the warehouse 
- location attributes are fixed as warehouse functionality will be tied to these values.
- The required field on the associative tables allow managing if something is required or optional.