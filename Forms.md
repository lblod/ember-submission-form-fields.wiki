# Creating a form with an input field
This is an example config file to display an `input field` in the `mainFg` (mainFieldGroup). This example comes from the [`test application`](https://github.com/lblod/ember-submission-form-fields/blob/master/tests/dummy/public/test-forms/basic-fields/form.ttl#L19). Below this example you can find what all the values our coming from and how to configure them in the config file.

```ttl
@prefix form: <http://lblod.data.gift/vocabularies/forms/> .
@prefix sh: <http://www.w3.org/ns/shacl#>.
@prefix displayTypes: <http://lblod.data.gift/display-types/> .
@prefix ext: <http://mu.semte.ch/vocabularies/ext/> .

##########################################################
# form
##########################################################
ext:mainFg a form:FieldGroup.

ext:form a form:Form;
    form:hasFieldGroup ext:mainFg.

##########################################################
#  property-group
##########################################################
ext:mainPg a form:PropertyGroup;
    sh:description "parent property-group, used to group fields and property-groups together";
    sh:name "Overview of all basic form fields" ;
    sh:order 1 .

##########################################################
# Input
##########################################################
ext:inputField a form:Field ;
    sh:name "Simple input" ;
    sh:order 220 ;
    sh:path ext:inputValue ;
    form:options """{}""" ;
    form:displayType displayTypes:defaultInput ;
    sh:group ext:mainPg .

ext:mainFg form:hasField ext:inputField . 
```

In your frontend application, you can use the RdfForm component to make a basic form, with the ttl-code above this will become a form with one basic input field. This is the HBS:

``` hbs
<RdfForm
    @groupClass="au-o-grid__item"
    @form={{this.form}}
    @graphs={{this.graphs}}
    @formStore={{this.formStore}}
    @forceShowErrors={{true}}
    @useNewListingLayout={{true}}
    @sourceNode={{this.sourceNode}}
/>
```

Using this this JavaScript code, the formTtl is the actual turtle code that we used above:

``` js
import Controller from '@ember/controller';

import { tracked } from '@glimmer/tracking';
import { inject as service } from '@ember/service';
import { ForkingStore } from '@lblod/ember-submission-form-fields';
import { sym as RDFNode } from 'rdflib';
import { FORM, RDF } from '../../utils/rdflib';

export const GRAPHS = {
  formGraph: new RDFNode('http://data.lblod.info/form'),
  metaGraph: new RDFNode('http://data.lblod.info/metagraph'),
  sourceGraph: new RDFNode(`http://data.lblod.info/sourcegraph`),
};

const SOURCE_NODE = new RDFNode('http://frontend.poc.form.builder/sourcenode');

export default class FormController extends Controller {
  @tracked formStore;
  @tracked form;

  graphs = GRAPHS;
  sourceNode = SOURCE_NODE;

  constructor() {
    super(...arguments)
    
    this.formStore = new ForkingStore();
    this.formStore.parse(formTtl, GRAPHS.formGraph.value, 'text/turtle');
    

    this.form = this.formStore.any(
      undefined,
      RDF('type'),
      FORM('Form'),
      GRAPHS.formGraph
    );

  }
```

This is where we get RDF and FORM from:

``` js
import { Namespace } from 'rdflib';

/**
 * Namespaces
 */
export const RDF = new Namespace('http://www.w3.org/1999/02/22-rdf-syntax-ns#');
export const FORM = new Namespace('http://lblod.data.gift/vocabularies/forms/');
```


# Fields
## Field predicates
* [sh:name](http://www.w3.org/ns/shacl#name)
* [sh:order](http://www.w3.org/ns/shacl#order)
* [form:displayType](http://lblod.data.gift/vocabularies/forms/displayType)
* [sh:group](http://www.w3.org/ns/shacl#group)
### Examples

#### DefaultInput
```ttl
ext:myFieldName a form:Field ;
      sh:name "Error message" ;
      sh:order 100 ;
      sh:path sh:resultMessage ;
      form:displayType displayTypes:defaultInput ;
      sh:group ext:formFieldPg .
```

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
## Grouping types
* [Bag](http://lblod.data.gift/vocabularies/forms/Bag): validator is expected to be able to do some custom validation a collection off values
* [MatchSome](http://lblod.data.gift/vocabularies/forms/MatchSome): validator can only process one value BUT only some (1 or more) off those values that get passed to the validator have to adhere
* [MatchEvery](http://lblod.data.gift/vocabularies/forms/MatchEvery): validator can only process one value BUT all values that get passed to the validator have to adhere
### Grouping type examples

#### Bag
```ttl
nodes:myCoolValidationNode
    a form:RequiredConstraint;
    form:grouping form:Bag;
    sh:order 1;
    sh:resultMessage "Dit veld is verplicht.".
```

#### MatchSome
```ttl
nodes:myCoolValidationNode
    a form:ExactValueConstraint ;
    form:grouping form:MatchSome ;
    form:customValue "1" ;
```

#### MatchEvery
```ttl
nodes:myCoolValidationNode
    a form:MaxLength;
    form:grouping form:MatchEvery;
    form:max "999";
    sh:order 1;
    sh:resultMessage "Dit veld is verplicht.".
```

# Form Conditions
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

### Creating a conditional field
**Property Group**
```ttl
ext:formFieldPg a form:PropertyGroup;
  sh:name "Field" ;
  sh:order 1 .
```

**Conditional Field Group**
```ttl
fields:maxLengthValidationCFG a form:ConditionalFieldGroup ;
  form:conditions
    [ a form:SingleCodelistValue ;
        form:grouping form:Bag ;
        sh:path rdf:type ;
        form:conceptScheme concept:dde3d2a3-e848-47ea-ba44-0f2e565f04ab ;
        form:customValue form:MaxLength
    ] ;
  form:hasFieldGroup fieldGroups:RequiredValidationFieldGroup .
```

**Fields that should be shown when option selected**
```ttl
fieldGroups:RequiredValidationFieldGroup a form:FieldGroup ;
  form:hasField ext:validationMaxLengthF .
```

**Field that needs to be shown**
```ttl
 ext:validationMaxLengthF a form:Field ;
      sh:name "Max characters" ;
      sh:order 101 ;
      sh:path form:max ;
      form:displayType displayTypes:defaultInput ;
      sh:group ext:formFieldPg .
```

**Add the conditional field group to your selection field**
```ttl
fields:validatonSelectorF a form:Field ;
  sh:name "Validation type" ;
  sh:order 2 ;
  sh:path rdf:type ;
  form:help """
   """;
  form:validations 
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path rdf:type ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ;
  form:displayType displayTypes:conceptSchemeSelector ;
  form:options """{"conceptScheme":"http://lblod.data.gift/concept-schemes/dde3d2a3-e848-47ea-ba44-0f2e565f04ab","searchEnabled":true}""" ;
  sh:group ext:formFieldPg ;
  form:hasConditionalFieldGroup fields:maxLengthValidationCFG .
```

**Add the selector to the a property group or subform**
```ttl
# SubForm
ext:formValidationValueItem a form:SubForm ;
  form:hasFieldGroup ext:validationsFG ;
  form:includes ext:validationResultMessageF .

ext:validationsFG a form:FieldGroup ;
  form:hasField fields:validatonSelectorF .
```
```ttl
# PropertyGroup
..
```

# Optional Form Features
All the underneath features can be added to listings, ex. property group listings

## Remove and Add
This feature gives the opportunity to add an remove fields or sections of a form.

```ttl
form:canAdd true;
form:canRemove true;
```
It's also possible to give an addLabel and removeLabel:
```ttl
form:addLabel "New section";
form:removeLabel "Remove section";
```


## Collapsible Fields
This feature gives the opportunity to make fields or sections collapsible.
```ttl
form:canCollapse true;
```


## Change order
This feature gives the opportunity to change the order of fields or sections.
```ttl
form:canChangeOrder true;
```

An overview how it looks under a listing (here under the listing of propertyGroups or sections in the formbuilder):
```ttl
ext:propertyGroupL a form:Listing;
  form:each ext:propertyGroupItem;
  form:scope ext:propertyGroupS;
  form:createGenerator ext:propertyGroupGenerator;
  form:canAdd true;
  form:addLabel "New section";
  form:canRemove true;
  form:canCollapse true;
  form:canChangeOrder true;
  form:removeLabel "Remove section";
  sh:group ext:mainPg;
  sh:order 1 .
```

## [Next up `Validation on fields`](https://github.com/lblod/ember-submission-form-fields/wiki/Validation-on-fields)
