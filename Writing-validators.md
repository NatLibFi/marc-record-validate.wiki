This page provides guidelines for writing validators.

## Prototype

The module [validator-prototype](https://github.com/NatLibFi/marc-record-validate/blob/master/lib/validator-prototype.js) provides a no-op object for reference.

Validator is an object that has three properties:

### name
(*string*) Used to identify the validator in the results
### validate
A function called of a record to check whether it is valid as defined by the validator. The function receives a single parameter, **record**, which is an instance of [marc-record-js](https://github.com/petuomin/marc-record-js). The function must return results as an object specified by the [schema](https://github.com/NatLibFi/marc-record-validate/blob/master/resources/validate-results-schema.json). Off all the messages supported by schema only the *error* and *warning* messages have actual functionality. Warning messages indicate that the record is invalid but can be fixed by the validator. Error messages indicate problems with the record that cannot be fixed by the validator.

The following pattern can be used to iterate through each field:
```js
function getFields(record)
{
  return record.fields.filter(function(field) {
    return field.tag === '700' || field.tag === '710';
  });
}

return {
  validate: function(record)
  {
    return getFields(record).map(function(field) {
      /**
      * @internal Check field validity somehow and return results
      **/
    });
  },
  fix: function(record)
  {
    return getFields(record).map(function(field) {
      /**
      * @internal Fix the field and return results
      **/
    });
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
  validate: function(record)
  {

    var results = [];
    
    if (isInvalid(record)) {
      /**
      * @internal Add messages to results
      **/
    }

    return results;

  },
  fix: function(record)
  {

    var results = [];
    
    if (isInvalid(record)) {
      /**
      * @internal Fix the fields and add modification details to results
      **/
    }

    return results;

  }
};
```
### fix
An optional function that can be used to fix warnings reported by the validate function. Has the record as the only parameter and must return an object specified by the [schema](https://github.com/NatLibFi/marc-record-validate/blob/master/resources/fix-results-schema.json). The method is assumed to modify invalid fields in the record object.

## Utilities

The module [utils](https://github.com/NatLibFi/marc-record-validate/blob/master/lib/utils.js) provides functions to simplify writing validators. The object provided has two properties:

### validate
These methods are used to create validate results. The object has the following methods which all take a single parameter *message*:
- **debug**: Create a debug message
- **info**: Create a info message
- **warning**: Create a warning message
- **error**: Create a error message
### fix
These methods are used to modify the record and create fix results. The object has the following methods available:
- **modifyLeader** *(record, leader)*: xxx
- **addField** *(record, field)*: xxx
- **removeField** *(record, field)*: xxx
- **modifyFieldTag** *(field, tag)*: xxx
- **modifyFieldValue** *(field, value)*: xxx
- **addSubfield** *(field, subfield)*: xxx
- **removeSubfield** *(field, subfield)*: xxx
- **modifySubfieldCode** *(field, subfield, code)*: xxx
- **modifySubfieldValue** *(field, subfield, value)*: xxx

## Unit tests
Use [validator-prototype.spec.js](https://github.com/NatLibFi/marc-record-validate/blob/master/test/validator-prototype.spec.js) for reference when writing unit tests for validators.
## Generating a factory module
TODO