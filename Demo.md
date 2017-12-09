Create an org: `cf create-org cloudfoundry2`

List orgs: `cf orgs`

Create space: `cf create-space development2 -o cloudfoundry`

List spaces: `cf spaces cloudfoundry2`

List users in space: `cf space-users cloudfoundry2 development`

Create new user: `cf create-user JohnSmith JohnSmith`

Set org role: `cf set-org-role JohnSmith cloudfoundry2 OrgManager`

Set space role: `cf set-space-role JohnSmith cloudfoundry2 development SpaceManager`