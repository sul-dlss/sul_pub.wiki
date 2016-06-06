We have 5 VMs in deployment. 

* the username is `pub`
* they run in `RAILS_ENV=production` mode, except `sul-pub-dev` which runs in `RAILS_ENV=development` mode
* they each have MySQL database instance running locally

## Machines

1. `sul-pub-prod` (aka `sulcap`) is the primary production environment. The CAP team uses this in their production environment. Connected to http://cap.stanford.edu.  Has a Medium SLA.  Deployed with `cap production deploy`
1. `sul-pub-cap-qa` (aka `sulcap-qa`) is the UAT/QA environment. The CAP team uses this in their UAT/QA environment.  Connected to http://cap-uat.stanford.edu.  Has a Low SLA.  Deployed with `cap cap-qa deploy`
1. `sul-pub-cap-dev` (aka `sulcap-dev`) is the CAP team's development environment for the sul-pub software. Has a Low SLA.  Deployed with `cap cap-development deploy`
1. `sul-pub-stage` is the Pub team's QA/staging environment. Deployed with `cap staging deploy`
1. `sul-pub-dev` is the Pub team's development environment. Deployed with `cap development deploy`

## To be decommissioned

Server Name | User | Description |  Aliases |
--------------|------|-------------|--------|
sulcap-prod-old | lyberadmin | Old production server  |
sulcap-mysql-prod | lyberadmin | Old MySQL server  |
sul-pub-qa    | pub| Old QA server |