We have 5 VMs in deployment. 

* the username is `pub`
* they run in `RAILS_ENV=production` mode, except `sul-pub-dev` which runs in `RAILS_ENV=development` mode
* they each have MySQL database instance running locally


## Machines

Note: the library is the "Pub" team and is the maintainer of this harvesting code.  The "CAP" team is in the School of Medicine and maintains the CAP/Profiles website code.

| Environment  | Alias URL (for historical reasons) | Purpose  | SLA  | How to Deploy | Notes |
|---|---|---|---|---|---|
| `sul-pub-prod`  |  https://sulcap.stanford.edu | Production (i.e. the API that cap.stanford.edu connects to). The CAP team uses this in their production environment.  | Medium  |  `cap prod deploy`| bi-weekly harvests for data |
| `sul-pub-cap-qa`  | https://sulcap-qa.stanford.edu  | CAP team's UAT/QA environment (i.e. the API that cap-uat.stanford.edu connects to) | Low  |  `cap cap-qa deploy` |  bi-weekly harvests for data |
| `sul-pub-cap-dev`  | https://sulcap-dev.stanford.edu  | CAP team's development environment for the sul-pub software  | Low   | `cap cap-dev deploy`  | no automatic harvesting |
| `sul-pub-stage` | n/a | Pub team's QA/staging environment. | none | `cap stage deploy` | no automatic harvesting |
| `sul-pub-dev` | n/a | Pub team's development environment. | none | `cap dev deploy` | no automatic harvesting and runs in rails development mode |
