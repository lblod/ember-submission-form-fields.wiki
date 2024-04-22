# Field Options

For some components it is possible to add some more configuration. There are two supported ways to do this. We can use the predicate `form:options` (<http://lblod.data.gift/vocabularies/forms/options>) that has a string value. This string value will hold the different options as a json object. If you do it with the `form:options` predicate know that this is the deprecated way of adding it. 

Adding extra configuration to a field by adding new predicates for each option is the way to go. Below you can find the available options and how you should be adding them.

### Field options

```ttl
@prefix fieldOption: <http://lblod.data.gift/vocabularies/forms/field-options/> .
```

#### Conceptscheme

predicate: `http://lblod.data.gift/vocabularies/field-options/conceptScheme`
object: A namedNode that will hold the conceptscheme

```ttl
@prefix exampleConceptSchemes: <http://example-concept-schemes/concept-schemes/> .

ext:subject
    fieldOption:conceptScheme exampleConceptSchemes:foo-bar-baz ;
```

#### Order by predicate

predicate: `http://lblod.data.gift/vocabularies/field-options/orderBy`
object: The predicate that holds the ordering of the items
```ttl
@prefix qb: <http://purl.org/linked-data/cube#> .

ext:subject
    fieldOption:orderBy qb:order ;
```

#### Search in options

predicate: `http://lblod.data.gift/vocabularies/field-options/searchEnabled`
object: A boolean value to enable or disable the search functionality of the component

```ttl
ext:subject
    fieldOption:searchEnabled true ;
```