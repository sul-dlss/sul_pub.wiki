We have 6 VMs in deployment (two are temporary for Profiles testing purposes). 

* the username is `pub`
* they run in `RAILS_ENV=production` mode
* they each have MySQL database instance running locally

## Machines

Note: the library is the "Pub/sul-pub" team and is the maintainer of this harvesting code within SUL.  The "CAP/Profiles" team is in the School of Medicine and maintains the CAP/Profiles website code at https://profiles.stanford.edu

Note that "CAP" stands for "Community Academic Profiles" and is the previous name for the "Profiles" system. It is NOT capistrano.

| Environment  | Alias URL (for historical reasons) | Purpose  | SLA  | How to Deploy | Notes |
|---|---|---|---|---|---|
| `sul-pub-prod`  |  https://sulcap.stanford.edu or https://sul-pub-prod.stanford.edu| Production (i.e. the API that that the Profiles system at profiles.stanford.edu connects to). The Profiles team uses this in their production environment.  | Medium  |  `cap prod deploy`| harvests every three days for data - see the https://github.com/sul-dlss/sul_pub/blob/main/config/schedule.rb file |
| `sul-pub-cap-qa`  | https://sulcap-qa.stanford.edu or https://sul-pub-cap-qa.stanford.edu | The Profile's team UAT/QA environment (i.e. the API that cap-uat.stanford.edu connects to) | Low  |  `cap qa deploy` |  bi-weekly harvests for data - see the https://github.com/sul-dlss/sul_pub/blob/main/config/schedule.rb file |
| `sul-pub-cap-dev`  | https://sulcap-dev.stanford.edu or https://sul-pub-dev.stanford.edu | The Profile's team development environment (i.e. the API that cap-dev.stanford.edu connects to) | Low   | `cap cap-dev deploy`  | no automatic harvesting |
| `sul-pub-stage` | https://sul-pub-stage.stanford.edu | DLSS's sul-pub QA/staging environment. | none | `cap stage deploy` | no automatic harvesting |
| `sul-pub-cap-dev-a` | https://sul-pub-cap-dev-a.stanford.edu | The Profile's team development environment - they are using this for an Oracle Upgrade that is running from 2019-2021 - it should go away when this upgrade is complete and will become the new CAP-DEV server (currently called `cap-dev`).  When this happens we should then rename it back to `cap-dev` to match what it used to be. | none | `cap cap-dev-a deploy` | no automatic harvesting |
| `sul-pub-cap-uat`  | https://sul-pub-cap-uat.stanford.edu  | The Profile's team UAT/QA environment - they are using this for an Oracle Upgrade that is running from 2019-2021 - it should go away when this upgrade is complete.  This will become the new UAT server (currently called `cap-qa`).  Later we will remove the `cap-qa` host and deploy target and keep this in its place.| Low  |  `cap cap-uat deploy` |  bi-weekly harvests for data |