# 0006. Allow cosmetic corrections to released schemas

- Status: Accepted
- Date: 2026-12-18
- Pull request: #261
- Branches: 1.x, 2.x, 3.x

## Context

Record 0001 says that the approved numbered files "stay in place and stay
unchanged". A numbered file is an approved release, for example
`specification/ninjs-schema_3.3.json`.

A released file can contain a small error in text that is information only.
Two examples:

- The 1.8, 2.4 and 3.3 files gave the copyright year 2025 in the top-level
  `description`. The committee approved these releases in 2026. Pull request
  #261 corrects the year. The copies at `www.iptc.org/std/ninjs/` already
  say 2026.
- A property `description` has a spelling error.

Record 0001 gives no method to correct such an error. The only method is a
new minor version, and a new minor version needs a vote of the IPTC Standards
Committee. That is too much process for a correction that changes no
behaviour.

The `title` and `description` keywords are annotations. They have no effect
on validation:

- 2.x and 3.x use JSON Schema draft 2020-12. See
  [section 9.1](https://json-schema.org/draft/2020-12/json-schema-validation#section-9.1)
  of the validation specification.
- 1.x uses JSON Schema draft-07. See
  [section 10.1](https://json-schema.org/draft-07/json-schema-validation#rfc.section.10.1)
  of the validation specification.

## Options considered

### Option 1: Keep released files unchanged in all cases

The rule is simple. But a known error stays in a release until the next
minor version, and it stays in each older release permanently.

### Option 2: Correct the error only in a new minor version

The committee votes on each change. But a spelling correction then causes a
new version number, new test folders and new documentation. The older
releases keep the error.

### Option 3: Allow a cosmetic correction with working group approval

The working group corrects the released file in place. The committee does
not vote. The rule must define "cosmetic" narrowly, because each
`description` is free text.

## Decision

Option 3. This record amends the sentence in record 0001 that released files
stay unchanged.

This record is a working group rule. The working group decides it. The
committee votes on proposed changes to the public standard, not on the
rules of the working group.

A cosmetic correction to a released file is permitted when all of these
conditions are true:

- The change is only in the string value of a `description` keyword.
- The change corrects spelling, grammar, punctuation, a link or the
  copyright year.
- The change does not change the meaning of a property. A provider and a
  consumer use the property in the same way before and after the change.
- The change does not change the licence, the copyright holder or a version
  number.
- The validation test suite passes with no change to a test file.

The process is:

1. The correction is a pull request. The description says that the change is
   a cosmetic correction to a released file, and it lists each file.
2. The working group approves the correction. An approving review from a
   working group member who is not the author records the approval.
3. The same pull request makes the same correction in the working draft of
   each affected branch.

All other changes to a released file stay prohibited. This includes a change
to a `title`, because a release sets its `title` together with its `$id`. A
change to a property name, a type, a constraint, `$id`, a `title` or the
meaning of a `description` goes
into the working draft as a candidate change, and the committee votes on it.

If the working group does not agree that a change is cosmetic, the change is
not cosmetic.

## Consequences

- A released file can change after its release. The version number and the
  `$id` stay the same. Git history shows each correction.
- A consumer that keeps a local copy of a released schema can have different
  `description` text. Validation results are the same.
- The IPTC publishes each corrected file again at `www.iptc.org/std/ninjs/`,
  unless the published copy already has the correction.
- A cosmetic correction needs no decision record. The pull request is the
  record of the correction.

## Open questions

1. Does the working group report each correction to the committee at the
   next meeting?

## Committee outcome

- Decision: Accepted by the working group. The approval of pull request #261
  records the decision. The committee does not vote on a working group
  rule.
