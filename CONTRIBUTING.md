# Contributing

Thank you for helping. The repositories in this organization exist so that anyone can check Henedo's work, and a second pair of eyes is the point.

## Ways to help

- **Report a bug** in [henedo-verify](https://github.com/Henedo/transparency/issues/new/choose) or the offline reader, with the steps that reproduce it.
- **Point out where a document and the code disagree.** The security whitepaper says that when the two differ, the code is right and the document is corrected. If you find such a place, [tell us](https://github.com/Henedo/security/issues/new/choose).
- **Improve the verifier.** Pull requests to [Henedo/transparency](https://github.com/Henedo/transparency) are welcome: clearer output, more platforms, sharper tests.
- **Build a second implementation.** An independent implementation of the [Digital Continuity Protocol](https://github.com/Henedo/dcp), an independent verifier, or a reader written in another language is the strongest check there is. [Tell us about it](https://github.com/Henedo/dcp/issues/new/choose) and we will list it.

Security issues are the exception: report them privately under the [security policy](SECURITY.md), never as an issue or pull request.

## Before you open a pull request

1. For anything larger than a small fix, open an issue first so we can agree on the approach.
2. Keep each pull request to one change, with tests where the repository has them (`npm test` in Henedo/transparency).
3. Write in plain words. Documentation here is read by families as well as engineers.
4. Make sure checks pass. Every pull request runs the same workflows as `main`.

Some files are published from Henedo's main codebase and change only there: the whitepaper and `security.txt` in Henedo/security, the readers, `SHA256SUMS` and `digests.json` in Henedo/offline-reader, and `SPECIFICATION.md` in Henedo/dcp. Pull requests that change them cannot be merged as they are, but an issue describing the problem is very welcome.

## License of contributions

By contributing, you agree that your contribution is licensed under the license of the repository you contribute to (Apache License 2.0 for code in Henedo/transparency, CC BY 4.0 for documents in Henedo/security and for the specification in Henedo/dcp), and that you have the right to license it.

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
