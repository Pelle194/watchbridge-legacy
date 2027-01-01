# WatchBridge Legacy (experimental)

Independent compatibility experiment for older watchOS devices. This repository contains only a patch and build automation, not the original WatchBridge source or any personal app or data.

Upstream: [AdminZachary/WatchBridge](https://github.com/AdminZachary/WatchBridge), v0.1.10 (commit `d628ef4150d7d006ba75ea63ec56293d788ef046`). Upstream and dependency licenses apply; see its license review before redistribution.

The patch reads the authenticated device's ProductVersion, reports Developer Mode as not applicable on watchOS 8, preserves the normal checks for newer versions, and improves diagnostic logging. It does not bypass signing, fabricate authorization, or alter the installation mechanism. Successful build does not demonstrate device compatibility.

The workflow uses a standard Intel macOS runner and produces a test build. No credentials, device IDs, personal applications, or pairing files should be uploaded. No affiliation with Apple or the upstream developers; do not submit generated changes upstream.

Patch contributions in this repository are offered under the MIT license to the extent applicable; existing upstream license notices remain in effect.

## Legacy 0.2 (experimental)

The original compatibility patch remains unchanged. Apply `watchbridge-auth-0.2.patch` after it. This tests whether identifying the interactive password exchange consistently with the actual WatchBridge app name and bundle identifier addresses Apple error -20970. It is inspired by the public investigation in [upstream PR #37](https://github.com/AdminZachary/WatchBridge/pull/37), but is deliberately limited to the two interactive request headers and matching client-provided app name. v0.1.10 already integrated portions of that PR; this is a separate, unverified experiment. Other upstream request metadata, SRP server-proof checks, 2FA, signing, provisioning and install behavior remain unchanged; no identity rotation or additional retries are introduced. A synthetic regression test checks the app metadata without making account requests.

The build is not proof of successful sign-in on a real Apple Account or of watchOS installation. Do not retry repeatedly, disable account security, or upload logs containing secrets. No Apple accounts are used by CI. The artifacts expire after 7 days and are for local testing, not public release.

## Legacy 0.3 (experimental)

Replaces the failed 0.2 authentication experiment in the build (retained for history). Applies the three shared HTTP metadata changes from [isideload commit be83b0a](https://github.com/nab138/isideload/commit/be83b0a4c0cc904b95d255b6bbe7b6cd0f5e5e08), released with [iLoader v2.4.9](https://github.com/nab138/iloader/releases/tag/v2.4.9) on 2027-01-01 as a patch for -20970. The fixed library identifier and existing static compatibility metadata follow upstream, with no identity rotation or additional retry behavior. The CPD is unchanged, as in upstream 1.0.4. This is a narrow backport, not an upgrade of the entire dependency. Offline tests assert the new metadata and preserve the original error-handling checks. Apple authentication, signing and installation are not verified; no Apple account is required or used by CI. Do not retry repeatedly or disable 2FA/keychain.
