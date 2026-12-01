# @sitekick/agents

## 0.2.0

### Minor Changes

- 59ef2ac: Move to Payload 4.0.0-beta.12 and Next.js 16.4.6. Sites must upgrade every `payload` and `@payloadcms/*` package to 4.0.0-beta.12 together, and run `payload migrate:create` for the new upload and session columns.

### Patch Changes

- f92e67d: Agent guides: Edit with words and Draft now work from layered design, UX and writing guides. The kit ships the general ones; a site adds its own in `agent/` (brand, voice, audience, exemplars, per-block notes) with `loadGuides` from `@sitekick/agents/guides` and `createAgentRoutes({ guides })`. Every block carries a "when to use" note.

## 0.1.0

No changes in this release.

## 0.1.0-beta.1

No changes in this release.
