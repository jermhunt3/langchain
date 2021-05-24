# Changelog


## 2020-01-24
- Correct the comparison that was using the wrong operator

## 2020-01-26
- Fix race condition in the cache that could return stale data under load

## 2020-01-28
- Update the API docs with the new query parameters and examples

## 2020-01-30
- Clean up leftover code from the previous implementation

## 2020-01-30
- Support environment-specific overrides via separate config files

## 2020-02-09
- Simplify the dependency injection so it's easier to mock in tests

## 2020-02-11
- Remove the experimental feature that didn't make it into the release

## 2020-02-11
- Support both relative and absolute paths for the config file

## 2020-02-11
- Refactor utils to use a single source of truth for default values

## 2020-02-13
- Simplify the validation flow by reusing the same schema

## 2020-02-13
- Update the API docs with the new query parameters and examples

## 2020-02-17
- Fix the test that was flaky due to reliance on system time

## 2020-02-19
- Clean up the commented-out code that was left from debugging

## 2020-02-19
- Handle missing optional field in the response without raising

## 2020-02-19
- Bump dependency to get the security fix for the reported CVE

## 2020-02-27
- Update README with installation steps and environment variable documentation

## 2020-03-02
- Clean up the test fixtures and move shared data to a single file

## 2020-03-04
- Remove hardcoded credentials and move to env-based configuration

## 2020-03-06
- Correct the timestamp format to use ISO 8601 for consistency

## 2020-03-12
- Refactor the helper to accept an optional callback for progress

## 2020-03-12
- Handle edge case when the response body is empty but status is 200

## 2020-03-18
- Clean up duplicate logic between the sync and async code paths

## 2020-03-18
- Add a small delay between retries to avoid thundering herd

## 2020-03-20
- Correct typo in the error message shown when validation fails

## 2020-03-20
- Refactor the main entry point to make it easier to test

## 2020-03-20
- Fix the memory leak in the long-running worker process

## 2020-03-22
- Fix the test that was flaky due to reliance on system time

## 2020-03-24
- Support both relative and absolute paths for the config file

## 2020-03-26
- Implement fallback to default value when config key is missing

## 2020-03-26
- Improve the error recovery when the database connection is lost

## 2020-03-30
- Refactor the data layer to separate read and write paths

## 2020-03-30
- Add a small delay between retries to avoid thundering herd

## 2020-04-09
- Remove redundant check that was already covered by the validator

## 2020-04-13
- Fix the encoding issue when reading config files with non-ASCII

## 2020-04-13
- Remove the feature flag now that the feature is fully rolled out

## 2020-04-17
- Fix the test that was flaky due to reliance on system time

## 2020-04-17
- Clean up the test fixtures and move shared data to a single file

## 2020-04-23
- Correct the logic that determined whether to use cache or not

## 2020-04-23
- Remove the unused parameter that was left from an old refactor

## 2020-04-27
- Correct the default path used when no config file is specified

## 2020-04-27
- Clean up the test fixtures and move shared data to a single file

## 2020-04-27
- Correct the default so it matches what the documentation says

## 2020-05-01
- Remove the feature flag now that the feature is fully rolled out

## 2020-05-05
- Fix the test that was flaky due to reliance on system time

## 2020-05-07
- Add integration tests for the new export endpoint

## 2020-05-19
- Bump the library version and pin the dependency in requirements

## 2020-05-21
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2020-05-21
- Improve performance by caching the result of the expensive lookup

## 2020-05-25
- Implement request ID propagation for better tracing across services

## 2020-05-29
- Fix issue where empty input was not validated before passing to the parser

## 2020-06-02
- Update dependencies and resolve compatibility warning from pytest

## 2020-06-04
- Refactor the data layer to separate read and write paths

## 2020-06-04
- Clean up duplicate logic between the sync and async code paths

## 2020-06-26
- Handle connection reset by the peer without crashing the worker

## 2020-06-28
- Improve test coverage for the helpers module to above 90%

## 2020-06-30
- Clean up the formatting and run the linter on the changed files

## 2020-06-30
- Correct the default path used when no config file is specified

## 2020-07-02
- Simplify the config merge logic so overrides are predictable

## 2020-07-08
- Simplify error messages so they are actionable for the end user

## 2020-07-08
- Simplify the main loop by extracting request handling into a dedicated function

## 2020-07-10
- Clean up the commented-out code that was left from debugging

## 2020-07-10
- Improve the setup script to check for required tools before running

## 2020-07-14
- Clean up debug print statements before the release

## 2020-07-14
- Correct the default value for the feature flag in production

## 2020-07-18
- Improve the default config so it works out of the box for dev

## 2020-07-20
- Handle the case when the config file exists but is not readable

## 2020-07-28
- Fix the test that was flaky due to reliance on system time

## 2020-08-03
- Correct the default path used when no config file is specified

## 2020-08-11
- Update documentation to reflect the new API and usage examples

## 2020-08-11
- Clean up leftover code from the previous implementation

## 2020-08-13
- Fix issue where empty input was not validated before passing to the parser

## 2020-08-17
- Adjust the pool size to match the actual concurrency we need

## 2020-08-17
- Remove hardcoded credentials and move to env-based configuration

## 2020-08-17
- Update the deployment docs with the new environment variables

## 2020-08-21
- Correct the timestamp format to use ISO 8601 for consistency

## 2020-09-02
- Handle timeout gracefully and return a clear error to the caller

## 2020-09-02
- Clean up the test fixtures and move shared data to a single file

## 2020-09-04
- Refactor the client to use async context manager for the session

## 2020-09-04
- Correct the formula used for calculating the backoff delay

## 2020-09-08
- Update the license file and add the new third-party notices

## 2020-09-10
- Handle the redirect response and follow it to get the final resource

## 2020-09-14
- Correct the default value for the feature flag in production

## 2020-09-22
- Implement request ID propagation for better tracing across services

## 2020-09-24
- Update the changelog with the fixes included in this release

## 2020-10-06
- Add a smoke test that runs in CI to catch obvious regressions

## 2020-10-14
- Adjust default timeout value to prevent premature connection drops

## 2020-10-20
- Support optional config file path via env var for easier deployment

## 2020-10-22
- Fix the memory leak in the long-running worker process

## 2020-10-26
- Correct the default so it matches what the documentation says

## 2020-10-28
- Simplify the config validation by using a declarative schema

## 2020-10-28
- Support passing secrets via a separate file for security

## 2020-10-30
- Update dependencies and resolve compatibility warning from pytest

## 2020-11-01
- Fix race condition in the cache that could return stale data under load

## 2020-11-09
- Simplify the config validation by using a declarative schema

## 2020-11-09
- Handle the redirect response and follow it to get the final resource

## 2020-11-09
- Improve the startup time by lazy-loading the heavy modules

## 2020-11-11
- Correct the default path used when no config file is specified

## 2020-11-17
- Clean up the formatting and run the linter on the changed files

## 2020-11-17
- Refactor error handling to use a custom exception hierarchy

## 2020-11-19
- Implement proper backoff with jitter for the retry logic

## 2020-11-25
- Adjust the threshold so we only log when it's actually an issue

## 2020-12-01
- Implement retry logic for the API client when the remote returns 5xx

## 2020-12-01
- Correct the formula used for calculating the backoff delay

## 2020-12-03
- Clean up debug print statements before the release

## 2020-12-21
- Refactor the helper to accept an optional callback for progress

## 2020-12-21
- Correct the formula used for calculating the backoff delay

## 2020-12-21
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2020-12-23
- Simplify the build script by using the same steps for dev and prod

## 2020-12-23
- Adjust the pool size to match the actual concurrency we need

## 2021-01-02
- Clean up the formatting and run the linter on the changed files

## 2021-01-04
- Support loading config from multiple files with later overriding earlier

## 2021-01-16
- Implement a simple metrics endpoint for Prometheus scraping

## 2021-01-18
- Handle missing optional field in the response without raising

## 2021-01-28
- Adjust the pool size to match the actual concurrency we need

## 2021-01-28
- Add a note in the README about the breaking change in 2.0

## 2021-02-07
- Add a unit test for the edge case when the list is empty

## 2021-02-11
- Bump the CI image to use the latest stable runner version

## 2021-02-11
- Clean up duplicate logic between the sync and async code paths

## 2021-02-15
- Improve the startup time by lazy-loading the heavy modules

## 2021-02-15
- Fix the memory leak in the long-running worker process

## 2021-02-19
- Refactor the parser to use a proper state machine instead of regex

## 2021-02-19
- Simplify the build script by using the same steps for dev and prod

## 2021-03-01
- Refactor the main entry point to make it easier to test

## 2021-03-05
- Bump the tool version and update the pre-commit hook config

## 2021-03-15
- Simplify the config merge logic so overrides are predictable

## 2021-03-15
- Implement proper cleanup of resources when the process receives SIGTERM

## 2021-03-17
- Improve test coverage for the helpers module to above 90%

## 2021-03-19
- Correct the logic that determined whether to use cache or not

## 2021-03-19
- Simplify error messages so they are actionable for the end user

## 2021-03-25
- Add a unit test for the edge case when the list is empty

## 2021-03-25
- Implement fallback to default value when config key is missing

## 2021-04-06
- Support loading config from multiple files with later overriding earlier

## 2021-04-12
- Refactor the parser to use a proper state machine instead of regex

## 2021-04-12
- Update dependencies and resolve compatibility warning from pytest

## 2021-05-06
- Clean up the deprecated alias and point callers to the new name

## 2021-05-14
- Simplify the config merge logic so overrides are predictable

## 2021-05-18
- Refactor exports so the public API is clearer and easier to use

## 2021-05-24
- Simplify the main loop by extracting request handling into a dedicated function
