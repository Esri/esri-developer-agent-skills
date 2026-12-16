# Code examples and source handling

Use version-matched SDK contracts for supported APIs and threads; apply the bundled best practices within those contracts. Samples are starting points, not proof of correctness.

## Sources

- API reference: https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/
- SDK documentation: https://doc.esri.com/en/arcgis-pro/latest/sdk/
- Framework concepts: https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-Framework
- Official snippets: https://github.com/Esri/arcgis-pro-sdk-snippets
- Community samples: https://github.com/Esri/arcgis-pro-sdk-community-samples

Use version-specific documentation for older targets; do not assume an API in `latest` exists in the target release. Apply the example-verification rules in the best-practices reference, correct known defects rather than reproducing them, and identify material assumptions or deviations.

## Delivery

- Default to explanation only for conceptual, architecture, and pattern-selection questions; provide code when explicitly requested. Ask about ambiguous intent.
- Include necessary imports and context such as thread and wiring requirements. Apply the dependency and scope audit in the best-practices reference; distinguish a complete callable implementation from an insertion fragment.
- Call code paste-ready only if it compiles in the stated project and version context. Run the narrowest available compile or build when possible. Otherwise label it uncompiled or illustrative and state what remains to verify or adapt.
- If verified compilation is an explicit requirement and cannot be established, state the blocker and withhold the implementation.
- When including external references in a generated response, list each URL as a bare URL on its own bullet. This is a response-format rule, not a rule for skill documentation links.
