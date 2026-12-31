# WatchBridge Legacy (experimental)

Independent compatibility experiment for older watchOS devices. This repository contains only a patch and build automation, not the original WatchBridge source or any personal app or data.

Upstream: [AdminZachary/WatchBridge](https://github.com/AdminZachary/WatchBridge), v0.1.10 (commit `d628ef4150d7d006ba75ea63ec56293d788ef046`). Upstream and dependency licenses apply; see its license review before redistribution.

The patch reads the authenticated device's ProductVersion, reports Developer Mode as not applicable on watchOS 8, preserves the normal checks for newer versions, and improves diagnostic logging. It does not bypass signing, fabricate authorization, or alter the installation mechanism. Successful build does not demonstrate device compatibility.

The workflow uses a standard Intel macOS runner and produces a test build. No credentials, device IDs, personal applications, or pairing files should be uploaded. No affiliation with Apple or the upstream developers; do not submit generated changes upstream.

Patch contributions in this repository are offered under the MIT license to the extent applicable; existing upstream license notices remain in effect.
