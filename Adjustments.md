Simplified adjustment to handle adjusting stock up and down due to stock found or lost, cycle counts etc. There is a lot to do here and there is going to be complexity mapping to the existing messaging but this will be a good start for now
* idAdjustment
* idSupplierItemVariation
* qtyAdjustment
* idAdjustmentType

### adjustmentType
Will need an adjustmentTypes table as follows with values such as Cycle Count/Found/etc. as mentioned above
* idAdjustmentType
* name
* description