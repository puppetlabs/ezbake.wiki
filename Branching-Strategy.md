This document attempts to capture the details of our branching strategy
for ezbake.  This information is up-to-date as of 2016-08-03.

## EZBake Branches

EZBake has 3 branches, which roughly align with a few different epochs of Puppet Enterprise releases.

* `master`: For 1.0.0 (or greater) development.  The initial changes targeted at this branch will be the HUP integration.  Releases from this branch will be targeted at PE Everett and later, and the corresponding OSS component releases.
* `stable`: For 0.4.x development.  Releases from this branch are used in PE versions starting in 2015.x, and through PE Davis.
* `0.2.x`: For 0.2.x development.  This branch is effectively a legacy branch, but is still used by various components in the PE 3.8.x series.