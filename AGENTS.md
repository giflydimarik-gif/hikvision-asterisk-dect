# Project verification

Before changing behavior, list the requested outcomes and an observable acceptance condition for each. Reproduce a bug on the original revision when practical. Work in an isolated checkout with synthetic configuration and run the relevant existing tests on the final commit. For a delegated task, pass along the revision, scope, criteria and test environment. Independently repeat the decisive check or inspect the CI run for that commit.

For indoor notifications, use the offline tests in `.github/workflows/indoor-notifications.yml`. For telephony changes, distinguish SIP registration, call signalling and two-way audio. Record which of these have been observed. Use fixtures for physical actions. Keep deployment, publication and live-device control within the explicit task scope.

In the project handoff or pull request, record each expected and actual result, the exact revision, evidence, outstanding requirements and rollback. A blocked check stays open. For documentation, check the changed instructions and links.
