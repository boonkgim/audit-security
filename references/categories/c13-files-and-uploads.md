# C13 · Files and uploads

Cover the complete file lifecycle including previews, transformations, shared links and deletion. Separate intentionally public content from user-private material.

**Evidence to request**

Request file policies, transformation contracts, download authorisation rules and lifecycle test summaries.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C13.1 | Limit accepted file types and sizes using server-side checks suited to actual content. | Approved samples remain usable. Contract tests cover unsupported formats and size boundaries. |
| C13.2 | Keep untrusted uploads isolated from executable application content and restrict processing resources. | Storage design and processing records demonstrate controlled publication and bounded work. |
| C13.3 | Apply owner or tenant permissions to originals, previews and downloads. | Access tests cover derived files and the expiry policy for delegated download links. |
| C13.4 | Remove temporary objects and derived copies according to retention rules. | A dated lifecycle result includes abandoned uploads and confirms any justified retention exceptions. |

## Decision criteria

- **Public and private media.** Separate the access policy for public avatars from the controls for identity documents, including previews.
- **Processing.** Size limits on the original upload do not establish bounds on conversion. Request processing limits and outcomes for supported file formats.
- **Deletion.** An absent database row cannot establish removal of thumbnails or temporary copies. Request an object lifecycle summary for each relevant store.

Related categories include [C03](c03-access-control.md), [C16](c16-recovery-and-retention.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
