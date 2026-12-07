# buildpulse/upload-artifact

Upload a build artifact to BuildPulse storage instead of GitHub's. A drop-in for
`actions/upload-artifact` on [BuildPulse runners](https://buildpulse.io/runners):
no GitHub artifact storage quota, stored in the same AWS region as the runner.

```yaml
- uses: buildpulse/upload-artifact@v1
  with:
    name: dist
    path: dist/
    retention-days: 7
```

Download it in a later job with [`buildpulse/download-artifact@v1`](https://github.com/buildpulse/download-artifact).

Inputs: `name`, `path`, `if-no-files-found`, `retention-days` (1 to 90), `compression-level`,
`overwrite`, `include-hidden-files`. Outputs: `artifact-id`, `artifact-url`, `artifact-digest`.
They behave like GitHub's v4 action.

Runs on BuildPulse runners only; a job on a GitHub-hosted runner gets a clear error.
Members of your organization see the artifacts in BuildPulse under Runners > Artifacts.

Docs: https://buildpulse.io/docs/runners/artifacts. Code: [buildpulse/artifact](https://github.com/buildpulse/artifact).
