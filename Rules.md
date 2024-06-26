| Rule | Description | Metadata | Implementation | Options |
| --- | --- | --- | --- | --- | 
| field-should-have-a-description | Custom fields should have a description, describing how the field is used. | Custom Field | Identifies metadata files that end with `.field-meta.xml` and have a `__c` or `__e` in the filename. <br><br> Checks for a `<description>` tag in the file. <br><br> [src/rules/field-should-have-a-description.ts](https://github.com/tomcarman/sf-metadata-linter/blob/main/src/rules/field-should-have-a-description.ts) | Name: `level` <br> Value: `info`, `warning`, `error` |

