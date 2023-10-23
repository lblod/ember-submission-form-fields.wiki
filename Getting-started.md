## Compatibility

* Ember.js v3.28 or above
* Ember CLI v3.28 or above
* Node.js v14 or above
* ember-auto-import v2+


## Installation
```
ember install @lblod/ember-submission-form-fields
```


## Running the Dummy Application

This addon includes a demonstration application that serves as a visual showcase for all the components and items featured within. This application allows users to interact with and observe each component or item in action, providing a hands-on experience to better understand their functionality.

### Running the app
1. `cd` into the project folder `/ember-submission-form-fields`
2. Start the application  with `npm run start` or `ember serve -p <PORT>` 

### Configuration of the forms
For each item featured in the application, there is an associated "turtle config" file. These [configuration files](https://github.com/lblod/ember-submission-form-fields/tree/master/tests/dummy/public/test-forms) contain valuable information and settings that can be leveraged when integrating these components into your own application. They serve as a valuable resource for seamlessly implementing and customizing these components to suit your specific requirements.


## Development

When creating new functionality for the `ember-submission-form-fields` you can do this by [running the test app](https://github.com/lblod/ember-submission-form-fields/wiki/Dummy-application#running-the-app) and create a dummy version of your new feature.

1. Look at the titles in the test app and see if your feature belongs to an already existing section. Otherwise create a new folder for your feature.
2. Depending on what you did in step one you can now add or create your new configuration for the feature.
3. As you are serving the test app everything you are adding will be visual in the application as you are implementing it.
4. Once your feature is done create a [PR](https://github.com/lblod/ember-submission-form-fields/compare) and let it be reviewed by another developer.

**Note**: This addon is used in `multiple applications` so when updating things in this addon make absolutely sure that you are `not breaking` anything.