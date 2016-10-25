A location is a predefined space within a warehouse that is associated to a location type. The location type defines what items are allowed to be stored within the allocated space - i.e the location.

# Location Type

A location type represents the definition of a location. It provides information on: 
- item attributes accepted by a location
- location attributes accepted by a location
- pack sizes accepted by a location
- the maximum length (being the maximum of LWD) a location can handle

## Item Attributes

These are attributes of an [item](www.linktoitemdefinition.com). They define the characteristics of an item - bulky, fast mover, high value - which will assist in determining how to deal with the inbound/outbound item in the warehouse.

## Location Attributes 

Location attributes relate to the state of n item in it's location. For example items can be in locations that relate to different location attributes over the course of it's time in the warehouse. An item could arrive in the warehouse and be placed in *good stock*, then it is sold and eventually returned and it would end up in *customer returns*. It could potentially be returned to *good stock* only to be damaged at a later stage and moved to a location that has the *damaged* location attribute.

Contrasting this with item attributes it is less focused on the physical characteristics of the item, but rather focusing on it's state. 

## Pack Sizes

Pack sizes determine where items of different dimensions can be put in the warehouse. It makes sense to allow huge pack sizes in different places to smaller pack sizes.

    locations
    ----------------
    * location_id
*     location_type_id
*     barcode - location barcode which is scanned to scan items into or out of location
*     mezzanine_level - for multi floor storage which floor
*     isle_nr - alphanumeric isle nr
*     rack_nr - within an isle what shelving rack nr is the location in
*     location_nr - within the rack for isle_nr and rack_nr which location on that shelf is the item in
*     x_coord - this can be a GPS coorinate or a relative x of x/y grid in meters depending on Global Configuration
*     y_coord - this can be a GPS coorinate or a relative y of x/y grid in meters depending on Global Configuration
*     supplier_variation_id - populated for FIXED and FIXED_BULK with the supplier_variation_id
*     variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 1 (i.e. true) to store the Variation for the Location
*     supplier_variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 0 (i.e. false) to store the Supplier Variation for the Location
*     courier_id - optionally populated for TO_SHIP and TO_SHIP_BULKY with courier_id - if populated can configure to push packed items which are ready to be collected by this courier to these locations depending on whether bulky or not