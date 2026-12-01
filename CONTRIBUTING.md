# Contributing

Thanks for your interest in improving the QUADAS Multi-Framework Risk of Bias Evaluator. Contributions in English or Spanish are welcome.

## Reporting bugs

Open an [issue](../../issues/new?template=bug_report.md) and include:

- What you did, what you expected and what happened.
- Framework used (QUADAS-2, QUADAS-3 or Custom).
- Browser and operating system.
- If possible, a small CSV that reproduces the problem. **Do not upload confidential or unpublished review data.**

## Suggesting features

Open a [feature request](../../issues/new?template=feature_request.md). If the suggestion changes how a judgment is calculated, please cite the section of the QUADAS guidance that supports it.

## Pull requests

1. Fork the repository and create a branch: `git checkout -b fix/short-description`.
2. Keep the app as a single self-contained `index.html` with no build step, unless discussed first in an issue.
3. Keep the interface text in English.
4. Test your change in at least two browsers (e.g. Chrome and Firefox) and with all three frameworks if it affects scoring, charts or exports.
5. Add a line to `CHANGELOG.md` under **Unreleased**.
6. Open the pull request describing what changed and why.

## Changes to scoring rules

The risk of bias calculations follow the published QUADAS guidance. Pull requests that change these rules need a clear reference to the original publication and will be reviewed by the maintainers before merging.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
