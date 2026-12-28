# Research progress

## 28 December 2026 | Contributor access and privacy

### Who can contribute

In the development version, registered users can translate while an
administrator reviews their request to contribute. A user whose request
is declined keeps access to translation. Approval lets a user contribute
and review. Each proposed translation still needs independent review.

Applicants report their education and how well they read Thok Naath.
Spoken fluency is a separate question. People can apply at any level,
including those who have had no formal schooling or who do not yet read
Thok Naath. A supporting document is optional. The application does not
assign an automatic score to a person or their translations based on
these answers.

### How application information is handled

Only administrators can open supporting pages during a pending review.
A decision removes the pages. If the request remains pending, access to
the pages expires after 30 days and the system schedules them for deletion.
The two answers stay with the account until final deletion. The project
excludes both the answers and the pages from model training and dataset
exports.

### What the tests established

A development test used synthetic accounts and a sample document.
A pending user could translate, but the service refused a contribution.
After an administrator approved the request, the same session could
access contribution tasks. The administrator could open the sample
page during review and could no longer retrieve it after approval.
Separate tests covered approval without a document and page expiry.

### What remains open

Self-reported reading ability does not establish a person's ability to
judge translation quality. The [proposed study](research-protocol.md)
calls for independent bilingual review. A question for the pilot is
whether the application process discourages fluent speakers who read
little Thok Naath. These checks establish software behaviour only.
Recruitment effects, reviewer agreement and translation quality remain
unmeasured.
