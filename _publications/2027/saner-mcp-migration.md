---
title: "Beyond SDK Upgrades: Migration Responses and Protocol Support in the MCP Ecosystem"
date: 2026-12-16 00:00:00 +0000
selected: false
pub: "34th IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER), Short Papers and Posters Track"
pub_date: "2027"
type: conference
venue_short: "SANER 2027"
topics: [ecosystems]
abstract: >-
  The Model Context Protocol (MCP) defines how applications built on large language models connect to
  external tools and data. Its 2026-07-28 revision shipped with major version 2 (v2) of the official
  Python and TypeScript SDKs, but an SDK upgrade does not by itself show that a project supports the
  revised protocol. We mined 32,939 GitHub repositories to examine v2 adoption signals, version
  ceilings that keep projects on v1, and source-inferred protocol support. In TypeScript, where
  existing server entry points keep serving the older protocol after an upgrade, manual inspection
  confirmed that at least 8.6% of classifiable v2 servers still served only the legacy protocol. In
  Python, inspected version ceilings were mostly reported compatibility repairs. Whether projects that
  added a ceiling later showed v2 adoption signals sooner depended on the comparison: at 30 days,
  their share was similar to that of controls matched on the renamed import and recent activity (32.1%
  versus 31.0%), higher than that of broadly selected v1 controls, and lower once same-day adoptions
  were excluded. Assessments of protocol migration should therefore consider each SDK’s serving policy
  and repository context, not dependency versions alone.
authors:
  - Daniel Ogenrwot
  - Woojoong Kim
  - John Businge
---
