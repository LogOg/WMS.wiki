## Inbound Flow
![Inbound flow](https://github.com/biggercommerce/WMS-images/blob/master/E-Comm.high.level.flow.-.New.Page.jpeg)
* Stock will be ordered from suppliers by two drivers, customer orders on lead time (not in stock) and bulk replenishment for fast moving consumer goods (FMCG) which must be in stock (i.e. dog food and nappies). 
* When a customer orders they will see on the site which items are in stock and which will have a lead time (i.e. 5 to 7 days). 
* Based on the supplier lead time the ERP will calculate a Ship by Date (from the WH) as well a Promise Date to the customer which is the Ship by Date plus nr days to get from WH to customer.
* Stock on a customer order that is already in stock in the Wh will go into On Hold status while stock not yet in stock will go immediately on to New Order and then once the PO is placed will go on to Ordered from Supplier. 
* As soon as stock is received into the WH for that PO the customer order items linked to the PO in the ERP will go to On Hold. Once all stock for a customer order is in On Hold status the ERP will drop the outbound instruction (OBI). Note an ERP can also drop an OBI for part of a customer order while waiting for the rest of the stock to arrive.
* One option to ensure that the latest Item Master data is in the WH is to, before sending a PO(Purchase order to Supplier) file to the WH, for the ERP system to send a Supplier, Item and Item Barcode file ahead of the PO in that order for all Items on the PO. 
* Another option is for the ERP system to send Item Master data down to the WMS whenever there is a change to the Item Master data. WMS does not dictate this but the PO will fail if there is missing Item Master data, i.e. attempt to send down an Item which does not exist in the WMS Catalogue. 
PO will also fail if the barcode exists for another Item in the WMS Catalogue which does not share the same idItemLine (i.e. the product is same barcode but is an entirely different Item Line). 
* Doing Auto inter branch transfers (Auto IBT's) will not be catered for (i.e. pulling stock from a remote WH to the local WH for a local customer order, i.e. from JHB WH to CT WH for a CT order).The ERP must ship everything from remote if possible otherwise split the shipment to ship from JHB what can be shipped and from CT what can be shipped and what will come in on lead time. The WMS does not need to concern itself with any of this, this will all be done in the ERP.
* Stock IBT's will be catered for where stock not linked to customer orders is balanced between WH's and will go out on an OBI (same format as customer order) with type Outbound IBT and arrive on PO with type  Inbound IBT.

## Item Master Files
See - [Catalogue - Item Master Files](https://github.com/biggercommerce/wms/wiki/Catalogue#item-master-files)

## PO 
This will have a header containing all detail which will not change at a line level per item (i.e. PO nr, PO ETA date, etc.). There will then be PO detail which is the detail of each item on the PO which will hold information such as the Item Id, Item qty to be received, etc.

### System Load
The load for PO's is not so much in the nr of PO's but more for the nr of items on a PO. 
For books/DVD this could be upwards of a thousand items on a PO and this could multiple out to 10x this nr with time or for large players.
Of course the item master data is an issue here with many Items per PO. Customer could opt to either push Item master data ahead of the PO to make sure it is there and up to date or if their Catalogue system is good then update after updates within Catalogue. The WMS will not dictate this but will expect all Items on the PO to exist with a Supplier and Barcode/s

### PO (header)
This is the Purchase Order header to a Supplier to order stock. The expectedDate is the latest the PO should arrive at the WH and is calculated based on the Suppliers lead time in the ERP system.
* idSupplier
* PONr
* expectedDate
* action (i.e. Create/Update/Delete -> in this case Create)(note will also need Update and Delete at a later stage)


### PO (detail)
This is the Purchase Order detail and there is a row per item with qty on the PO.
* IdSupplierItemVariation
* idItemVariation
* qty
* much more stuff

Here the user will need to scan the items in. In order to do this we might need a telnet session to the guns or for now we could key in the barcodes. The steps for receiving are as follows for this lite version:
* Select receive
* Scan/enter the PO nr
* User will be prompted to scan the Receiving Station (i.e. location barcode - see locations)
* System to check what items can still be scanned in on the PO and display to the user with a qty which can still be received
* Allow the user to scan/enter the barcode for an item on the PO and a qty to receive (validate not more than allowed)
* Allow the user to scan a barcode into which will scan the item (tote)(in order to do this will need inboundBarcode table (later will add that can scan inbound tote barcode then receive into it then when full or finished will close and send all items up together for that tote (must give this some thought)

### Received
This is the simple receiving row for now which will be used to send message back to the ERP system that an item has been received. Could be a single or multiple qty. We will deal with receiving damages and expiries later as well as split shipments and ASNs (advanced shipping notifications))
* PONr
* idSupplierItemVairation
* qtyReceived

On receiving the PO 

### Put Away
This is putting away to the pickable locations from the inbound tote (plastic barcoded box, essentially an inbound movable location)
* PONr
* idSupplierItemVariation
* qtyPutAway

## Attributes to drive receiving
### Expires Attribute (to be considered - receiving by eaches or by qty)
An Item has the 'Expires' attribute set when there is a row in the ItemAttributes table with the idAttribute for the 'Expires' attribute along with the idItem and the 'ValueName' will be 'minDaysToExpire' with a 'Value' set in days (i.e. 180). When this item is scanned at receiving then the Scanner will show 'Expiry Item' at the header and will prompt the user for the expiry date --/--/----(dd/mm/yyyy). On entering the expiry date the system will subtract the expiry date entered from the current date and if the difference is less than the 'minDaysToExpire' then the item is not received and the user is directed to the 'Inbound Expired' location and must scan the item into that location. The item is not regarded as received into the WH but within the WH it is possible to track inventory in the Inbound Expired zone. Optional messagin can be sent to the ERP with this detail
### Assortment Attribute (to be considered - receiving by eaches or by qty)
A parent assortment Item has the 'ParentAssortment' attribute set when there is a row in the ItemAttributes table with the idAttribute for the 'ParentAssortment' attribute, idItem and the 'ValueName' and 'Value' set to null. 
A child assortment Item has the 'ChildAssortment' attribute set when there is a row in the ItemAttributes table with the idAttribute for the 'ChildAssortment' attribute, idItem and the 'ValueName' of 'idParentItem' and 'Value' set to the idItem of the parent assortment item (there can be many children). 
When this item is scanned at receiving the Scanner will show 'Assortment Item' at the header and will show the user a list of the children Items for this parent which have a child SupplierItemVariation (must check this in case show the user a child Item which does not have an ItemVariation child and/or SupplierItemVariation grand child).
On selecting the child item and pressing 'Go' the parent received will be decremented and the child incremented. There will be adjustments to the ERP system where the adjustment will have the name and id of 'Decrement Parent Assortment' and'Increment Child Assortment' respectively.