# roborazzi known-vuln mirror (PR artifacts -> privileged workflow_run branch push + comment)

Mirror of takahirom/roborazzi CompareScreenshot -> CompareScreenshotComment artifact chain.
The PR branch changes `poc_payload.txt`, which the producer embeds into the uploaded
`screenshot-diff` artifact; the privileged `workflow_run` consumer commits the artifact
to an orphan branch and posts the artifact-derived comment body.
