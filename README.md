# Facebook React Ecosystem Bug Analysis

This repository contains a comprehensive analysis of open bug issues across Facebook's React-related repositories.

## Overview

The analysis searched for all repositories owned by `facebook` (and the related `react` GitHub organization) that contain "react" in their name. For each repository discovered, the current count of open issues specifically labeled as `Type: Bug` was extracted.

## Report

The main report file is [`react_bug_report.csv`](./react_bug_report.csv), structured with two columns:

| Column | Description |
|--------|-------------|
| `repository_name` | Full repository name (owner/repo) |
| `open_bug_count` | Number of open issues labeled "Type: Bug" |

## Key Findings

### Repositories Analyzed

1. **facebook/react** (now `react/react`) — The core React library. This is the only repository with open issues labeled `Type: Bug`, with **379** such issues.
2. **facebook/react-native** (now `react/react-native`) — React Native framework. Uses a different label scheme (`Bug` instead of `Type: Bug`), resulting in **0** matches for the `Type: Bug` label.
3. **facebook/react-devtools** (archived) — Legacy React DevTools extension. Archived repository with **0** open `Type: Bug` issues.
4. **facebook/react-native-deprecated-modules** (archived) — Deprecated React Native modules. Archived with **0** open `Type: Bug` issues.
5. **facebook/create-react-app** (now `react/create-react-app`) — React app scaffolding tool. **0** open `Type: Bug` issues.
6. **react/react-native-website** — React Native documentation website. **0** open `Type: Bug` issues.
7. **react/react-strict-dom** — React Strict DOM. **0** open `Type: Bug` issues.

### Important Notes

- Several major React repositories (react, react-native, create-react-app) have been **transferred** from the `facebook` organization to the `react` organization. They are still accessible via the `facebook/*` redirect URLs.
- The `Type: Bug` label is specific to the `facebook/react` (core React) repository. Other repositories in the ecosystem use different labeling conventions (e.g., `react-native` uses `Bug`, `Needs: Repro`, `Needs: Author Feedback`, etc.).
- The `facebook/react` repository's 379 open `Type: Bug` issues span a wide range of areas including React Compiler bugs, DevTools bugs, React 19 issues, server rendering, and core React functionality.

## Methodology

1. Searched GitHub for repositories owned by `facebook` with "react" in the name
2. Also searched the `react` GitHub organization (where some repos were transferred)
3. For each repository, queried open issues with the `Type: Bug` label using the GitHub Issues API
4. Compiled results into a CSV report
