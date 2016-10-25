## WH Items (Supplier Variations)
* Items sent to the WH will be sent at Variation and child Supplier Variation level (with variation_id) and the WH will operate at the Supplier Variation level (i.e. at the lowest level above) unless the CO_LOCATE_SUPPLIER_VARIATIONS Global Variation is set to 1 (true). If true then can co-locate different Supplier Variations for same the Variation and the WH then operates at Variation level except for receiving on PO's (i.e. once put away the Supplier Variations for the same Variation are seen as equivalent). 
* If CO_LOCATE_SUPPLIER_VARIATIONS Global Variation is set to 0 (false), in order to distinguish between the same Variation (i.e. Samsung S6 Black 32GB) from different Suppliers (i.e. different supplier_variation_id's with the same variation_id) in the WH, the WMS will not allow co-locating (i.e. in same location) different supplier_variation_id's with the same variation_id. Note the WMS will implement user directed put away which will direct put away of a supplier variation item to a location already containing that supplier variation (based on other put away rules as well). This greatly increases picking efficiency where there is more than one of an item on a pick.
* The system will allow configuration as to whether to allow the same barcode to be shared across different Variations (i.e. more than one different product can share a barcode) by means of the Global CAN_SHARE_BARCODES configuration. For the scenario where the barcode may exist for one Variation only (CAN_SHARE_BARCODES = 0), this causes supplier purchase orders (PO's) to fail into the WMS if the Variation barcode exists for another Variation already in the WMS. Where CAN_SHARE_BARCODES = 1 (true) the same barcode may exist across multiple Variations and the system will not allow different variations to co-locate with the same barcode. Where it is configured to allow barcodes to be shared across Variations and the WH is unable to determine which Supplier Variation applies for a barcode scanned the system is to give the user the choice of all variations sharing that barcode.
* A WH can hold the stock of more than one organisation - for example Amazon Market Place (MP) sellers sell through the MP but own the stock. Warehouses will often hold stock for different companies and in Takealot's case they hold stock for Superbalist. Variation children for different organisations needs to be separately trackable in the WH. In order to distinguish between the same Variation (i.e. Samsung S6 Black 32GB) from different Organisations in the WH the WMS will not allow co-locating (i.e. in same location) different organisation_id's with the same variation_id.
* A user can select another location from the directed putaway location/zone allocated as long as it does not break the rules of co-location.

### Global Configurations
These are WH configurations which are above the level of Organisation, Supplier, Variation, Supplier Variation etc but will be overridden in certain cases as specified by the same Configuration at these lower levels.

Table - **global_configurations**
* configuration_id
* name - i.e. OVER_RECEIVE_PERCENTAGE - i.e. how much more than what is on the PO can be received
* value - i.e. 0 for global (default) over receive percentage to be overridden at the Organisation or Supplier level where applicable

# Locations
## Location Types
![Location Types Screen](https://github.com/biggercommerce/WMS-images/blob/master/Location Types screen.PNG )
### Location Types Inbound 
There are three variables which drive the put away Location Type behaviour, i.e. what can be put away to a Location. 
* The pack_size_id - i.e. can restrict which Pack Size/s are applicable for a Location Type (e.g. a certain Location Type may only allow Variation barcodes having 'PALLET' as Pack Size (i.e. for the Variation must have a row in variation_pack_barcodes for that barcode_id and that pack_size_id for the variation_id and then on the Location side must have a row in the location_type_pack_sizes table for the Location Type to be able to put away for that Pack Size))
* variation_attribute_id - the Location Type will only allow put away of Variations which have a row in the location_type_variation_attributes table for the Location Type and Variation Attribute of that Location - i.e. driven by the Variation Attribute/s - note if there is more than one Variation Attribute then all need to be satisfied for the location - note also these are driven entirely by the Variation and have nothing to do with where the Variation is in the WH. Location Attributes below different between where a Variation is in the WH
* location_attribute_id - this is driven by where a Variation is in the WH, i.e. a Variation with the 'HAZARDOUS' Variation Attribute is still 'HAZARDOUS' regardless of whether it has expired or not so the 'HAZARDOUS' attribute is a Variation Attributes. The 'EXPIRED' attribute is a Location Attributes as would be 'GENERAL' if the item was not expired and was put away to 'HAZARDOUS_GENERAL' pickable stock.

At receiving, based on the Expiry attributes as well as Variation Attributes, Pack Size attributes and Location Type attributes, the user putting an item (Supplier Variation) away after receiving will be directed to a put away zone containing the Location Type matching all the attributes of Variation Attribute, Pack Size and Location Type attributes. The zone will hold one or more locations of one Location Type only. 
These are the location types in the WH along with the required attributes on the Variation as well as Location type attribute tables (location_type_attribute_type;location_type_pack_sizes;location_type_location_attributes):
* GENERAL (Variation_Attribute - GENERAL;Pack Size - SINGLE/INNER;Location Variation - GENERAL) - standard model for e-commerce where user putting away finds a place where item will fit (chaotic putaway)
* MEDIA (Variation_Attribute - MEDIA;Pack Size - SINGLE/INNER;Location Variation - MEDIA) - chaotic locations for media which requires different shelving
* FIXED (Variation_Attribute - FIXED;Pack Size - INNER/OUTER;Location Variation - FIXED) - will allow one supplier_variation for one Organisation only
* FIXED_REPLENISHMENT  (Variation_Attribute - FIXED;Pack Size - TI/PALLET;Location Variation - FIXED) - bulk storage location for pallets and will generate picks automatically to replenish from these locations into the FIXED location when stock level at the FIXED location drops below a set threshold - will allow one supplier_variation for one Organisation only
* INBOUND_HOLDING (Variation_Attribute - none (i.e. no restriction) ;Pack Size - SINGLE/INNER/OUTER;Location Variation - INBOUND_HOLDING) - location to put stock into when it is in transit but needs to be temporarily located, i.e. received but not yet put away.
* INBOUND_HOLDING_BULK (Variation_Attribute - none  (i.e. no restriction) ;Pack Size - TI/PALLET;Location Variation - INBOUND_HOLDING) - location to put stock into when it is in transit but needs to be temporarily located, i.e. received but not yet put away.
* DAMAGED
* EXPIRED
* CUSTOMER_RETURN
* HAZARDOUS
* HAZARDOUS_DAMAGED
* HAZARDOUS_EXPIRED
* HAZARDOUS_CUSTOMER_RETURN

### Location Types Outbound
Outbound Locations are driven by additional attributes on the Outbound Order, for example if outbound_order_type is EXPRESS then will determine which staging pack location the outbound order items will go to.

* OUTBOUND_HOLDING (Variation_Attribute - none ;Pack Size - none  (i.e. no restriction - not applicable) ;Location Variation - OUTBOUND_HOLDING) - staging area for goods in the process of being picked
* PACK_GENERAL_STAGE (Variation_Attribute - GENERAL ;Pack Size - none; Location Variation - PACK_STAGE) - staging area before packing where pickers will locate picked totes to be packed
* PACK_EXPRESS_STAGE (outbound_order_type - EXPRESS ; Location Variation - PACK_STAGE) - as above but for EXPRESS Order Type items which need to go out quickly because the customer has paid extra for an express option
* COLLECT
* PACK_STATION
* PACKED - where there is no conveyor and automatic dimensioning and shipping there will be a need for a location o stage packed goods ready to be manually dimensioned and shipped
* TO_SHIP - awaiting courier - note will set up a TO_SHIP for each courier and could direct to the correct TO_SHIP based on the courier_id on the Outbound Order
* RETURN_TO_SUPPLIER
* HAZARDOUS_RETURN_TO_SUPPLIER

## Tables driving Location Types

Table - **location_types**
* location_type_id
* location_type_name 
* volume - this is the volume of this location type

### Location Type Item Attributes 
This is a link table between Item the Variation Attributes and the Location Types and is what determines what Item Attributes may be stored in a Location Type. For an Item Attribute to be stored in a Location it must have a Location Type which has a row in this table for the location_type_id and the item_attribute_id. User directed put away will also only direct to locations in this manner.

Table - **location_type_item_attributes**
* location_type_id - location_type_id for the Location Type for which the Location Attribute below is being added
* item_attribute_id - this is what ties the variation to the location type, i.e. if an Item has the item_attribute_id with name of 'HAZARDOUS' then will only be directed or allowed to be put in a location with that variation_attribute_id. These will be for example Locations with location_type_name of 'HAZARDOUS_GENERAL', 'HAZARDOUS_CUSTOMER_RETURNS' etc. 

### Location Type Pack Sizes
This is a link table for all the Pack Sizes which may be stored in a Location Type.
By default (but this is configurable) a Location Type FIXED_REPLENISHMENT will only allow Pack Size 'PALLET' and 'TI' (one layer of a pallet) whereas a 'GENERAL' location will only allow Pack Size of 'SINGLE' and 'INNER'.

Table - **location_type_pack_sizes**
* location_type_id
* pack_size_id - i.e. relating to one of SINGLE; INNER; OUTER ;TI; PALLET on the pack_sizes table

### Location Attributes
These are the WH attributes driving Location Types, i.e. CUSTOMER_RETURNS, DAMAGED, EXPIRED, FIXED_REPLENISHMENT, GENERAL.
These in combination with Variation Attributes and Pack Size attributes will combine to give Location Types through the location_type_location_attributes, location_type_pack_sizes and location_type_variation_attributes tables along with the variation_pack_barcodes, variation_attributes, pack_sizes and location_types tables. NB - what is important is that moving variations between Locations which have different Location_Attributes will affect stock levels and will result in adjustments being required to the ERP system. For example moving from a Location with Location Type which has Location Attributes of 'EXPIRED' to a Location Type with Location Attribute of 'GENERAL' will mean that the expired stock level needs to be decremented and good stock needs to be incremented in the ERP system. The Variation Attribute will not have changed because it is still the same Variation so if had a Variation Attribute of 'HAZARDOUS' for 'SINGLE' or 'INNER' Pack SIZE then the Location Types involved will be 'HAZARDOUS_EXPIRED' to 'HAZARDOUS_GENERAL' (i.e. the name of the location type contains the Location Attribute as well as the Variation Attribute). If was a pallet then the barcode being scanned would be that for the 'PALLET' or 'TI' and the Location Types there would be 'HAZARDOUS_EXPIRED_BULK' to 'HAZARDOUS_BULK'

Table - **location_attributes**
* location_attribute_id
* name - i.e. 'EXPIRED'
* description - a description of the attribute - i.e. 'Location Types having this attribute will hold expired stock only'

### Location Type Location Attributes
This table gives Location Attributes to a Location Type - see description above for more info

Table - **location_type_location_attributes**
* location_type_location_attributes_id
* location_attributes_id
* location_type_id

### Locations

Table - **locations**
* location_id 
* location_type_id
* barcode - location barcode which is scanned to scan items into or out of location
* mezzanine_level - for multi floor storage which floor
* isle_nr - alphanumeric isle nr
* rack_nr - within an isle what shelving rack nr is the location in
* location_nr - within the rack for isle_nr and rack_nr which location on that shelf is the item in
* x_coord - this can be a GPS coorinate or a relative x of x/y grid in meters depending on Global Configuration
* y_coord - this can be a GPS coorinate or a relative y of x/y grid in meters depending on Global Configuration
* supplier_variation_id - populated for FIXED and FIXED_BULK with the supplier_variation_id
* variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 1 (i.e. true) to store the Variation for the Location
* supplier_variation_id - populated when CO_LOCATE_SUPPLIER_VARIATIONS set to 0 (i.e. false) to store the Supplier Variation for the Location
* courier_id - optionally populated for TO_SHIP with courier_id - if populated can configure to push packed items which are ready to be collected by this courier to these locations