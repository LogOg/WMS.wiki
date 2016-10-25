Locations are the physical locations within the warehouse. It holds positioning information and links to the location type which determines the item and locations attributes the location is restricted to.

    locations
    ----------------
    location_id
    location_type_id
    barcode - location barcode which is scanned to scan items into or out of location
    mezzanine_level - for multi floor storage which floor
    isle_nr - alphanumeric isle nr
    rack_nr - within an isle what shelving rack nr is the location in
    location_nr - within the rack for isle_nr and rack_nr which location on that shelf is the item in
    x_coord - this can be a GPS coorinate or a relative x of x/y grid in meters depending on Global Configuration
    y_coord - this can be a GPS coorinate or a relative y of x/y grid in meters depending on Global Configuration
    supplier_variation_id - populated for FIXED and FIXED_BULK with the supplier_variation_id
    variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 1 (i.e. true) to store the Variation for the Location
    supplier_variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 0 (i.e. false) to store the Supplier Variation for the Location
    courier_id - optionally populated for TO_SHIP and TO_SHIP_BULKY with courier_id - if populated can configure to push packed items which are ready to be collected by this courier to these locations depending on whether bulky or not