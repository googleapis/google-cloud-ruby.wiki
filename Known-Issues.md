# Kokoro Build Failures
## Deterministic Failures
* None for PR's and merges

## Intermittent Failures
### ALL
* [any](https://source.cloud.google.com/results/invocations/c1ec3705-b18e-4016-aa57-4b5de7267a0a/targets/cloud-devrel%2Fclient-libraries%2Fgoogle-cloud-ruby%2Fpresubmit%2Flinux%2Fvision/log) - "Cannot check out non-mergeable pull request as if merged." If this issue comes up within a PR, add the label "kokoro:force-run" to try again.
### Linux/Windows
* [any](https://source.cloud.google.com/results/invocations/7b7c11c8-6471-4224-9f53-27690ecb2565/targets/cloud-devrel%2Fclient-libraries%2Fgoogle-cloud-ruby%2Fpresubmit%2Flinux%2Fstackdriver/log) - "Failed to pull docker image." If this issue comes up within a PR, add the label "kokoro:force-run" to try again.
### OSx
* OSx builds currently have to install ruby versions at run. They may take a while and can build up a backlog.