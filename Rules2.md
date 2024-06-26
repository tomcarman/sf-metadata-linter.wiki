* [object-should-have-a-description](#object-should-have-a-description)
* [object-description-minimum-length](#object-description-minimum-length)
* [field-should-have-a-description](#field-should-have-a-description)

<br>

## object-should-have-a-description

#### Description
Custom objects should have a description, describing how the object is used.

#### Metadata Types
* Custom Object

#### Implementation

Identifies metadata files that end with `.object-meta.xml` and have a `__c` or `__e` in the filename. 

Checks for a `<description>` tag in the file. 

Source: [src/rules/object-should-have-a-description.ts](https://github.com/tomcarman/sf-metadata-linter/blob/main/src/rules/object-should-have-a-description.ts)

<br>

## object-description-minimum-length

#### Description
A custom object should have a description, describing how the object is used. The description should be at least `{option.minimumLength}` characters long.

#### Metadata Types
* Custom Object

#### Implementation

* Identifies metadata files that end with `.object-meta.xml` and have a `__c` or `__e` in the filename.
* Checks the length of the value in the `<description>` tag in the file against the `{option.minimumLength}`

Source: [src/rules/object-description-minimum-length.ts](https://github.com/tomcarman/sf-metadata-linter/blob/main/src/rules/object-description-minimum-length.ts)

#### Options

| name | description | type | example 
| --- | --- | ---| --- |
|`minimumLength`| The minimum length that the custom object description should meet. | integer | `30` |

<br>

## field-should-have-a-description

#### Description
Custom fields should have a description, describing how the field is used.

#### Metadata Types
* Custom Field

#### Implementation

* Identifies metadata files that end with `.field-meta.xml` and have a `__c` or `__e` in the filename.
* Checks the length of the value in the `<description>` tag in the file against the `{option.minimumLength}`

Source: [src/rules/field-description-minimum-length.ts](https://github.com/tomcarman/sf-metadata-linter/blob/main/src/rules/field-description-minimum-length.ts)

#### Options

| name | description | type | example 
| --- | --- | ---| --- |
|`minimumLength`| The minimum length that the custom field description should meet. | integer | `30` |


