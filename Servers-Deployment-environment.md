We have 6 VMs in deployment (two are temporary for Profiles testing purposes). 

* the username is `pub`
* they run in `RAILS_ENV=production` mode
* they each have MySQL database instance running locally

## Machines

Note: the library is the "Pub" team and is the maintainer of this harvesting code.  The "CAP" team is in the School of Medicine and maintains the CAP/Profiles website code.

| Environment  | Alias URL (for historical reasons) | Purpose  | SLA  | How to Deploy | Notes |
|---|---|---|---|---|---|
| `sul-pub-prod`  |  https://sulcap.stanford.edu or https://sul-pub-prod.stanford.edu| Production (i.e. the API that cap.stanford.edu connects to). The CAP team uses this in their production environment.  | Medium  |  `cap prod deploy`| bi-weekly harvests for data |
| `sul-pub-cap-qa`  | https://sulcap-qa.stanford.edu or https://sul-pub-cap-qa.stanford.edu | CAP team's UAT/QA environment (i.e. the API that cap-uat.stanford.edu connects to) | Low  |  `cap qa deploy` |  bi-weekly harvests for data |
| `sul-pub-cap-dev`  | https://sulcap-dev.stanford.edu or https://sul-pub-dev.stanford.edu | CAP team's development environment | Low   | `cap cap-dev deploy`  | no automatic harvesting |
| `sul-pub-stage` | https://sul-pub-stage.stanford.edu | Pub team's QA/staging environment. | none | `cap stage deploy` | no automatic harvesting |
| `sul-pub-cap-dev-a` | https://sul-pub-cap-dev-a.stanford.edu | CAP team's development environment - used for Oracle Upgrade 2019-2020 | none | `cap cap-dev-a deploy` | no automatic harvesting |
| `sul-pub-cap-uat`  | https://sul-pub-cap-uat.stanford.edu  | CAP team's UAT/QA environment  - used for Oracle Upgrade 2019-2020 | Low  |  `cap cap-uat deploy` |  bi-weekly harvests for data |