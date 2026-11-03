# Documentation maintenance

## Scope and provenance

This Wiki documents published v2.20.0 plus explicitly labeled local v2.20.1 candidate differences reviewed November 3, 2026. Publishing documentation does not publish the candidate game. Registry references cover 365 items, 355 base block types, 279 recipe entries and 35 biomes. Source links pin commit `48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1`; candidate-only claims must be rechecked against the working tree before promotion to released status.

## Updating a page

1. Inspect current declarations, implementation and call sites. Treat old reports as evidence for their recorded builds, not proof of the current tree.
2. Verify release status independently of the local CMake version. Keep gameplay defaults distinct from user settings and benchmark configurations.
3. For registries, refresh a data-only reader from current source and rebuild it before exporting. An old reader executable does not automatically reflect new source or write parsed JSON. Preserve original evidence, input hashes and extraction semantics.
4. Update exact names, IDs, outputs, stations and shaped layouts. Keep ingredient groups and property states distinct from item/base-type counts.
5. Preserve stable page slugs, add related links, and add new pages to navigation. Use pinned absolute image URLs; inspect images and label historical captures accurately.
6. Validate internal links/anchors, table dimensions, code fences, reachability, registry row values and source/image existence. Fetch representative live pages after publication.

## Publishing safely

The Wiki is a separate Git repository. Clone/fetch it, discover its actual branch and inspect incoming edits before merging. Never force-push or overwrite unrelated content. Main-game publication authorization is separate. Keep substantive edits in reviewable commits with a brief account of validation and remaining limitations.

Benchmarks need hardware, settings, seed, scene, warmup, workload and frame-time/memory methodology. Otherwise link a historical report and state its limits. No page should claim every bug is fixed or guarantee recovery from arbitrary storage failure.

## Related pages

[Contributing](Contributing) · [Testing and Validation](Testing-and-Validation) · [Version History](Version-History)

## Sources

[docs/ENGINE_OPTIMIZATION_VALIDATION_v2.18.1.md](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/ENGINE_OPTIMIZATION_VALIDATION_v2.18.1.md)

## Latest local candidate scope

The November 3 audit also inspected the uncommitted pig/cow model and movement follow-up. Candidate-only headers/reports are local evidence, not available at the pinned release source commit. Public links must not pretend those files are already in that revision.
