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
### Displaytype examples
#### defaultInput
```ttl
fields:testField a form:Field ;
    sh:name "Test field name" ;
    sh:order 1 ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:groupWhereMyFieldIsIncluded .
```
#### conceptSchemeSelector
```ttl
fields:myOptionsSelector a form:Field ;
  sh:name "Validation type" ;
  sh:order  2 ;
  sh:path form:displayType ;
  form:help """
     Text that will be displayed under the options dropdown
   """;
  form:displayType displayTypes:conceptSchemeSelector ;
  form:options """{"conceptScheme":"http://lblod.data.gift/concept-schemes/c5a91bd7-3eb5-4d69-a51b-9bac6bf345f6","searchEnabled":true}""" ;
  sh:group ext:groupWhereMyFieldIsIncluded .
```

## Form condition types
* [MatchValues](http://lblod.data.gift/vocabularies/forms/MatchValues)
* [SingleCodelistValue](http://lblod.data.gift/vocabularies/forms/SingleCodelistValue)

### Conditon type examples

#### MatchValues
```ttl
fields:myConditionalField a form:ConditionalFieldGroup ;
  form:conditions
      [ a form:MatchValues ;
```

#### SingleCodelistValue
```
fields:myConditionalField a form:ConditionalFieldGroup ;
  form:conditions
      [ a form:SingleCodelistValue ;
```

## Validation

### Grouping types
* [Bag](http://lblod.data.gift/vocabularies/forms/Bag): validator is expected to be able to do some custom validation a collection off values
* [MatchSome](http://lblod.data.gift/vocabularies/forms/MatchSome): validator can only process one value BUT only some (1 or more) off those values that get passed to the validator have to adhere
* [MatchEvery](http://lblod.data.gift/vocabularies/forms/MatchEvery): validator can only process one value BUT all values that get passed to the validator have to adhere
#### Grouping type examples

##### Bag example
```ttl
nodes:myCoolValidationNode
    a form:RequiredConstraint;
    form:grouping form:Bag;
    sh:order 1;
    sh:resultMessage "Dit veld is verplicht.".
```

##### MatchEvery example
```ttl
nodes:myCoolValidationNode
    a form:ExactValueConstraint ;
    form:grouping form:MatchSome ;
    form:customValue "1" ;
```

##### MatchEvery example
```ttl
nodes:myCoolValidationNode
    a form:MaxLength;
    form:grouping form:MatchEvery;
    form:max "999";
    sh:order 1;
    sh:resultMessage "Dit veld is verplicht.".
```

