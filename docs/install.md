# Install

This fork is installed from GitHub or from a local checkout. It keeps the upstream package name and plugin configuration for compatibility, but the GitHub Release workflow does not publish to npm.

## GitHub install

```sh
dsh plugin --profile web add github:alienip2023/dsh-llm-fallbacks
```

Git installation builds the package with its `prepare` script. The target machine therefore needs Node.js 22 or newer and pnpm 10 or newer. If pnpm blocks the build script, allow `dsh-llm-fallbacks` in the profile's `onlyBuiltDependencies` setting and retry.

## Local development install

```sh
pnpm install
pnpm build
dsh plugin --profile web add .
```

The plugin is mount-only: it inserts its bundle row and client injection without modifying the dsh source tree. Restart the target profile after installation.

## Bundle order

Keep `dsh-llm-fallbacks` after `@deepseek-ai/dsh-base`, which provides `llm-retry`. The chain walk runs inside the selected virtual route; retryable failures are backed off by llm-retry before their terminal failure reaches the fallback decision.
