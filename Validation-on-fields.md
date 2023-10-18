For each field within this addon, you have the flexibility to implement various types of validations, ranging from simple "required" constraints to more specific value-based validations. Below, you can find a list of available validations and instructions on how to incorporate them into your fields:

# Examples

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