| Rule | Rule Id | Short Description | Full Description | Object | Implementation | Options |
| --- | --- | --- | --- | --- | --- | --- | 
| Custom Fields should have a Description | field-should-have-a-description | Custom fields should have description. | Custom fields should have a description, describing how the field is used. | Custom Field | [src/rules/field-should-have-a-description.ts](https://github.com/tomcarman/sf-metadata-linter/blob/main/src/rules/field-should-have-a-description.ts) <br><br>Identifies metadata files that end with `.field-meta.xml` and have a `__c` or `__e` in the filename. <br><br> Checks for a `<description>` in the file. | None |

