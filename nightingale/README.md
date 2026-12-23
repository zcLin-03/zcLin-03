# Nightingale · From care notes to reliable handovers

**When a note changes, what can the next person still trust?** I explored that question across three related projects. The first two are separate public builds. The third is a summary of my engineering work during the Nightingale NTU Mentorship Programme.

| Stage | Engineering question | Where to look |
| --- | --- | --- |
| 01 · Care timeline | Where did this information come from? | [Prototype code](https://github.com/zcLin-03/nightingale-cloud/tree/16ece5b3aef85b5c294ad18faf9ada9691608557) |
| 02 · Clinical review | Which version did the clinician approve? | [Challenge submission](https://github.com/zcLin-03/nightingale-clinic-build/tree/bc7156950884e66ee1f8417da4369b7f99a1679a) |
| 03 · Record review and handover | Can another engineer verify that the safeguards work? | [Engineering contributions](#03--record-review-and-handover) |

## 01 · Care timeline

I built a prototype that brings longitudinal notes into a single timeline. Its Glance view lets a reviewer start with a priority item and follow it back to the note that supports it. I used deterministic ranking and auditable revisions so that a reviewer could check both the source and its history.

That prototype focused on finding information. In the subsequent challenge, I worked on a different codebase and focused on what happens after someone acts on that information.

## 02 · Clinical review


**Can a clinician tell exactly what they approved, even after a source note changes?**

For a 72-hour engineering challenge, I extended a supplied clinical workspace with source-linked review, version-bound approval and a simulated delivery workflow. When a delivery response is lost, the system records an unknown outcome and prevents an automatic resend.

[Explore the submitted code](https://github.com/zcLin-03/nightingale-clinic-build/tree/bc7156950884e66ee1f8417da4369b7f99a1679a) · [Technical brief (PDF)](https://github.com/zcLin-03/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.pdf)

**Stack** · Python, FastAPI, PostgreSQL, SQLModel, React, TypeScript

### What I built on the supplied workspace

| Engineering problem | My approach |
| --- | --- |
| Conflicting allergy statements | Keep each statement linked to its source. Invalidate the earlier confirmation when the source changes. |
| Instructions change after review | Bind the approval receipt to the exact instruction and source versions the clinician saw. |
| A delivery response goes missing | Preserve the attempt and link any approved correction to its original payload. |

### Verification and limits

I exercised consultation review, patient guidance and a limited assisted-access flow in Microsoft Edge with synthetic data. Speech input and message delivery were simulated.

[Read the scenario assessment and limitations](https://github.com/zcLin-03/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.md)

## 03 · Record review and handover

**Nightingale NTU Mentorship Programme**

I worked on backend reliability, data integrity and AI evaluation. **Would our tests catch a broken safeguard?** That question shaped much of my work.

- **PostgreSQL and CI.** I wrote automated access-control tests and used mutation testing to check that the tests failed when I deliberately weakened a safeguard in an isolated environment.
- **Data contracts.** I translated integration requirements into JSON Schemas and executable Python tests. I also designed an approach to preserving record history and wrote SQL tests for corrections, retries and concurrent writes.
- **AI evaluation.** I built synthetic regression tests for source citations. For example, when two quotes come from the same document, the evaluator should check both, regardless of their order.
- **Workflow design and verification.** I helped build a nursing handover demo that showed open tasks, the person responsible for each next action and the supporting notes. I also independently checked browser workflows and documented reproducible steps for other engineers.

The team implementation and evaluation materials remain private. Both public builds use synthetic data. Neither establishes clinical effectiveness.
