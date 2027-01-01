# Markanto specification

Markanto is Markdown for documents that people, apps and AI read and write.
Every CommonMark or GitHub Markdown document is already Markanto and keeps its
meaning, apart from a few named exceptions. Markanto adds what a structured
text needs: ids, containers, definition lists, attributions, maths, sub- and
superscript, metadata and media blocks. A reader gives a typed tree, not HTML,
and a writer gives each tree in one canonical form, which strict mode checks.
This repository holds its normative specification, [`spec.md`](spec.md).

## Versions

Every released version is a tag. A tag never moves, and `main` holds the latest
version.

| Version | Tag | Read online |
| --- | --- | --- |
| 0.6.1 | `v0.6.1` | <https://markanto.org/spec/> |
| 0.6.0 | `v0.6.0` | <https://markanto.org/spec/0.6.0/> |
| 0.3.2 | `v0.3.2` | <https://markanto.org/spec/0.3.2/> |
| 0.3.1 | `v0.3.1` | <https://markanto.org/spec/0.3.1/> |
| 0.3.0 | `v0.3.0` | <https://markanto.org/spec/0.3.0/> |
| 0.2.0 | `v0.2.0` | <https://markanto.org/spec/0.2.0/> |
| 0.1.0 | `v0.1.0` | <https://markanto.org/spec/0.1.0/> |

[`CHANGELOG.md`](CHANGELOG.md) says in short what each version changed. The
section "Changes from …" near the start of a version lists its changes in full.

## Guide

[`guide.md`](guide.md) is a short guide for people who write Markdown: it names
only what Markanto writes differently and what it adds, and it is not
normative. A change of the specification that touches a construct the guide
shows changes the guide in the same commit, so that each tag holds the guide of
its version. The reference implementation reads every example in the guide and
requires it to read without a warning.

## Implementations

- [markanto-js](https://github.com/markantolang/markanto-js) — the reference
  implementation (`@markantolang/parser` on npm), whose tests run every
  example of the specification.

## License

ISC, see [`LICENSE`](LICENSE).
