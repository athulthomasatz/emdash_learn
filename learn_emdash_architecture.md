# Learn EmDash Architecture

This note is a codebase walkthrough for understanding what EmDash is, how the main pieces connect, and how the WordPress/PHP import bridge fits in.

## What EmDash Is

EmDash is a full-stack TypeScript CMS built on Astro. It takes WordPress-style ideas such as an admin UI, extensibility, content types, media, imports, and plugins, but rebuilds them on Astro, TypeScript, SQL, and Cloudflare/Node infrastructure.

The important difference from WordPress is that EmDash does not use PHP as its runtime. It runs on Cloudflare D1/R2/Workers or on Node with SQLite/PostgreSQL-style adapters. The public site is an Astro app. The CMS layer is added through an Astro integration.

Main package layout:

- `packages/core`: CMS runtime, Astro integration, API routes, schema registry, migrations, content handlers, media, importers, plugin runtime.
- `packages/admin`: React admin SPA mounted at `/_emdash/admin`.
- `packages/auth`: users, roles, permissions, auth helpers.
- `packages/cloudflare`: D1, R2, Cloudflare Access, and sandbox adapters.
- `packages/plugin-types`, `packages/plugin-cli`, `packages/marketplace`: plugin manifest and marketplace tooling.
- `templates`, `demos`, `docs`: starter sites, fixtures, documentation.

## High-Level Runtime Flow

A user installs EmDash into an Astro site by adding the integration in `astro.config.mjs`:

```ts
import emdash from "emdash/astro";
import { sqlite } from "emdash/db";

export default defineConfig({
	integrations: [
		emdash({
			database: sqlite({ url: "file:./data.db" }),
		}),
	],
});
```

At build/config time, `packages/core/src/astro/integration/index.ts`:

1. Validates the EmDash config.
2. Serializes config into virtual Vite modules.
3. Injects the admin route at `/_emdash/admin/[...path]`.
4. Injects REST API routes under `/_emdash/api/*`.
5. Adds middleware for runtime initialization, redirects, setup, auth, and request context.

At request time, `packages/core/src/astro/middleware.ts`:

1. Reads the virtual EmDash config.
2. Creates or reuses a cached `EmDashRuntime`.
3. Runs migrations during runtime DB initialization.
4. Attaches bound runtime methods to `Astro.locals.emdash`.
5. Lets route handlers call those methods through `locals.emdash`.

That means route files stay thin. For example, `packages/core/src/astro/routes/api/content/[collection]/index.ts` handles auth, query/body validation, and calls `emdash.handleContentList()` or `emdash.handleContentCreate()`.

## The Runtime Object

`packages/core/src/emdash-runtime.ts` is the central runtime. It owns:

- Database connection through Kysely.
- Storage adapter.
- Schema registry.
- Content/media/revision handlers.
- Plugin hook pipeline.
- Sandboxed plugin instances.
- Media providers.
- Email pipeline.
- Cron scheduler.
- Admin manifest generation.

Cold start roughly does this:

1. Create DB dialect from the configured adapter.
2. Create a Kysely DB instance.
3. Run migrations.
4. Initialize storage.
5. Load plugin state from `_plugin_state`.
6. Build enabled plugin set.
7. Build hook pipeline.
8. Load sandboxed/marketplace plugins if configured.
9. Return a runtime object cached for the worker/process lifetime.

The runtime exposes content methods like:

- `handleContentList`
- `handleContentGet`
- `handleContentCreate`
- `handleContentUpdate`
- `handleContentDelete`
- `handleContentPublish`
- `handleContentTranslations`

When content is created or updated, the runtime runs plugin hooks before and after the core handler work. For create, the rough order is:

1. Run trusted `content:beforeSave` hooks.
2. Run sandboxed `content:beforeSave` hooks.
3. Normalize media fields.
4. Validate content against collection schema.
5. Call the core content handler.
6. Run after-save hooks.

## Database And Schema Model

EmDash stores schema in the database instead of hardcoding it in files.

System schema tables include:

- `_emdash_collections`
- `_emdash_fields`
- `_emdash_migrations`
- `_plugin_state`
- other system tables for media, auth, taxonomies, menus, comments, SEO, redirects, etc.

Each content collection gets a real SQL table named with the `ec_` prefix:

- `posts` collection -> `ec_posts`
- `products` collection -> `ec_products`
- `pages` collection -> `ec_pages`

This is different from WordPress. WordPress stores almost everything in `wp_posts` plus `wp_postmeta`. EmDash creates typed columns for fields. The schema registry in `packages/core/src/schema/registry.ts` manages collection creation, field creation, and content table DDL.

Important result: EmDash behaves like a CMS, but the content model is closer to typed SQL tables than WordPress's generic post/meta model.

## Admin UI Flow

The admin UI lives in `packages/admin`. Astro serves an admin shell route, then hydrates a React SPA.

Key files:

- `packages/core/src/astro/routes/admin.astro`: server-rendered shell for the admin app.
- `packages/admin/src/App.tsx`: React root.
- `packages/admin/src/router.tsx`: TanStack Router route tree.
- `packages/admin/src/lib/api/client.ts`: API fetch wrapper.

The admin calls APIs under `/_emdash/api`. The shared `apiFetch()` wrapper adds:

```http
X-EmDash-Request: 1
```

That header is part of EmDash's CSRF model for state-changing admin/API requests.

## Public Site Query Flow

Public Astro pages use helpers from `emdash`, such as:

```ts
import { getEmDashCollection, getEmDashEntry } from "emdash";
```

These helpers wrap Astro Live Collections and query the current database at request time. They support:

- Pagination.
- Status filtering.
- Locale filtering.
- Preview/edit-mode context through AsyncLocalStorage.
- Cache hints for Astro caching.

Relevant files:

- `packages/core/src/loader.ts`
- `packages/core/src/query.ts`
- `packages/core/src/request-context.ts`
- `packages/core/src/request-cache.ts`

## Plugin System

EmDash has two plugin modes.

Native/trusted plugins:

- Authored with `definePlugin()`.
- Configured directly in the host Astro config.
- Run in the host process.
- Have access controlled by EmDash's plugin context and capability checks, but they are not isolated from the process.

Sandboxed/standard plugins:

- Bundled with a manifest.
- Declare capabilities, allowed hosts, storage, hooks, routes, and admin UI.
- Loaded through sandbox infrastructure, especially on Cloudflare Workers.
- Intended to solve a major WordPress problem: WordPress plugins run as PHP with broad access to the whole app.

Relevant files:

- `packages/core/src/plugins/define-plugin.ts`
- `packages/core/src/plugins/hooks.ts`
- `packages/core/src/plugins/context.ts`
- `packages/plugin-types/src/index.ts`
- `packages/plugin-cli`

Plugin hooks include content lifecycle hooks, media hooks, email hooks, comment hooks, cron hooks, and page metadata/fragments hooks.

## How PHP Connects To This Codebase

There is no PHP runtime inside this repository. There are no actual `*.php` files in the EmDash repo.

The connection to PHP is through WordPress migration/import compatibility.

EmDash understands WordPress data sources:

1. WordPress WXR export files.
2. Public WordPress REST API discovery.
3. A WordPress-side "EmDash Exporter" plugin that exposes richer JSON endpoints.

### WXR Import

WXR means WordPress eXtended RSS. It is the XML export WordPress produces from Tools -> Export.

The parser is in:

```txt
packages/core/src/cli/wxr/parser.ts
```

It parses:

- Site metadata.
- Posts and pages.
- Custom post types.
- Attachments.
- Authors.
- Categories.
- Tags.
- Custom taxonomies.
- Navigation menus.
- Postmeta.
- WPML and Polylang i18n metadata.

WordPress content is commonly Gutenberg HTML/block markup. EmDash converts that into Portable Text using:

```ts
@emdash-cms/gutenberg-to-portable-text
```

The WXR execute endpoint is:

```txt
packages/core/src/astro/routes/api/import/wordpress/execute.ts
```

That endpoint:

1. Receives the uploaded WXR file and import config.
2. Parses the XML.
3. Pre-creates taxonomy terms.
4. Mirrors terms across locales for WPML/Polylang imports.
5. Converts content to Portable Text.
6. Maps WordPress post types to EmDash collections.
7. Creates content using `emdash.handleContentCreate()`.

### Serialized PHP Metadata

Some WordPress plugins store values in PHP serialized format. EmDash does not execute PHP to read these. It parses the required formats in TypeScript.

Important example: Polylang stores translation relationships in `_translations` as a serialized PHP map like:

```txt
a:2:{s:2:"en";i:1;s:2:"ar";i:7;}
```

The parser walks this byte-by-byte because PHP string lengths count UTF-8 bytes, not JavaScript UTF-16 code units. This matters for multilingual data.

Relevant code:

```txt
packages/core/src/cli/wxr/parser.ts
```

Look for:

- `POLYLANG_TRANSLATIONS_META_KEY`
- `polylangTranslationGroupFromMeta`
- `promoteI18nMetadata`

### WordPress REST Probe

The WordPress REST source probes:

```txt
/wp-json/
```

This checks whether a URL is a WordPress site and what public content is visible. This source is mainly discovery/probe-oriented.

Relevant file:

```txt
packages/core/src/import/sources/wordpress-rest.ts
```

### EmDash Exporter WordPress Plugin Bridge

For a richer import, a WordPress site can run the EmDash Exporter plugin. That plugin lives on the WordPress side, so it is PHP there. EmDash talks to it over HTTP JSON.

Expected endpoints include:

```txt
/wp-json/emdash/v1/probe
/wp-json/emdash/v1/analyze
/wp-json/emdash/v1/content
/wp-json/emdash/v1/media
```

The EmDash side of that bridge is:

```txt
packages/core/src/import/sources/wordpress-plugin.ts
```

That file defines the expected JSON response shapes for:

- WordPress version.
- Site metadata.
- Capabilities.
- Post types.
- Taxonomies.
- Authors.
- Attachments.
- ACF fields.
- Yoast/RankMath metadata.
- WPML/Polylang i18n info.

So the PHP connection is:

```txt
WordPress PHP plugin -> WordPress REST JSON -> EmDash TypeScript importer -> EmDash DB
```

Not:

```txt
EmDash -> runs PHP
```

## Mental Model Compared To WordPress

WordPress:

- PHP runtime.
- MySQL tables like `wp_posts`, `wp_postmeta`, `wp_options`.
- Plugins run in-process and can access almost everything.
- Themes are PHP templates.
- Gutenberg content is stored as HTML/comments.

EmDash:

- TypeScript/Astro runtime.
- Kysely-backed SQL adapters.
- Database-defined schema with real `ec_*` content tables.
- React admin SPA.
- Astro public rendering.
- Portable Text for rich content.
- Plugins can be sandboxed with explicit capabilities.
- WordPress data can be imported, but PHP is not part of the EmDash runtime.

## Best Files To Read First

Read in this order:

1. `README.md`
2. `packages/core/src/astro/integration/index.ts`
3. `packages/core/src/astro/integration/routes.ts`
4. `packages/core/src/astro/middleware.ts`
5. `packages/core/src/emdash-runtime.ts`
6. `packages/core/src/schema/registry.ts`
7. `packages/core/src/astro/routes/api/content/[collection]/index.ts`
8. `packages/core/src/api/handlers/content.ts`
9. `packages/core/src/loader.ts`
10. `packages/core/src/query.ts`
11. `packages/admin/src/App.tsx`
12. `packages/admin/src/router.tsx`
13. `packages/core/src/cli/wxr/parser.ts`
14. `packages/core/src/import/sources/wordpress-plugin.ts`

## Short Version

EmDash is a TypeScript/Astro CMS framework. The Astro integration injects routes and middleware. The middleware creates a runtime and attaches it to `locals.emdash`. API routes call runtime handlers. Handlers use Kysely repositories and schema metadata to read/write real SQL content tables. The React admin uses those API routes. Plugins hook into lifecycle events and can run sandboxed. WordPress/PHP support is import-oriented only: EmDash reads WXR XML, WordPress REST JSON, and selected serialized PHP metadata, then stores the converted content in its own database schema.
