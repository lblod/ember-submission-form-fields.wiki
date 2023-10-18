For each field within this addon, you have the flexibility to implement various types of validations, ranging from simple "required" constraints to more specific value-based validations. Below, you can find a list of available validations and instructions on how to incorporate them into your fields.

# Validation types

* [RequiredConstraint](http://lblod.data.gift/vocabularies/forms/RequiredConstraint)
* [MaxLength](http://lblod.data.gift/vocabularies/forms/MaxLength)
* [Codelist](http://lblod.data.gift/vocabularies/forms/Codelist)
* [ExactValueConstraint](http://lblod.data.gift/vocabularies/forms/ExactValueConstraint)
* [UriConstraint](http://lblod.data.gift/vocabularies/forms/UriConstraint)
* [ValidDate](http://lblod.data.gift/vocabularies/forms/ValidDate)
* [ValidDateTime](http://lblod.data.gift/vocabularies/forms/ValidDateTime)
* [ValidInteger](http://lblod.data.gift/vocabularies/forms/ValidInteger)
* [PositiveNumber](http://lblod.data.gift/vocabularies/forms/PositiveNumber)
* [ConceptSchemeConstraint](http://lblod.data.gift/vocabularies/forms/ConceptSchemeConstraint)
* [ValidYear](http://lblod.data.gift/vocabularies/forms/ValidYear)
* [ValidEmail](http://lblod.data.gift/vocabularies/forms/ValidEmail)
* [ValidIBAN](http://lblod.data.gift/vocabularies/forms/ValidIBAN)
* [ValidPhoneNumber](http://lblod.data.gift/vocabularies/forms/ValidPhoneNumber)

# Examples

## Positive number
```ttl
ext:numericalInputField a form:Field ;
    sh:name "Numerical input" ;
    sh:order 221 ;
    sh:path ext:numericalInputValue;
    form:displayType displayTypes:numericalInput ;
    form:validations 
        [
            a form:PositiveNumber;
            form:grouping form:MatchEvery;
            sh:path ext:numericalInputValue;
            sh:order 1;
            sh:resultMessage "Needs to be positive"
        ] ;
    sh:group ext:mainPg .
```