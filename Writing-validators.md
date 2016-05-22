This page provides guidelines for writing validators.

## Prototype

The module [validator-prototype](https://github.com/NatLibFi/marc-record-validate/blob/master/lib/validator-prototype.js) provides a no-op object for reference.

Validator is an object that has two properties:
### name
(*string*) Used to identify the validator
### factory
(*function*) Function used to create the validator object. Can take a simple implementation-specific parameter.

***

The factory function will create an object with the following properties:

### validate
A function called on a record to check whether it is valid as defined by the validator. The function receives a single parameter, **record**, which is an instance of [marc-record-js](https://github.com/petuomin/marc-record-js). The function must return a Promise which resolves with results as an object specified by the [schema](https://github.com/NatLibFi/marc-record-validate/blob/master/resources/validate-results-schema.json). Off all the messages supported by schema only the *error* and *warning* messages have actual functionality. Warning messages indicate that the record is invalid but can be fixed by the validator. Error messages indicate problems with the record that cannot be fixed by the validator.

The following pattern can be used to iterate through each field:
```js
function getFields(record)
{
  return record.fields.filter(function(field) {
    return field.tag === '700' || field.tag === '710';
  });
}

return {
  name: 'foobar',
  factory: function() {
    return {
      validate: function(record)
      {
        return Promise.resolve(getFields(record).map(function(field) {
          /**
           * @internal Check field validity somehow and return results
           **/
        }));
      },
      fix: function(record)
      {
        return Promise.resolve(getFields(record).map(function(field) {
          /**
           * @internal Fix the field and return results
           **/
        }));
      }
    };
  }
};
```

The following pattern is for validators that need to perform more complex checks which depend on multiple different fields:
```js
function isInvalid(record)
{
  return record.fields.filter(function(field) {
    return field.tag === '700' || field.tag === '710';
  });
}

return {
  name: 'foobar',
  factory: function()
  {
    return {  
      validate: function(record)
      {

        var results = [];
        
        if (isInvalid(record)) {
          /**
           * @internal Add messages to results
           **/
        }

        return Promise.resolve(results);

      },
      fix: function(record)
      {

        var results = [];
        
        if (isInvalid(record)) {
          /**
           * @internal Fix the fields and add modification details to results
           **/
        }

        return Promise.resolve(results);

      }
    }
  }
};
```

Asynchronous validation is also possible because the method must return a Promise:
```js
function doAsyncFieldValidation(field)
{
  /**
   * @internal Do something here and return a Promise
   **/
}

function isInvalid(fields, results)
{

  var field = fields.shift();

  results = results ? results : [];

  if (!field) {
    return Promise.resolve(results);
  } else {

    /**
     * @internal Check if field is invalid and push to results
     **/
    return doAsyncFieldValidation(field).then(function(valid) {

      if (valid) {
        results.push(utils.validate.warning('foobar', field));
      }

      return isInvalid(fields, results);

    });

  }

}

return {
  name: 'foobar',
  factory: function()
  {
    return {  
      validate: function(record)
      {
        return getFields(record.fields);
      }
    };
  }
};
```

### fix
An optional function that can be used to fix warnings reported by the validate function. Has the record as the only parameter and must return a Promise with resolves with an object specified by the [schema](https://github.com/NatLibFi/marc-record-validate/blob/master/resources/fix-results-schema.json). The method is assumed to modify invalid fields in the record object.

## Utilities

[Utils](https://github.com/NatLibFi/marc-record-validate/blob/master/lib/utils.js) module provides functions to simplify writing validators. The object provided has two properties:

### validate
These methods are used to create validate results. The object has the following methods available:
- **debug**: Create a debug message
- **info**: Create a info message
- **warning**: Create a warning message
- **error**: Create a error message

Each method has the same signature: *(message, fields)*
- **message** (*string*): The actual validation message. Mandatory.
- **fields** (*array*): This parameter can be used to include field data in the message

### fix
These methods are used to modify the record and create fix results. The object has the following methods available:
- **modifyLeader** *(record, leader)*
- **addField** *(record, field)*
- **removeField** *(record, field)*
- **modifyFieldTag** *(field, tag)*
- **modifyFieldValue** *(field, value)*
- **modifyFieldIndicator** *(field, indicator_number, value)*
- **addSubfield** *(field, subfield)*
- **removeSubfield** *(field, subfield)*
- **modifySubfieldCode** *(field, subfield, code)*
- **modifySubfieldValue** *(field, subfield, value)*
- **modifySubfields** *(field, modifyCallback)*

#### Example
```js
return {
  name: 'foobar',
  factory: function()
  {
    return {
      validate: function(record)
      {
        return Promise.resolve(getFields(record).map(function(field) {
          return [utils.validate.warning('foobar')];
        }));
      },
      fix: function(record)
      {
        return Promise.resolve(getFields(record).map(function(field) {
          return [utils.fix.modifyFieldValue(field, 'foobar')];
        }));
      }
    };
  }
};
```

## Unit tests
Use [validator-prototype.spec.js](https://github.com/NatLibFi/marc-record-validate/blob/master/test/validator-prototype.spec.js) as base for validator unit tests. Test specifications should include all the tests in the prototype + tests for specific features.
## Generating a factory module
[generate-validate-bundle](https://github.com/NatLibFi/marc-record-validate/blob/master/bin/generate-validate-bundle) script helps creating a factory module that contains all validator modules from a certain directory.

### Usage
#### Print script usage instructions
```sh
$ node_modules/marc-record-validate/bin/generate-validate-bundle
USAGE: generate-validate-bundle [OPTIONS] <OUTPUT_FILE>

Options:
	-d, --directory	Directory where validator modules are found. Defaults to current working directory
	-m, --mask	File mask used to find module files
	-h, --header	File to use as a header to the output module

$
```
#### Generate the bundle
```sh
$ node_modules/marc-record-validate/generate-validate-bundle -d lib/validators lib/validate.js
```
#### Use the bundle
```js
var validate = require('./validate')(config);

validate(record).then(function(results) {
  console.log(results);
});
```