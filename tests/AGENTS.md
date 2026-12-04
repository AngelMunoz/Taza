# Testing Taza

Main directive: test use cases, end to end. A test proves that the parts work together for one user goal. Tests in this repo are integration tests (E2E). A unit test is the exception: write one only when a case warrants it, and never as a substitute for an integration test.

When you create a test project, add its run command to this file.

## Philosophy

1. **Assert behavior, not plumbing.** Drive one use case from its entry point to its visible outcome, with the real components wired together. Assert on the outcome. Never assert on internals, spies, or call counts of internals. A test that passes while the parts fail together is a defect in the test.
2. **Regression tests prove both directions.** A regression test for a bug must fail before the fix and pass after it.
3. **Fakes sit at the outer boundary only.** Fake the outside world (mail servers, clock, disk) so the test is deterministic. Do not fake components inside the use case: they run real, wired as in the app. Each fake returns exactly the canned value. No test reaches a real network, disk, or process.
4. **The API is never shaped for tests.** Tests implement the same interfaces the production code implements. Domain code gains nothing for testability.
5. **Everything async.** Tests use the same `cancellableTask` and `async` forms as the code under test. No `.Result`, no `Async.RunSynchronously`, no `Thread.Sleep` in waits.
6. **Controls live on the UI thread.** A test that touches a control does so on the UI thread, through the harness the `goo-fsharp` skill describes. Only the outermost call dispatches.
7. **No artificial sleeps or waits.** A test does not sleep or wait to give the code time. It waits on a real signal: a result, an event, or a state change. Sleeps make tests brittle and slow for no gain.
8. **Images stay out of the repository.** Never commit an image a test produces. An agent may use a produced image to validate its own change. To show a workflow to a human, attach the image to the PR description with `gh --attach`.
