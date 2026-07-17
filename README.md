# Reproduction for oxc-vscode issue 196

The oxc vscode extenstion does not resolve nested configs correctly (previously reported [here](https://github.com/oxc-project/oxc-vscode/issues/196)
). This repo provides a minimal reproduction of the issue.

## repo setup
This repo provides a monorepo setup with two typescript packages.
An oxlint config exists on the root with rule `no-debugger` enabled, and another config in package-a that disables the rule again (no `extends` used in package-a oxlint config).

My expectation is that for linting `packages/package-a/src/index.ts` the oxlint config at `packages/package-a/oxlint.config.ts` is used, as described [here](https://oxc.rs/docs/guide/usage/linter/nested-config.html).
When running oxlint through the cli (`pnpm lint`) this is the case -> no error is reported.

I've configured vscode with `"oxc.configPath": "oxlint.config.ts"` (commited to the repo at `.vscode/settings.json`)

## the bug
when using the oxc vscode extension an error is reported:
<img width="852" height="242" alt="image" src="https://github.com/user-attachments/assets/817f4075-2f09-4df2-a05d-023539500227" />

I've investigated a bit to narrow down the problem:

1) changing the config format to .oxlintrc.json -> does not resolve the problem. vscode still reports the error, cli works as expected. see branch `with-json-config` <img width="937" height="366" alt="image" src="https://github.com/user-attachments/assets/ad6ce459-7da1-4606-926a-6d52e01b0e5d" />
2) removing the vscode configPath setting while keeping the `.oxlintrc.json` format resolves the problem - no error is reported, and i've verified that changes to the nested config are picked up in `package-a`. see branch `json-config-no-configPath`
3) removing the vscode configPath setting while using `oxlint.config.ts` format also resolves the problem - no error is reported, and i've verified that changes to the nested config are picked up in `package-a`. see branch `ts-config-without-configPath`

-> From my investigation I would conclude that setting an explicit configPath is the problem.
looking at the oxc-vscode [readme](https://github.com/oxc-project/oxc-vscode#workspace-configuration) confirms this: `Keep it empty to enable nested configuration.`


