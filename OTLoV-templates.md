## Template naming

Template is named by log type and vendor (if mono-vendor).

After the template name a **number in square brackets** is included. This number denotes amount of details / completeness of the template. Approximate meaning:

Level | Stars | Explanation
------|-------|---------------
`1`   | ⭐    | template was just started. A stub / alpha. Shouldn't be used in production.
`2`   | ⭐⭐ | template had a few touches already. Beta.
`3`   | ⭐⭐⭐ | template is more or less ready for usage. Most of details should be there.
`4`   | ⭐⭐⭐⭐ | template is mostly complete.
`5`   | ⭐⭐⭐⭐⭐ | template is considered complete (actively used and no significant changes for prolonged time). Unlikely to be ever assigned.

Please note that logs are ever always being changed by developers and new software / firmware releases. It could never actually be 100% complete. There could always be new sections, new statuses, new values, even completely new pieces of information. Remember, that OTLoV is there to help you, NOT to replace you. Use your good judgement.

## Current templates

Log                  | Level   | Vendor / equipment / software | Collected by
---------------------|---------|------------------------------|-------------------------------------
Brocade supportsave  | ⭐     | Brocade FC SAN switches      | `supportsave`
Cisco show tech      | ⭐⭐   | Cisco switches               | `show tech-support details`
ddump                | ⭐⭐   | Seagate enclosures           | GEM CLI `ddump`
EMC spcollect        | ⭐⭐   | EMC storages                 | `spcollect` - unpack `*_sus*` archives
EMC Service data     | ⭐     | EMC storages                  | Multiple ways to collect. One of them - `svc_dc`. Unpack individual SP archives into separate folders.
Fortinet             | ⭐⭐   | Fortinet switches            |
HPE 3par eventlog    | ⭐     | HPE 3Par storage             | Insplore
HPE ACU / ADU report | ⭐⭐⭐ | HPE SmartArrays / enclosures | `acureport` or `adureport`
HPE EVA config       | ⭐⭐   | HPE EVA storage (legacy)     | get_config SSSU script
HPE GSP              | ⭐     | HPE legacy BCS servers with GSP | HPE GSP logs collection instructions. Logs in keyword mode.
HPE MP               | ⭐     | HPE BCS servers with MP       | HPE MP logs collection instructions. Logs in keyword mode.
HPE Nickel           | ⭐⭐⭐⭐ | HPE servers running HP-UX OS | IBM nickel script or old HP nickel script
HPE OA               | ⭐⭐⭐ | HPE blade servers            | Onboard Administrator show all script
Lenovo DE            | ⭐⭐   | Lenovo DE storages           |
Netapp FAS           | ⭐      | Netapp FAS storages          |
Riverbed Sysdump     | ⭐⭐   | Riverbed appliances          | System dump
Store.logs (TXT)     | ⭐⭐⭐ | Multiple vendors' storages (legacy) | standard logs collection
Store.logs v1 (XML)  | ⭐⭐⭐⭐ | DotHill, HPE MSAs, Dell PowerVault ME, Lenovo DS and other storages | standard logs collection
Store.logs v2 (XML)  | ⭐⭐⭐ | Seagate, HPE MSA, Dell PowerVault ME, Lenovo DS and other storages | standard logs collection

> NOTE: Templates can never actually be completed. Insights from knowledgeable people are always required. If you are ready to share your knowledge to improve templates, or if you want some tuning here and there - please contact me or rise an issue at the repo.

> NOTE: You can contribute directly to the base package with your consent that it will be merged into the package.
