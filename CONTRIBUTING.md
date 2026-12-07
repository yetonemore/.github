# Contributing to Yet One More

Thanks for helping make focused tools better. These are organization-wide defaults; the target repository's own contribution guide, development commands, and review requirements take precedence.

## Start small

Our public projects are **Developer Previews**. Interfaces and behavior may change, and a proposed feature or pull request is not a release commitment. Read the repository's README, license, setup instructions, and existing issues before starting. Discuss substantial changes in that repository first. Bug reproductions, documentation, tests, and accessibility improvements are welcome alongside code.

## Issues

- File ordinary bugs in the affected project's tracker. Include the version or commit, relevant environment, minimal reproduction, expected result, and actual result.
- For features, explain the user problem, intended outcome, alternatives, and impact on privacy, permissions, and compatibility.
- Use fictional or sanitized fixtures. Remove tokens, personal information, private addresses, and customer material from logs and screenshots.
- **Do not report vulnerabilities publicly.** Email [dev@yetonemore.com](mailto:dev@yetonemore.com) and follow the [security policy](https://github.com/yetonemore/.github/blob/HEAD/SECURITY.md).

## Pull requests

1. Work in a branch or fork of the target project. Keep the patch focused; avoid unrelated formatting, dependency changes, or generated output.
2. Follow the project's existing conventions. Add or update tests for changed behavior and documentation for user-facing changes.
3. Run the checks documented by that repository. List the exact checks and results in the pull request; disclose skipped checks and environment limitations. For UI changes, exercise the feature in a browser and include sanitized screenshots where useful.
4. Explain the problem, approach, related issue, and any compatibility or security implications. Do not commit secrets, private data, dependency caches, or local environment files.
5. Review all submitted code, including generated or AI-assisted code. You are responsible for its correctness, provenance, license compatibility, and test evidence. Preserve meaningful human approval and least-privilege boundaries.

Maintainers may request changes or decline work that does not fit the project. There is no guaranteed review timeline. Participate respectfully under our [code of conduct](https://github.com/yetonemore/.github/blob/HEAD/CODE_OF_CONDUCT.md).

## Licenses and brand marks

- **yom-remote** and **yom-conference** use **Apache-2.0**.
- **yom-sheep** uses **GPL-2.0-or-later**.
- Other projects may differ. The target repository's `LICENSE` and applicable file notices are authoritative; there is no organization-wide default code license.

By submitting a contribution, you offer it under the applicable license of the target project and confirm that you have the right to do so. Preserve existing copyright and license notices, identify third-party material and its license, and do not copy incompatible code between repositories.

Yet One More names and logos are brand marks, separate from open-source code licenses. See [trademark guidance](https://github.com/yetonemore/.github/blob/HEAD/TRADEMARKS.md). For general questions, contact [hello@yetonemore.com](mailto:hello@yetonemore.com).
