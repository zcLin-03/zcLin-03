# Zhanchen Lin

I’m interested in backend systems, data infrastructure and reliable healthcare software.

## Featured project · Nightingale

**Can a clinician tell exactly what they approved, even after a source note changes?**

For a 72-hour engineering challenge, I extended a supplied clinical workspace with source-linked review, version-bound approval and a simulated delivery workflow. When a delivery response is lost, the system records an unknown outcome and prevents an automatic resend.

[Explore the submitted code](https://github.com/2339608419/nightingale-clinic-build/tree/bc7156950884e66ee1f8417da4369b7f99a1679a) · [Technical brief (PDF)](https://github.com/2339608419/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.pdf)

**Stack** · Python, FastAPI, PostgreSQL, SQLModel, React, TypeScript

### What I built on the supplied workspace

| Engineering problem | My approach |
| --- | --- |
| Conflicting allergy statements | Keep each statement linked to its source. Invalidate the earlier confirmation when the source changes. |
| Instructions change after review | Bind the approval receipt to the exact instruction and source versions the clinician saw. |
| A delivery response goes missing | Preserve the attempt and link any approved correction to its original payload. |

### Verification and limits

I exercised consultation review, patient guidance and a limited assisted-access flow in Microsoft Edge with synthetic data. Speech input and message delivery were simulated.

[Read the scenario assessment and limitations](https://github.com/2339608419/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.md)
