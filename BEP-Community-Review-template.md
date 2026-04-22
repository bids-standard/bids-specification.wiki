Below is the markdown for a community review discussion.

Community reviews should be started in https://github.com/bids-standard/bids-specification/discussions/categories/bep-review

The following variables need filling in:

* `NUMBER`: BEP number (including leading zeros)
* `PR`: PR number
* `BLURB`: BEP-lead provided blurb describing the BEP. If not provided, it can be very minimal.
* `SECTION`/`SUBSECTION`: Title of sections, descending into hierarchy to help orientation.
* `SECTION-SLUG`/`SUBSECTION-SLUG`: Path components of sections
* `EXAMPLE`/`EXAMPLE-URL`: Name of examples and path to a directory containing the example (not the PR)
* `REVIEW-PERIOD`: English description of review period
* `NEXT-BIDS`/`WHEN`: Next BIDS release, expected timeline

```
We are pleased to announce the community review period for BIDS Extension Proposal (BEP) {NUMBER}!

{BLURB}

The draft specification may be found at: https://bids-specification--{PR}.org.readthedocs.build/en/{PR}/, with the most significant changes in [{SECTION} - {SUBSECTION}](https://bids-specification--{PR}.org.readthedocs.build/en/{PR}/{SECTION-SLUG}/{SUBSECTION-SLUG}.html).

The proposed changes may be found at https://github.com/bids-standard/bids-specification/pull/{PR}. To view the source difference, click the [Files changed](https://github.com/bids-standard/bids-specification/pull/{PR}/files) tab.

Example datasets may be found at:

* [{EXAMPLE}]({EXAMPLE-URL})
* ...

# Procedure

## Review period

Community review is open from {REVIEW-PERIOD}.

## Voting

This discussion is a poll, which you can vote in once and cannot change your response. Therefore, please vote once you are satisfied that your answer will not change.

If you vote "No", you may create a thread to explain your reasoning or send a private email to bids.maintenance [at] gmail.com so that your position can be fully understood.

## How to review

Use threads in this discussion to request clarification or changes to the BEP. Each independent topic or proposed change should have its own thread. Please review existing threads and consider adding comments to those, if your topics are already being discussed. If your concerns are adequately represented by an existing comment or comments, consider using the 👍🏻 reaction button to indicate agreement in place of extending the discussion.

Where possible, propose the specific text you would like to see added or removed.

For minor issues, such as typos, feel free to make code suggestions only, using the [suggest feature](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/commenting-on-a-pull-request#adding-comments-to-a-pull-request) on the [BEP{NUMBER} pull request](https://github.com/bids-standard/bids-specification/pull/{PR}/files). These suggestions may be accepted or rejected without discussion, so *do not* make substantial proposals in this way.

## Hands-on testing

We strongly encourage reviewers to try the proposed specification against their own data and/or tooling, as practical experience often surfaces issues that are not apparent from reading the spec alone. If you have existing datasets that fall within the scope of this BEP, please attempt to organize (a subset of) them according to the draft, and report any ambiguities, friction points, or missing fields as threads in this discussion. Similarly, if you maintain tools that produce or consume BIDS data in this domain, consider prototyping support against the draft and sharing your findings. To validate a candidate dataset against the schema associated with this PR (rather than the released schema), pass the PR-specific schema URL to `bids-validator`, e.g.:

    bids-validator --schema https://bids-specification--{PR}.org.readthedocs.build/en/{PR}/schema.json [options] [path]

Reports of successful validation on real-world data are as valuable as reports of failures — both help the BEP leads gauge readiness for merging.

## Finalization

Once the review period is finished, the BEP leads and maintainers will consider the entire discussion, identify outstanding points to be resolved, and work toward finalizing the BEP. Community members may be asked to participate in this process to provide the necessary expertise.

Before being merged, the BEP will be integrated into the BIDS validator, and the examples ([1]({EXAMPLE_PR}), ...) must pass the validator.

A BIDS {NEXT-BIDS} release is anticipated in {WHEN}.

If, for any reason, a critical issue is found after the BEP is merged, the BEP will be reverted while the issues are addressed. At the discretion of the BIDS steering group and maintainers group, depending on the scope of changes, a new community review period may be opened.
```