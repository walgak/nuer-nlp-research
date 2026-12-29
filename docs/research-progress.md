# Research progress

## 29 December 2026 | Earlier feedback during registration

The development app now checks an eight-character email code before
asking for education, Nuer reading ability or optional documents. The
check sends only the email address and code. Applicants still review
the agreement last. A successful check alone creates no account and
grants no permission to contribute.

Local tests with sample accounts rejected a wrong code and a code
replaced after verification. The replacement worked, and the applicant
could translate while waiting for approval. A separate Swift test with
a simulated service confirmed that the form kept the answers and sample
attachment after a late rejection. Navigation on a physical phone still
needs testing. These checks do not measure completion rates or reviewer
quality.

## 28 December 2026 | Registration code requested from a physical phone

The test build launched on a physical phone and displayed the registration
form. After a connection interruption, a retry from the phone
produced a verification code in the local test service. This succeeded
on the original test build. Completing registration, checking account
separation and approving the applicant on the device are still pending.

A separate local test reproduced a browser error on the service check.
After the fix, requests with browser and app headers both received the
expected response. In a Linux test using a local connection, the Swift
client checked the service and requested a code for a sample account.
The service accepted the request. This test did not exercise the phone's
wireless connection or measure language quality.

## 28 December 2026 | Keeping test accounts separate on a shared phone

A developer can now prepare a test build that replaces an earlier build
on the same phone. It uses separate credentials and storage for sample
accounts, drafts and recordings. The test sign-in screen reports a lost
connection so an offline session cannot be mistaken for a successful
approval.

Automated checks rejected a missing test configuration and an ordinary
service address. The installation checks used simulated device tools.
These checks used no participant data.

## 28 December 2026 | Rehearsing access checks before a pilot

A temporary test service lets the team rehearse registration and approval
with separate applicant and administrator accounts. The service keeps
sample records outside the research corpus. It disables model training
and directs verification messages to the test operator.

In a local service test, a synthetic applicant could request a translation
while waiting for approval. The service denied access to vocabulary tasks
until approval, then returned a topic list and a sample task. The
administrator could view a synthetic supporting page during review.
The page became unavailable after approval. The test confirmed that the
temporary server data was cleared on shutdown.

A repeat test ran in a fresh Python environment without model training
libraries. After approval the service returned vocabulary cards to the
synthetic applicant. The team can check access controls independently
of model training during pilot preparation.

No speakers took part in this check. It provides no evidence about
usability or translation quality.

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
