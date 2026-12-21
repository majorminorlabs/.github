# MAJOR//MINOR repository conventions

[Public project map](profile/README.md) · [Research and publications](https://majorminor.xyz)

## Taxonomy

| Prefix | Scope |
|---|---|
| `research-*` | Independently published research, benchmarks, and substantial studies. |
| `tools-*` | Reusable software and products with their own maintenance or release lifecycle. |
| `cuda-recipes`, `rocm-recipes` | Numbered inference studies by GPU platform. |
| `lab-*` | Active experimental work that has not been promoted to a public research artifact. |
| `internal-*` | Private infrastructure, websites, and editorial systems when a rename has no deployment cost. |

Existing deployment-connected websites and client projects keep their current names until a migration is justified. The special `.github` and account-profile repositories are presentation infrastructure.

## Repository boundaries

Create a standalone repository for an independent product, reusable tool, citable research artifact, or distinct release lifecycle. Keep smaller studies, E0xx iterations, runs, failed experiments, and supporting work inside their owning research or lab repository. An experiment identifier belongs in its ledger and manifest; it need not become the repository name.

Keep raw evidence, failures, frozen manifests, tags, and release provenance. Consolidation requires preserving useful history and clearly documenting ownership. Archive obsolete repositories before considering removal. Do not delete or force-push to make the repository list cleaner.

## Where new work belongs

| If the main question is… | Publish here |
|---|---|
| What fits on this GPU at 128K? | Update the [VRAM tier map](https://github.com/majorminorlabs/vram-tier-map) with the measured configuration and a link to its evidence. |
| How do I run or tune this workload? | Add a numbered folder to [CUDA recipes](https://github.com/majorminorlabs/cuda-recipes) for NVIDIA or [ROCm recipes](https://github.com/majorminorlabs/rocm-recipes) for AMD. Include pinned versions, commands, hardware, results and failures. Add a row to the collection README. |
| Which model works best under a shared protocol? | Add a folder under `studies/` in [Model comparisons](https://github.com/majorminorlabs/research-model-comparisons). Update its README and `comparisons.json`. Keep follow-ups with the original study. |
| Does this benchmark have its own protocol and independently citable release? | Use a standalone `research-*` repository and link it from the comparison hub. |

For a new tool, document installation, supported platforms and limitations. Link related projects in the README. Update the [project map](profile/README.md) and the [public profile](https://github.com/majorminorlabs/majorminorlabs) when adding a public project.

Keep one authoritative copy of each result. Link to it from related collections. Record hardware, runtime, model revision, scoring method and limitations before comparing runs. Refresh affected checksums with each edit and preserve released evidence and tags.

## Metadata

Use concise descriptions that state the project's actual purpose and scope. Apply only relevant topics: `major-minor`, `research`, `benchmark`, `agents`, `model-compression`, `local-llm`, `recipe`, and `tool`, with project-specific topics where helpful. Public profile links should lead to meaningful public projects; private infrastructure is not advertised as public research.

## Local clone integrity

After a repository rename, update every clone/worktree's origin to the canonical GitHub URL and verify fetch, push URL, local branch/tracking state, and preservation of uncommitted work. Shared worktrees use their common Git configuration. Update live links and integration references; retain historical/raw evidence references when rewriting would compromise provenance.

## Recommended pins

1. [Hermes Voice](https://github.com/majorminorlabs/hermes-voice)
2. [cairn](https://github.com/majorminorlabs/cairn-os)
3. [CUDA recipes](https://github.com/majorminorlabs/cuda-recipes)
4. [ROCm recipes](https://github.com/majorminorlabs/rocm-recipes)
5. [Model comparisons](https://github.com/majorminorlabs/research-model-comparisons)
6. [VRAM tier map](https://github.com/majorminorlabs/vram-tier-map)

The current namespace is a GitHub user account. `.github/profile/README.md` is ready for an organization profile if the account structure changes; the `majorminorlabs/majorminorlabs` README supplies the visible user profile now.
