# Problem Statement and User Persona

## Problem statement

Cloud security tools raise many alerts but often leave the engineer to assemble the context: what is exposed, who changed it, and whether a fix will break production. My hypothesis is that this slows real fixes, lets risky exposures stay open and causes the same issues to return.

**Goal:** take an engineer from alert to verified, lasting fix in one workflow.

## User persona (assumed, to validate)

**Priya, cloud security engineer.** She covers many AWS accounts and shares on-call duty. She does not own most of the resources she must protect.

- **Jobs:** decide what matters first, prove it is real, fix it or hand it to the owner, and leave an audit trail.
- **Pains:** duplicate alerts, switching between consoles and logs, unclear ownership, fear of breaking production.

**Scenario:** a production S3 bucket holding invoices becomes publicly readable after an infrastructure code change.
