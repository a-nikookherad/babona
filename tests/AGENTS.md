# Testing Instructions

- Read repository and application instructions first.
- Inspect `phpunit.xml` before running tests. At the time of writing, only the `production` suite under `app/Services/Production` is enabled; the conventional Unit and Feature suites are commented out.
- The configured test database name is `babona`. Verify the active environment and database isolation before running any command that can write, migrate, or reset data. Never assume it is disposable.
- Prefer focused tests around the changed behavior, then run broader relevant suites.
- Test authorization failures, validation boundaries, missing resources, state transitions, and error paths—not only happy paths.
- Do not delete, skip, weaken, or rewrite assertions merely to obtain a green run. Report environmental blockers and unexecuted tests honestly.
- Keep test fixtures deterministic and free of real personal or payment data.
