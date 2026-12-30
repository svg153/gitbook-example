---
description: >-
  The purpose of this repo is have an example of a gitbook.
---

# gitbook-example

[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://github.com/pre-commit/pre-commit)

## References

- <https://github.com/richdayandnight/tutorial-gitbook-learning-how-to-learn>
- <https://github.com/search?q=gitbook+action+pages>
- <https://github.com/bestony/gitbook-action-template/blob/master/.github/workflows/automate.yml>
- <https://github.com/monstar-lab-oss/honkit-ghpages-action/blob/main/entrypoint.sh>
- <https://github.com/zeromicro/zero-doc/blob/main/.github/workflows/build.yml>
- <https://github.com/tuliren/publish-gitbook>

[![CI](https://github.com/svg153/gitbook-example/actions/workflows/ci.yml/badge.svg)](https://github.com/svg153/gitbook-example/actions/workflows/ci.yml)

## Architecture

```mermaid
flowchart LR
  M[GitBook markdown] --> B[GitBook build] --> P[Published book]
```
