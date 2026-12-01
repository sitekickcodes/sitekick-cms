# @sitekick/cms

## 0.2.0

### Minor Changes

- 59ef2ac: Move to Payload 4.0.0-beta.12 and Next.js 16.4.6. Sites must upgrade every `payload` and `@payloadcms/*` package to 4.0.0-beta.12 together, and run `payload migrate:create` for the new upload and session columns.

## 0.1.0

### Patch Changes

- First stable release. Everything from the betas, now published as `latest`: `npm install @sitekick/cms` and `npm create sitekick-cms` get this version without `@beta`.

## 0.1.0-beta.1

### Patch Changes

- Phone-width fixes in the admin (list controls and the editor's button bar now wrap), and a missing page shows "Redirected" as soon as you save where it should go. Published with npm trusted publishing.
