## Field Display Types
All display types used in code are defined [here](https://github.com/lblod/ember-submission-form-fields/blob/master/addon/utils/display-type.js#L136)
* [alert](http://lblod.data.gift/display-types/alert)
* [bestuursorgaanSelector](http://lblod.data.gift/display-types/bestuursorgaanSelector)
* [caseNumber](http://lblod.data.gift/display-types/caseNumber)
* [heading](http://lblod.data.gift/display-types/heading)
* [checkbox](http://lblod.data.gift/display-types/checkbox)
* [conceptSchemeMultiSelectCheckboxes](http://lblod.data.gift/display-types/conceptSchemeMultiSelectCheckboxes)
* [conceptSchemeMultiSelector](http://lblod.data.gift/display-types/conceptSchemeMultiSelector)
* [conceptSchemeRadioButtons](http://lblod.data.gift/display-types/conceptSchemeRadioButtons)
* [conceptSchemeSelector](http://lblod.data.gift/display-types/conceptSchemeSelector)
* [date](http://lblod.data.gift/display-types/date)
* [datePicker](http://lblod.data.gift/display-types/datePicker)
* [dateTime](http://lblod.data.gift/display-types/dateTime)
* [defaultInput](http://lblod.data.gift/display-types/defaultInput)
* [files](http://lblod.data.gift/display-types/files)
* [files variation 1](http://lblod.data.gift/display-types/files/variation/1)
* [numericalInput](http://lblod.data.gift/display-types/numericalInput)
* [property group](http://lblod.data.gift/display-types/property-group)
* [remoteUrls](http://lblod.data.gift/display-types/remoteUrls)
* [remoteUrls variation 1](http://lblod.data.gift/display-types/remoteUrls/variation/1)
* [switch](http://lblod.data.gift/display-types/switch)
* [textArea](http://lblod.data.gift/display-types/textArea)
* [vLabelOpcentiem](http://lblod.data.gift/display-types/vLabelOpcentiem)
* [customSearch](http://lblod.data.gift/display-types/customSearch)
* [dateRange](http://lblod.data.gift/display-types/dateRange)
* [search](http://lblod.data.gift/display-types/search)
### Example
```ttl
fields:testField a form:Field ;
    sh:name "Test field name" ;
    sh:order 1 ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:groupWhereMyFieldIsIncluded .
```
