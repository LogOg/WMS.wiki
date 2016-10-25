## Item Master Files
These are sent ahead of the PO (supplier purchase order) to ensure that all items on the PO will be in the WMS with latest updates. The Supplier, then Supplier Variation and then Barcodes are sent in that order because the Barcode references the Supplier Variation which in turn references the Supplier. Thus the Supplier must exist to create the Supplier Variation and the Supplier Variation must exist to create the Barcode.

### Supplier
Supplier file sent 1st ahead of the PO. There is one Supplier per PO.
* supplier_id
* supplier_name
* supplier_description
* supplier_region
* supplier_country
* action (i.e. Create/Update/Delete -> in this case Create)

On receiving this message with the 'Create' messageType validate that the idSupplier does not exist already in the suppliers table. If it does update the supplier details otherwise create a new row. If the supplierName exists for another idSupplier return an error (400 or perhaps 409). 

### Variations
(Table - variations)
Note the variation is, for example the Samsung Galaxy 5 phone with the colour and capacity whereas the parent item is the Samsung Galaxy 5 phone without size and colour.

### Supplier Variations 
(Table - supplier_variations - see [Supplier Variations in WMS Data Structure])
(https://github.com/biggercommerce/wms/wiki/Data-structure#supplier-variations))
The supplier variation is the child of the variation so is the Samsung Galaxy phone with colour and capacity as per the parent variation but now includes the supplier
* supplier_variation_id
* variation_id - Need this to make sure do not co-locate Supplier Variations which have same variation_id, i.e. same Variation from different Suppliers
* name
* idItemAttribute - This will be stored in itemAttributes table
* idSupplier
* expiryDaysReceive - Nr of days or more till expiry date on expiry items, less and will not be able to receive item
* isSerialised - requires scanning the serial nr on receiving as well as on shipping
* action (i.e. Create/Update/Delete -> in this case Create)

On receiving this message with the 'Create' messageType validate that the supplier_variation_id does not exist already in the supplier_variations table in wms. If it does update the existing row otherwise create a new row. 

### ItemBarcode
Sent 3rd ahead of the PO, a row per barcode for this item. Note there can be multiple barcodes for an item and are all equivalent in the WH. A barcode cannot be shared between two items and sending a barcode into the system already belonging to another item will fail with appropriate message.
* idItemVariation
* barcode
* action (i.e. Create/Update/Delete -> in this case Create)(i.e. if we want to send message to system to remove barcode for an item so can get added for another item if backend system needed to do that)

On receiving this message with the 'Create' messageType validate that the barcode does not exist for another idItem, if it does return an error ('Barcode yyy already exists of supplier_variation_id xxx'). If the barcode already exists in the itemBarcodes table for the idItem then leave as is. If it does not then add for the idItem.
## Item Attributes
The important thing to remember with Item Attributes is that an item can both be a hazardous item which is also an expiry item, i.e. batteries. In addition having an Item Attribute will drive behaviour in the WH, i.e. you will not allow receiving items which will expire in less than the 'minDaysToExpiry'
Note on items table would have idItemAttribute
