# workflow-java-starter

Enterprise‑grade GitHub Actions workflows for Java (Maven) projects – CI, security scanning, branch automation, conventional commits enforcement, stale management, and automated releases.

## Overview

This repository provides a production‑ready, reusable set of GitHub Actions workflows and configuration files for Java applications using Maven.

## Features

- **Branch linking** – auto‑creates a branch when an issue is assigned and links it.
- **Conventional Commits** – enforces commit message standard on PRs.
- **PR labeling** – labels PRs based on branch name prefixes.
- **Stale management** – closes inactive issues/PRs.
- **CI for Java** – builds, tests, and collects JaCoCo coverage.
- **CodeQL security scan** – static analysis for vulnerabilities.
- **Automated release** – semantic-release with Maven deploy.
- **Dependabot** – weekly updates for Maven and GitHub Actions.

## Usage

Copy the `.github/` folder and `.releaserc.json` into your Java repository. Adjust `pom.xml` for JaCoCo if needed. Set up secrets for Maven Central deployment (if used). Create an issue, assign it, and the branch linking workflow will run.

Full documentation is identical to the C# starter, adapted for Java.
