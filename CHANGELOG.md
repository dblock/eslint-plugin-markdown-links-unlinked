# Changelog

## 0.1.1 (Next)

- [#13](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/13): Listed the packed archive with `tar` instead of parsing `npm pack --json`, so the packed-consumer test passes under any npm without a separate npm 12 CI job - [@dblock](https://github.com/dblock).
- [#14](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/14): Upgrade `eslint-plugin-markdown-preferences` to 0.44.0 and drop its `@eslint/markdown` override - [@dblock](https://github.com/dblock).
- [#15](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/15): Upgrade `eslint-plugin-prose-spellcheck` to 0.2.0 and `eslint-plugin-markdown-preferences-paragraph` to 0.3.0 and drop their `@eslint/markdown` overrides - [@dblock](https://github.com/dblock).
- [#19](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/19): Pin GitHub Actions to commit SHAs, and have Dependabot update npm-package-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
- Your contribution here.

## 0.1.0 (2026/11/26)

- [#2](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/2): Added the `no-unlinked-pages` rule - [@dblock](https://github.com/dblock).
- [#5](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/5): Added an original editable lonely-page logo, 160-pixel README placement, artwork maintenance guidance, and a packaged-asset check - [@dblock](https://github.com/dblock).
- [#6](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/6): Added benchmarks for graph building, sweeps, live updates, reachability, and full ESLint runs, with a quick profile in CI - [@dblock](https://github.com/dblock).
- [#7](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/7): Improved performance by not parsing linted pages again when their text is unchanged and by caching resolved link targets, roughly halving the rule's overhead - [@dblock](https://github.com/dblock).
- [#9](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/9): Canceled superseded pull request CI runs - [@dblock](https://github.com/dblock).
- [#10](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/10): Simplified the README for users, with a clearer `allow` and `ignore` distinction, a Limitations list, and installation ready for the 0.1.0 release, and made the contributor documentation easier to scan - [@dblock](https://github.com/dblock).
- [#11](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/11): Added release automation with npm-package-release 0.4.0 and npm Trusted Publishing, including name reservation with `npr bootstrap` and a simulated release test - [@dblock](https://github.com/dblock).
- [#12](https://github.com/dblock/eslint-plugin-markdown-links-unlinked/pull/12): Fixed the packed-consumer test under npm 12, which the release workflow uses, and validated the package with npm 12 in CI - [@dblock](https://github.com/dblock).
