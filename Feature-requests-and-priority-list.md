# Feature requests / road map

## Features
This list is fed from the OD forum's thread [package-management-distribution-organization-v0-6](https://forum.orthogonaldevices.com/t/package-management-distribution-organization-v0-6)

* Add **dependencies** as a required field
* Refactor the firmware version data to be more useful programmatically
* ~~Link other repositories to track releases (ER-301 firmware, other developer's releases, etc.)~~ Link to latest GitHub release **added** in v0.4.02-beta
* ~~Add YT video's to the project layout~~ **DONE** 
* ~~Add markdown pages for separate unit instructions~~ **DONE**
* ~~Make categories and units searchable on the home page~~ added in v0.2.00-beta

## Dreams, long-shots, the future

I'm looking into Strapi as a headless CMS and API server for the content. Might be fun.

## Bugs, postponed features
* ~~Sort projects by last Updated does not work well without a persistent database (dates are overwritten with every update)~~ We need a database, maybe Fauna db
* ~~Color code the different files available in a project on the project overview and in the download section~~ Probably we will only allow pkg since this is the only file that will be needed in the future