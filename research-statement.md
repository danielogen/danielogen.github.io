---
layout: statement
title: Research Statement
navbar_title: Research
eyebrow: Research
lead: >-
  Keeping software changes reliable as code is forked, shared across ecosystems, and increasingly
  written by AI coding agents.
description: "Research statement of Daniel Ogenrwot: patch propagation across divergent forks, AI coding agents in real repositories, and the reliability of software ecosystems."
updated: 2026-12-01
related: { label: "Teaching statement", url: /teaching-statement }
---

## Overview

Modern software is rarely written once, by one team, in one place. It is forked into long-lived
variants that evolve independently, assembled from packages in ecosystems with millions of
dependencies, and, increasingly, modified by AI coding agents that open pull requests on their own.
Each of these trends multiplies the number of places a change has to reach and the number of ways it
can go wrong on the way.

My research studies how changes, and bug fixes in particular, move through this landscape, and builds
the evidence and tools needed to keep that movement reliable. I combine large-scale mining of software
repositories, program analysis, and controlled experiments, and I release the tools and datasets behind
each study so that others can reproduce and extend them. My work is organized around three questions:

1. When a bug is fixed in one variant of a system, why does the fix so often fail to reach the others,
   and how can we make it?
2. How do AI coding agents actually change software in real repositories, and what new failure modes
   do they introduce?
3. How does the structure of software ecosystems and data infrastructure shape their reliability?

## Patch propagation across divergent forks

Clone-and-own development produces families of related variants. When a bug is fixed in one variant,
the fix frequently never reaches the others, even when they share the same faulty code. As variants
drift apart, refactorings rename methods, move classes, and restructure hierarchies, so a patch that
applies cleanly to its source fails on the target, and downstream users stay exposed to known bugs.

In [Refactoring-Aware Patch Integration Across Structurally Divergent Java Forks](/papers/scam-repatch)
(SCAM 2025), I studied patch integration failures across 14 pairs of divergent Java variants and built
**RePatch**, a refactoring-aware integration system. RePatch extends the RefMerge framework from
symmetric merges to asymmetric patch transfer: it inverts refactorings in both the source and the target
to realign the patch context, applies the patch, and replays the refactorings to preserve each variant's
intent. On 478 bug-fix pull requests, Git cherry-pick failed in 64.4% of cases because of structural
misalignment, and RePatch integrated 52.8% of those previously failing patches. RePatch received the
**Distinguished Artifact Award** at IEEE SCAM 2025. With colleagues in the EVOL Lab, I also contributed to
[MOVis](/papers/arxiv-movis), a visual analytics tool that places missed patches between two variants
side by side so developers can see what a fix needs in order to be reused.

This line of work is the core of my dissertation, *AI-Assisted Refactoring-Aware Patch Reuse Across
Java-based Long-Lived Forks*, which explores how AI assistance can extend refactoring-aware integration to
the patches that structural realignment alone cannot yet recover.

## AI coding agents in real repositories

AI tools have moved from suggesting lines of code to submitting entire pull requests. I study what this
looks like in practice, at scale, across the open-source ecosystem.

- **How developers use AI-generated code.** In [PatchTrack](/papers/patchtrack) (ASE 2024 poster;
  Empirical Software Engineering, 2026), I analyzed 338 pull requests from 255 repositories with
  self-admitted ChatGPT usage, comprising 645 AI-generated snippets. Full adoption is uncommon: the
  median integration rate is 25%. Developers treat AI output as a starting point, and their integration
  decisions reflect contextual fit, effort, maintainer trust, and review norms rather than correctness
  alone.
- **How agents modify code.** In [our MSR 2026 study](/papers/msr-ai-coding-agents), I compared 24,014
  merged agent-authored pull requests (440,295 commits) with 5,081 merged human pull requests. Agentic
  pull requests differ substantially in how many commits they contain and moderately in files touched
  and lines deleted.
- **Where agents collide.** [AgenticFlict](/papers/aiware-agenticflict) (AIware 2026) is a dataset of
  142K+ agentic pull requests from 59K+ repositories. Simulating each merge deterministically revealed a
  conflict rate of 27.67% and 336K+ fine-grained conflict regions, which shows that integration, not only
  generation, is a central challenge for AI-written code.
- **How prompts shape outcomes.** In a [stage-based study of 265 developer-ChatGPT
  interactions](/papers/arxiv-prompt-quality) (under review), prompt context and specificity were most
  associated with actionable code, while verification cues were the strongest predictor of adoption.
- **Agents in continuous integration.** [GHAgentCI](/papers/arxiv-ghagentci) (under review) traces how
  coding agents are wired into GitHub Actions across 15K+ workflow histories from 6K+ repositories,
  revealing a shift toward command-line and agentic-workflow integrations, differences in declared
  safeguards, and frequent removal of agentic workflows.

## Ecosystems, infrastructure, and code quality

Changes do not stay inside a single repository. In a study of the [Maven Central dependency
network](/papers/sede-maven-network) (SEDE 2025), a 1.3-million-node, 20.9-million-edge graph, I found a
scale-free, small-world structure in which a small number of infrastructural hubs support most projects,
concentrating risk in a few critical libraries. To make analyses like these portable across
languages, I built [PyReprism](/papers/arxiv-pyreprism), an open-source library that gives 187 languages
a shared lexical layer, so each analysis is written once for all of them. In one polyglot study it
replaced three separate tools and ran three times faster.

Reliability matters most where resources are scarce. As a software engineer and later research fellow
on the Google.org-funded **AirQo** project at Makerere University, I helped build a [cloud-native data
pipeline](/papers/sede-airqo-pipeline) (SEDE 2025) that ingests millions of air-quality measurements a
month from more than 400 low-cost sensors across African cities, and contributed to an [open hyperlocal
air-quality dataset](/papers/dib-airqo-hyperlocal).

My earlier work examined software quality at the level of design. Analyzing [11,350 classes from 30
repositories](/papers/arxiv-design-smells-roles), I showed that design smells concentrate in particular
class role-stereotypes and are more prevalent in desktop than in mobile applications, and I released a
[classified dataset](/papers/dib-design-smells-dataset) for reproducible detection research. Most
recently, a controlled experiment with 314 participants, published in [ACM Transactions on Computing
Education](/papers/toce-string-interpolation), showed that string interpolation makes code measurably
easier to read and understand than concatenation.

## Research agenda

Over the next five years I plan to pursue three connected directions.

**Agent-aware software evolution.** As agents produce a growing share of changes, keeping variants and
downstream copies consistent becomes harder and more important. I will build on RePatch and my
dissertation to develop tools that propagate fixes across forks reliably, combining refactoring-aware
program transformation with AI assistance and evaluating them on benchmarks drawn from real variant
families.

**Trustworthy integration of AI contributions.** My studies show that the difficult part of AI-written
code is often getting it merged and trusted, not generating it. Using datasets such as AgenticFlict and
GHAgentCI, I will study the failure modes of agentic contributions (merge conflicts, review burden, and
missing safeguards in automation) and develop techniques that anticipate conflicts and check agent
changes before they reach the main branch.

**Ecosystem-scale reliability.** Fixes and vulnerabilities travel through dependency networks and forks
at the same time. I plan to connect dependency-network analysis with patch-propagation tooling to
measure how quickly fixes reach the projects that need them, and to identify the hubs where better
tooling would protect the most users.

## How I work

Every major study I have led ships with a public artifact: RePatch, PatchTrack, AgenticFlict, GHAgentCI,
and PyReprism are all openly available, and RePatch's artifact was recognized with an award. I
collaborate across institutions and continents, from the EVOL Lab at UNLV to Makerere University and the
AirQo project, Gulu University, and Eindhoven University of Technology. I enjoy bringing students into
research, both as co-authors and as a supervisor, and I serve the community on the program and artifact
evaluation committees of venues including FSE, ASE, ISSTA, ICSME, and MSR.
