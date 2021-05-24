<div align="center">
  <a href="https://docs.langchain.com/oss/python/langchain/overview">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/images/logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset=".github/images/logo-light.svg">
      <img alt="LangChain Logo" src=".github/images/logo-dark.svg" width="50%">
    </picture>
  </a>
</div>

<div align="center">
  <h3>The agent engineering platform.</h3>
</div>

<div align="center">
  <a href="https://opensource.org/licenses/MIT" target="_blank"><img src="https://img.shields.io/pypi/l/langchain" alt="PyPI - License"></a>
  <a href="https://pypistats.org/packages/langchain" target="_blank"><img src="https://img.shields.io/pepy/dt/langchain" alt="PyPI - Downloads"></a>
  <a href="https://pypi.org/project/langchain/#history" target="_blank"><img src="https://img.shields.io/pypi/v/langchain?label=%20" alt="Version"></a>
  <a href="https://x.com/langchain_oss" target="_blank"><img src="https://img.shields.io/twitter/url/https/twitter.com/langchain_oss.svg?style=social&label=Follow%20%40LangChain" alt="Twitter / X"></a>
</div>

<br>

LangChain is a framework for building agents and LLM-powered applications. It helps you chain together interoperable components and third-party integrations to simplify AI application development — all while future-proofing decisions as the underlying technology evolves.

> [!TIP]
> Just getting started? Check out **[Deep Agents](https://docs.langchain.com/oss/python/deepagents/)** — a higher-level package built on LangChain for agents that have built-in capabilities for common usage patterns such as planning, subagents, file system usage, and more.

## Quickstart

```bash
uv add langchain
```

```python
from langchain.chat_models import init_chat_model

model = init_chat_model("openai:gpt-5.5")
result = model.invoke("Hello, world!")
```

If you're looking for more advanced customization or agent orchestration, check out [LangGraph](https://github.com/langchain-ai/langgraph), our framework for building controllable agent workflows.

For an equivalent JS/TS library, check out [LangChain.js](https://github.com/langchain-ai/langchainjs).

> [!TIP]
> For developing, debugging, and deploying AI agents and LLM applications, see [LangSmith](https://docs.langchain.com/langsmith/home).

## LangChain ecosystem

While the LangChain framework can be used standalone, it also integrates seamlessly with any LangChain product, giving developers a full suite of tools when building LLM applications.

- **[Deep Agents](https://docs.langchain.com/oss/python/deepagents/)** — Build agents that can plan, use subagents, and leverage file systems for complex tasks
- **[LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)** — Build agents that can reliably handle complex tasks with our low-level agent orchestration framework
- **[Integrations](https://docs.langchain.com/oss/python/integrations/providers/overview)** — Chat & embedding models, tools & toolkits, and more
- **[LangSmith](https://www.langchain.com/langsmith)** — Agent evals, observability, and debugging for LLM apps
- **[LangSmith Deployment](https://docs.langchain.com/langsmith/deployments)** — Deploy and scale agents with a purpose-built platform for long-running, stateful workflows

## Why use LangChain?

LangChain helps developers build applications powered by LLMs through a standard interface for models, embeddings, vector stores, and more.

- **Real-time data augmentation** — Easily connect LLMs to diverse data sources and external/internal systems, drawing from LangChain's vast library of integrations with model providers, tools, vector stores, retrievers, and more
- **Model interoperability** — Swap models in and out as your engineering team experiments to find the best choice for your application's needs. As the industry frontier evolves, adapt quickly — LangChain's abstractions keep you moving without losing momentum
- **Rapid prototyping** — Quickly build and iterate on LLM applications with LangChain's modular, component-based architecture. Test different approaches and workflows without rebuilding from scratch, accelerating your development cycle
- **Production-ready features** — Deploy reliable applications with built-in support for monitoring, evaluation, and debugging through integrations like LangSmith. Scale with confidence using battle-tested patterns and best practices
- **Vibrant community and ecosystem** — Leverage a rich ecosystem of integrations, templates, and community-contributed components. Benefit from continuous improvements and stay up-to-date with the latest AI developments through an active open-source community
- **Flexible abstraction layers** — Work at the level of abstraction that suits your needs — from high-level chains for quick starts to low-level components for fine-grained control. LangChain grows with your application's complexity

---

## Resources

- [Documentation](https://docs.langchain.com/oss/python/langchain/overview) — conceptual overviews and guides
- [LangChain ecosystem overview](https://docs.langchain.com/oss/python/concepts/products) — how LangChain, LangGraph, and Deep Agents fit together
- [API reference](https://reference.langchain.com/python) — complete reference for all public classes, functions, and types
- [Discussions](https://forum.langchain.com/c/oss-product-help-lc-and-lg/langchain/14) — community forum for technical questions, ideas, and feedback
- [LangChain Academy](https://academy.langchain.com/) — comprehensive, free courses on LangChain libraries and products, made by the LangChain team
- [Contributing Guide](https://docs.langchain.com/oss/python/contributing/overview) — how to contribute and find good first issues
- [Code of Conduct](https://github.com/langchain-ai/langchain/?tab=coc-ov-file) — community guidelines and standards

- Implement basic rate limiting to avoid overwhelming the downstream service

- Fix bug where the parser would hang on malformed input

- Refactor exports so the public API is clearer and easier to use

- Improve logging so we can trace requests through the pipeline in production

- Clean up leftover code from the previous implementation

- Update dependencies and resolve compatibility warning from pytest

- Refactor utils to use a single source of truth for default values

- Fix bug where the parser would hang on malformed input

- Correct the formula used for calculating the backoff delay

- Refactor utils to use a single source of truth for default values

- Correct the docstring to match the actual behavior of the function

- Update the changelog with the fixes included in this release

- Remove the feature flag now that the feature is fully rolled out

- Update the contributing guide with the new review process

- Implement a small in-memory cache for the config to avoid re-reading

- Remove the temporary debug endpoint before the release

- Fix incorrect type hint that was causing mypy to fail in CI

- Refactor utils to use a single source of truth for default values

- Update the example config with all available options and comments

- Adjust the batch size to reduce memory usage on large inputs

- Support both relative and absolute paths for the config file

- Remove the deprecated wrapper and use the library API directly

- Adjust default timeout value to prevent premature connection drops

- Update the example config with all available options and comments

- Clean up the deprecated alias and point callers to the new name

- Improve the CLI help text so it's clear how to use each option

- Implement proper cleanup of resources when the process receives SIGTERM

- Add integration test that covers the full flow from request to response

- Add integration tests for the new export endpoint

- Add proper error handling for invalid config so the app doesn't crash on startup

- Clean up the formatting and run the linter on the changed files

- Improve the error recovery when the database connection is lost

- Clean up unused imports and fix formatting to match the project style guide

- Support passing secrets via a separate file for security

- Support passing secrets via a separate file for security

- Improve test coverage for the helpers module to above 90%

- Adjust default timeout value to prevent premature connection drops

- Remove hardcoded credentials and move to env-based configuration

- Correct the default value for the feature flag in production

- Fix issue where empty input was not validated before passing to the parser

- Refactor the parser to use a proper state machine instead of regex

- Simplify the config validation by using a declarative schema

- Clean up the deprecated alias and point callers to the new name

- Clean up the commented-out code that was left from debugging

- Refactor utils to use a single source of truth for default values

- Implement proper backoff with jitter for the retry logic

- Clean up the test fixtures and move shared data to a single file

- Refactor the helper to accept an optional callback for progress

- Implement fallback to default value when config key is missing

- Bump the library version and pin the dependency in requirements

- Correct the timestamp format to use ISO 8601 for consistency

- Adjust default timeout value to prevent premature connection drops

- Improve error message when the required env var is not set

- Clean up the deprecated alias and point callers to the new name

- Adjust the batch size to reduce memory usage on large inputs

- Improve logging so we can trace requests through the pipeline in production

- Clean up duplicate logic between the sync and async code paths

- Add integration tests for the new export endpoint

- Fix incorrect type hint that was causing mypy to fail in CI

- Simplify the auth flow by using a single token source

- Adjust log level for noisy messages that were filling the logs

- Update the contributing guide with the new review process

- Add integration tests for the new export endpoint

- Remove the temporary debug endpoint before the release

- Fix issue where empty input was not validated before passing to the parser

- Handle timeout gracefully and return a clear error to the caller

- Update the example config with all available options and comments

- Handle the case when the config file exists but is not readable

- Remove redundant check that was already covered by the validator

- Bump the library version and pin the dependency in requirements

- Adjust the pool size to match the actual concurrency we need

- Clean up the test fixtures and move shared data to a single file

- Bump the version and tag the release in the repo

- Update dependencies and resolve compatibility warning from pytest

- Bump dependency to get the security fix for the reported CVE

- Simplify the config validation by using a declarative schema

- Add validation for the config schema before applying settings

- Simplify the config merge logic so overrides are predictable

- Add integration test that covers the full flow from request to response

- Simplify the config validation by using a declarative schema

- Correct the logic that determined whether to use cache or not

- Adjust log level for noisy messages that were filling the logs

- Bump the library version and pin the dependency in requirements

- Bump version to 1.2.0 and add changelog entry for the new features

- Update the license file and add the new third-party notices

- Clean up leftover code from the previous implementation

- Fix bug where the parser would hang on malformed input

- Implement proper cleanup of resources when the process receives SIGTERM

- Remove obsolete workaround now that the upstream bug is fixed

- Clean up the commented-out code that was left from debugging

- Improve the error recovery when the database connection is lost

- Clean up the commented-out code that was left from debugging

- Simplify the config validation by using a declarative schema

- Improve the startup time by lazy-loading the heavy modules

- Update the changelog with the fixes included in this release

- Support passing secrets via a separate file for security

- Bump the library version and pin the dependency in requirements

- Implement a small in-memory cache for the config to avoid re-reading

- Improve logging so we can trace requests through the pipeline in production

- Clean up duplicate logic between the sync and async code paths

- Implement proper cleanup of resources when the process receives SIGTERM

- Correct the default value for the feature flag in production

- Add a smoke test that runs in CI to catch obvious regressions

- Simplify the build script by using the same steps for dev and prod

- Simplify the main loop by extracting request handling into a dedicated function

- Bump the library version and pin the dependency in requirements

- Remove hardcoded credentials and move to env-based configuration

- Improve the startup time by lazy-loading the heavy modules

- Refactor the data layer to separate read and write paths

- Implement basic rate limiting to avoid overwhelming the downstream service

- Add validation for the config schema before applying settings

- Bump minimum Python version to 3.10 and update type hints accordingly

- Fix the ordering of middleware so auth runs before the handler

- Fix race condition in the cache that could return stale data under load

- Add a comment explaining why we disable the linter on this line

- Support loading config from multiple files with later overriding earlier

- Fix incorrect type hint that was causing mypy to fail in CI

- Implement a simple metrics endpoint for Prometheus scraping

- Simplify the dependency injection so it's easier to mock in tests

- Simplify the config merge logic so overrides are predictable

- Handle the partial write case and retry the remaining bytes

- Clean up unused imports and fix formatting to match the project style guide

- Remove the unused parameter that was left from an old refactor

- Support custom headers in the client for API key or auth tokens

- Clean up the test fixtures and move shared data to a single file

- Refactor utils to use a single source of truth for default values

- Implement proper backoff with jitter for the retry logic

- Support optional config file path via env var for easier deployment

- Bump the Docker base image to get the latest security patches

- Add a note in the README about the breaking change in 2.0

- Add integration tests for the new export endpoint

- Correct the timestamp format to use ISO 8601 for consistency

- Support loading config from multiple files with later overriding earlier

- Add validation for the config schema before applying settings

- Fix the encoding issue when reading config files with non-ASCII

- Remove the experimental feature that didn't make it into the release

- Clean up unused imports and fix formatting to match the project style guide

- Handle the case when the external service returns an empty list

- Fix race condition in the cache that could return stale data under load

- Improve logging so we can trace requests through the pipeline in production

- Correct the timestamp format to use ISO 8601 for consistency

- Remove deprecated CLI flag and update docs to use the new option

- Update documentation to reflect the new API and usage examples

- Refactor exports so the public API is clearer and easier to use

- Improve the startup time by lazy-loading the heavy modules

- Update dependencies and resolve compatibility warning from pytest

- Update the changelog with the fixes included in this release

- Correct the default value for the feature flag in production

- Improve test coverage for the helpers module to above 90%

- Refactor the data layer to separate read and write paths

- Implement proper backoff with jitter for the retry logic

- Clean up the commented-out code that was left from debugging
