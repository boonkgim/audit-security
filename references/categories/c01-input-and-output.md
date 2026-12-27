# C01 · Input and output

Cover user input, imports and partner data. Separate validation, database parameter binding and safe rendering. None establishes the others.

**Evidence to request**

Request input contracts, query-builder conventions, rendering policy and existing test results for each data flow.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C01.1 | Validate type, size, format and allowed values on the server before accepting data. | Schema tests cover accepted boundaries and show invalid submissions leave state unchanged. |
| C01.2 | Enforce cross-field rules and reject unsupported writable fields. | Contract tests show invalid date ranges fail and server-owned fields remain server-controlled. |
| C01.3 | Bind database values as parameters. Select dynamic identifiers from an approved set. | Implementation evidence covers both normal queries and reporting paths. Approved sorting and filtering still work. |
| C01.4 | Encode output for its rendering context. Apply a maintained sanitiser where HTML is intentionally supported. | Rendering tests show text remains text and approved rich formatting survives. |

## Decision criteria

- **Form and import.** A form validation result covers only the form. Request equivalent server-side schema results for imports, including the outcome of rejected rows.
- **Queries and reports.** A query library in the dependency list proves no particular binding behaviour. Ask for the named binding policy and the report’s sorting contract.
- **Rendering.** Plain text, links and rich text have different output rules. Ask for a rendering result for each supported context, including legitimate formatting.

Related categories include [C05](c05-api-data-minimisation.md), [C13](c13-files-and-uploads.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
