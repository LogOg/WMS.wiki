### CustOrder (header)
The following
* idCustOrder
* CustName
* CustSurname
* Address Line 1
* Address Line 1
* Address Line 1
* CustOrder (detail)
* idSupplierItemVariation
* qty
* shipByDate

### Packed
* idCustomerOrder (note for this we actually can split the customer order into multiple outbound instructions as stock comes in but lets keep it simple for now)
* parcelBarcode
* idSupplierItemVariation
* qtyPacked
* isFinalItem (i.e. is the final item to be packed for the order)

### Shipped
* idCustomerOrder (note for this we actually can split the customer order into multiple outbound instructions as stock comes in but lets keep it simple for now)
* parcelBarcode
* idSupplierItemVariation
* qtyPacked
* isFinalItem
* weight
* height
* length 
* depth
