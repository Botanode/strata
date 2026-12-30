# Schemas

Schemas describe machine-readable metadata used by Strata content and integrations.

Do not define a schema before its consumers and validation needs are understood. The initial requirement format is Markdown with a small YAML frontmatter block.

When schemas are added:

- Keep them versioned.
- Validate examples in continuous integration.
- Document compatibility expectations.
- Avoid making a schema more expressive than actual requirements need.
- Preserve the ability to read the source without tooling.

No custom policy language is planned.
