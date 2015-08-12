## Nomenclature

During a bulk import, the system uses the NSL find-concepts service. This returns the _instanceId_ of the _first citation in the nomenclature block_.

When viewing/editing a profile, the system uses the NSL apni-concepts service. This returns all of the references (concepts), each with a list of citations. We need to store the _instanceId_ of the _first citation of the selected concept_, NOT the reference id.

This is due to performance issues during the bulk import: apni-concepts does a lot of work, and running the bulk import with several threads across 10-20,000 records put too much load on the NSL servers.

The following [sequence diagram](https://raw.githubusercontent.com/AtlasOfLivingAustralia/profile-hub/master/doco/nomenclature_view.jpg) outlines the basic flow for identifying a nomenclature concept.

![](https://raw.githubusercontent.com/AtlasOfLivingAustralia/profile-hub/master/doco/nomenclature_view.jpg)