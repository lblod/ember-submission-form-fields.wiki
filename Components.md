Within this addon, a collection of UI components is available. These components are dynamically displayed based on the provided `displayType`. In other words, the `displayType` parameter determines which UI components are presented, offering flexibility and customization to suit specific needs.

## RDF form
The `RDF-form` serves as the starting point for utilizing these components, such as displaying a `TextArea` field. You will use this component in your `.hbs` file and provide the expected parameters to it.

```hbs
{{!--  RDF form example --}}
<RdfForm
  @groupClass="au-o-grid__item"
  @form={{@form}}
  @graphs={{@graphs}}
  @sourceNode={{@sourceNode}}
  @formStore={{@formStore}}
  @show={{this.formConfig.isReadOnly}}
  @forceShowErrors={{@forceShowErrors}}
  @useNewListingLayout={{true}}
/>
```