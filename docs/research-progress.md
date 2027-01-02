# Research progress

## 2 January 2027 | From registration to administration on one phone

A new practice session gives testers another trainer’s work to review
even when only one phone is available. Fictional words and sentences
exercise the normal agreement rules. Two short tones stand in for
recordings. The service uses temporary storage and does not train a model.

Automated requests to the local service followed one sample applicant.
An incorrect email code and a registration without agreement were
rejected. The registered applicant could translate with source credit
while waiting. Attempts to contribute, review work or administer
accounts were denied. A test administrator viewed a sample page and
approved the applicant. The page then became unavailable.

The new trainer could open the review queues. After a separate promotion
and a fresh sign-in, that account could issue and revoke an invitation.
A second test retrieved both sound files, submitted an audio assessment
and reviewed a credited reference pair. The service recorded two reviews
and awarded points.

These were service checks with synthetic accounts. The full sequence on
a physical phone, including camera and microphone use, remains unverified.
The tones cannot establish speech quality or pronunciation accuracy.

## 2 January 2027 | What contributors see at startup

The development app now keeps the folded N on screen while it checks
for a saved account on the iPhone. A returning contributor with a
saved session can go directly to their account. The sign-in screen
shows a single mark. The other mobile client and the administration
pages use the same drawing.

Automated checks compared the shipped images at different sizes and
checked the artwork for light and dark backgrounds. A Flutter test
sampled the transition to sign-in every 30 milliseconds. The two
images were never visible together at those points. Turning on Reduce
Motion during startup skipped the fade.

In the iPhone simulator, a test confirmed that the installed app
could load the same launch image at the expected size in both light
and dark appearances. Another checked that a missing test service
address did not leave the app stuck on the launch screen. The Android
release build and an unsigned iOS release build both compiled.

A physical phone check is still needed to see what appears immediately
after an update. These checks do not measure whether contributors
recognize the app more easily.

## 1 January 2027 | Trainer approval in the iPhone simulator

An administrator opened a sample supporting page, closed the preview
and approved an existing applicant in the app. The request moved from
pending to approved. The page was no longer available in the approved
record. A separate invitation test required explicit agreement and
kept the trainer's chosen dialect.

The simulator also checked two people using the same phone. One saved
a word and saw the translation in their contribution history. After
switching accounts, the second person saw their own history and an
empty pending list. The first person's word appeared in neither place.
Withdrawing and signing in again required a new consent decision.

All 30 interface tests passed against a disposable service with
synthetic accounts. The release build compiled without signing.
Testing on a physical phone, including taking a sample photograph,
remains open. No participant data or translation quality was assessed.

## 1 January 2027 | Access before approval and after withdrawal

In an iPhone simulator, a new applicant could translate while waiting
for a decision. A test administrator approved the application through
the service. When the applicant checked their status, the app opened
the vocabulary section and retained the selected dialect. The applicant
did not have to answer the same questions twice.

Separate service tests used synthetic accounts to check the boundaries
of that access. An invitation still required acceptance of the current
terms. An administrator could read the four application answers and view
a sample document. Approval ended access to that document.

After withdrawal the old session stopped working. Signing in again
allowed the person to review the agreement. Contribution access resumed
only after fresh acceptance, with a new participation identifier.
Earlier contributions stayed detached.

The initial simulator run stopped at the document viewer and failed
to sign in again after withdrawal. The follow-up above covers the
successful rerun.

## 1 January 2027 | Privacy checks for optional supporting pages

An applicant may submit a supporting document for an administrator to
review. The phone converts a selected page to a JPEG. The service now
uses a JPEG decoder that checks the image dimensions before reading
pixels. It creates a fresh review copy from those pixels. The document
stays separate from the language corpus.

Synthetic pages kept their pixel dimensions and dominant colours.
The review copies excluded an embedded description, comments and data
appended after the image. The service rejected oversized and truncated images.
A separate test confirmed that approval ended access to the review
copy. The updated runtime images passed the dependency audit.

This processing cannot remove personal information visible on the page.
The camera and document picker still need a physical phone test.

## 31 December 2026 | Dialect and spoken Nuer at registration

Applicants can now report a primary dialect and describe how well they
speak Nuer separately from how well they read it. Someone who understands
Nuer but does not speak it can say so. The dialect choices include mixed
and unsure responses. Administrators can see these answers alongside the
education level when deciding whether to grant contributor access.

A synthetic applicant verified an email address on a temporary local
service. The account could translate while awaiting a decision. The
service blocked submissions and self-approval. After a separate test
administrator approved the request, the applicant signed in again and
opened training material without repeating the profile questions.
Changing the primary dialect preserved the earlier dialect and its
reported spoken level.

The new flow still needs testing on a physical phone. Self-reports and
administrative approval do not establish proficiency or review accuracy.
These checks measured neither language quality nor model performance.

## 30 December 2026 | Loading feedback in the collection app

The vocabulary and phrase screens now use the same symbol as the
launch screen while loading. With Reduce Motion enabled, the symbol
stays still. The screen reader label remains “Loading”.

Local checks covered the artwork at small sizes on light and dark
backgrounds. Rebuilding the assets reproduced the same files. The
animation and screen reader behaviour still need testing on a phone.

## 30 December 2026 | Looking up reference translations before training

A tester reached Translate on a physical phone and tried an everyday
question. The test service returned no match even though the question
appeared in the NaathNLP conversational corpus. The service had no
approved pair or active model and did not consult the reference files.

Translate can now show an exact match from Tatoeba or the
[NaathNLP conversational corpus](https://huggingface.co/datasets/NaathNLP/eng_nuer_open_corpus)
(Tajnaam, 2026) with source credit and a reminder that it needs review.
Current trainer agreement takes priority. Looking up a sentence creates
no vote or training example. The project has permission for app use.
This repository distributes no corpus data.

The indexer read both Nuer column names in the published conversational
file. Of 191,111 rows, it retained 191,044 after excluding 67 whose two
sides were identical after Unicode, case and whitespace normalization.
These counts describe rows in one revision, including possible repeats.
They do not measure translation quality.

A local service test ran seven requests with a sample account awaiting
approval and repeated them after approval. Both forms of the question,
their reverse lookups, a Tatoeba pair in both directions and an unknown
input gave the expected results in both runs. The updated display still
needs a physical phone test. Fluent speakers have yet to assess the
wording and alignment.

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
