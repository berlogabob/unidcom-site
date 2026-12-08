# Graph Report - unidcom-site  (2026-10-06)

## Corpus Check
- 40 files · ~1,741,753 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 18 file(s) not represented in the graph (top: .css 5, .woff2 5, .gotmpl 3)

## Summary
- 116 nodes · 143 edges · 32 communities (6 shown, 26 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.9)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `ea0caa71`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- sync.py
- unidcom-site
- Presentation runbook
- build_wp_aliases.py
- main
- Support requests
- nav.js
- noite-europeia-dos-investigadores.md
- deploy_pixelframes.sh
- unidcom-sync

## God Nodes (most connected - your core abstractions)
1. `build()` - 12 edges
2. `Presentation runbook` - 12 edges
3. `self_check()` - 11 edges
4. `unidcom-site` - 11 edges
5. `main()` - 10 edges
6. `pick()` - 6 edges
7. `slugify()` - 6 edges
8. `build()` - 5 edges
9. `assign_slugs()` - 5 edges
10. `vendor_photos()` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Field whitelists` --references--> `pick()`  [INFERRED]
  README.md → scripts/sync.py

## Import Cycles
- None detected.

## Communities (32 total, 26 thin omitted)

### Community 0 - "sync.py"
Cohesion: 0.23
Nodes (12): assert_whitelist(), assign_slugs(), build(), grouped(), person_passes(), pick(), project_passes(), publication_passes() (+4 more)

### Community 1 - "unidcom-site"
Cohesion: 0.10
Nodes (19): Adding an event, Attaching a custom domain, Deploying, Field whitelists, Gate 1 — approval, Gate 2 — content type, How it works, Known gaps (+11 more)

### Community 2 - "Presentation runbook"
Cohesion: 0.13
Nodes (14): 1 — Change the bio on ORCID, 2 — Merge the duplicate person, 3 — Pull the bio into the admin app, 4 — Trigger the sync, 5 — Change the campus address, 60-second pre-flight, 6 — Show everything live, `content/contact.md`, lines 6–9 — the Contact page (+6 more)

### Community 3 - "build_wp_aliases.py"
Cohesion: 0.22
Nodes (5): build(), main(), old_path(), richness(), self_check()

### Community 4 - "main"
Cohesion: 0.28
Nodes (5): check_no_collapse(), fetch_all(), main(), vendor_photos(), write_json()

### Community 5 - "Support requests"
Cohesion: 0.29
Nodes (6): DPD — conferences and publications, Missions, Open Access, Signing in, Support requests, What you can do in the portal

## Knowledge Gaps
- **34 isolated node(s):** `deploy_pixelframes.sh script`, `unidcom-sync`, `navButton`, `siteNav`, `Preconditions — last verified 29 July, 09:00` (+29 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 70 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **26 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `pick()` connect `sync.py` to `unidcom-site`?**
  _High betweenness centrality (0.132) - this node is a cross-community bridge._
- **What connects `deploy_pixelframes.sh script`, `unidcom-sync`, `navButton` to the rest of the system?**
  _34 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `unidcom-site` be split into smaller, more focused modules?**
  _Cohesion score 0.1 - nodes in this community are weakly interconnected._
- **Why does `Field whitelists` connect `unidcom-site` to `sync.py`?**
  _High betweenness centrality (0.128) - this node is a cross-community bridge._
- **Should `Presentation runbook` be split into smaller, more focused modules?**
  _Cohesion score 0.13333333333333333 - nodes in this community are weakly interconnected._