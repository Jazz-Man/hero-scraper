# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Tooling for automated freebitco.in account signup: Bun + TypeScript, Effect 4 (beta) for the services, Ulixee Hero for anti-detection browser automation, SQLite for users and cookies, Cloudflare Email Routing for a unique address per signup (all forwarded to one IMAP inbox).

There is no app entry point and the signup flow is not wired up yet. The repo holds a service chain plus standalone scripts, and it is mid-refactor: the type-check is red (see Current state).

## Commands

```bash
bun install             # @jazz-man/* comes from GitHub Packages; token is read from GITHUB_TOKEN (.npmrc)
bun tsc --noEmit        # type-check; currently exits 2 (see Current state)
bun test                # exits 1 until __tests__/ exists (see Tests)
bun run hero:cloud      # Hero cloud server; Hero clients connect to it at ws://localhost:1818
bun run cf:create       # create email-routing rules in the Cloudflare account
bun run cf:delete       # delete those rules
bun src/imap/index.ts   # IMAP listener; prints the text of incoming mail
bun src/playground.ts   # ad-hoc Hero script that skips the Effect services
./privoxy-run.sh        # privoxy on 127.0.0.1:8118 using ./privoxy.conf
```

- No build step, and `package.json` defines no lint or typecheck script: Bun runs `.ts` directly.
- Lint and format are Biome (`biome.jsonc`). It is not a project dependency, so `biome` has to be on PATH: `biome lint .`, `biome format src` (reports only unless `--write` is passed).
- `hero:cloud` runs `cloud start --env=$PWD/.env`. It needs Bun, not Node (see Dependency overrides).
- `reinstall.sh` is not a routine command: it deletes every `node_modules` and `bun.lock`, reinstalls, and runs `git add bun.lock`.

### Tests

No tests exist. `bunfig.toml` sets the test root to `./__tests__`, that directory is missing, and `bun test` (with or without a file path) exits 1 with `Failed to scan non-existent root directory`. Once tests live in `__tests__/`: `bun test` runs all of them, `bun test __tests__/<file>.test.ts` runs one.

## Architecture

### Runtime topology

- Hero never starts a browser in-process. Both `new Hero(...)` call sites (`src/hero/HeroAppService.ts`, `src/playground.ts`) pass `connectionToCore: { host: "ws://localhost:1818" }`, so the Hero cloud server has to be running first. `ULX_*` variables in `.env` configure it; `.env.example` points its data directories at `.tmp/` (gitignored).
- Outbound traffic goes through a local privoxy on `127.0.0.1:8118`. `getProxyUrl()` (`src/ip-info/src/proxy.ts`) builds `http://x<uuid>x:pass@127.0.0.1:8118`. `privoxy.conf` forwards by domain to local upstream proxies on `127.0.0.1:9080–9089` (`.freebitco.in` → `:9089`) and goes direct for `.cloudflare.com` and `.jsdelivr.net`.

### Service chain

`HeroClientService` depends on `HeroAppService`, which depends on `IpInfoService`. Nothing outside `src/hero/` uses them yet.

- `IpInfoService.getIpData(proxy?)` (`src/ip-info/src/IpInfoService.ts`): shuffles a hard-coded list of public-IP providers and takes the first success (`Effect.firstSuccessOf`, 5s timeout per request), reads the IP from whichever of `origin`/`IP`/`ip`/`remote_addr`/`raw` is present, enriches it with `geoip-lite`, and returns `{ ...geo, ip, proxy }`. HTTP goes through `BunHttpClient` from `@scraper/fetch`.
- `HeroAppService.getHero(options?, profileCookies?, baseUrl?)` (`src/hero/HeroAppService.ts`): calls `getIpData()` and builds a `Hero` whose profile matches that IP: Chrome/macOS/desktop fingerprint from `fingerprint-generator` (WebRTC mocked), `timezoneId` and `locale` from the geo data, DNS-over-TLS via `OpenDnsAlternate`, user agent `~ chrome >= 136 && mac`, `upstreamProxyIpMask` carrying the public IP, `ExecuteJsPlugin` registered. Stored cookies are rewritten before reuse: expiry moved to next year in the session timezone, domain defaulted to the target host, path to `/`.
- `HeroClientService` (`src/hero/HeroClient.ts`): creates one `Hero` per service instance (headed, with devtools) and exposes it as Effects: `goto`, `reload`, `querySelector(All)`, `queryElement`, `waitForExists`, `isVisible`, `clickElement`, `typeInput`, cookie get/set/delete/list, `fetch`, `getIFrameEnvironment`, `close`.

### Error contract (`src/hero/utils.ts`, `src/hero/HeroError.ts`)

- Wrap non-Effect code with `_try` (sync), `_promise` (promise) or `_tryMapPromise` (promise map). All three pass thrown values through `_prepareError`: a Ulixee `TimeoutError` passes through unchanged, an `Error` whose message contains `net::` becomes `HeroHttpNetworcFailure`, anything else becomes `HeroError` with `module` and `method`.
- `goto` fails with `HeroHttpError` on any non-200. The error carries `isCloudflare` (from the `cf-mitigated: challenge` header) and `retry-after`. Only `HeroHttpNetworcFailure` is retried: 3 times, exponential backoff with jitter.
- Wrapper parameter types come from `HeroParametersType<"goto">` and friends (`src/hero/type.ts`), lifted off the `Hero` class with promises unwrapped.
- The class name is spelled `HeroHttpNetworcFailure` in the source.

### Data layer (`src/db/`, `@effect/sql-sqlite-bun`)

- `DatabaseLayer` (`client.ts`) opens the file named by `DATABASE_PATH`.
- `schema.ts`: `Model.Class` models `User`, `UserCookie`, `Zone`, `EmailRule`. Fields are camelCase (`hasAccount`), SQL columns snake_case (`has_account`).
- `repos.ts`: `makeRepository` CRUD per model, `SqlResolver`s that batch cookie select/delete/insert, and the app-level queries `getUserWithCookies`, `getUserListWithCookies` (users with `has_account = 0`) and `updateSignupUserCookies` (one transaction: set `has_account = 1`, replace the user's cookies).
- `migrations/00N_*.ts`: each default-exports an `Effect` running raw SQL that creates the four tables and their indexes.
- SQL and model APIs come from `effect/unstable/*` (`sql/SqlClient`, `sql/SqlModel`, `sql/SqlResolver`, `sql/SqlSchema`, `schema`). Relative imports in this directory use explicit `.ts` extensions; the rest of `src/` imports without extensions.
- `src/db` is not wired in: no file imports it, there is no migration runner, and `DATABASE_PATH` is in neither `.env.example` nor the local `.env`.
- `HeroClientService.getAllCookies()` returns objects with the same fields as `UserCookie` minus `userUsername`. Nothing passes them to `src/db` yet.

### Standalone scripts (no Effect)

- `src/cloudflare/`: `index.ts` wraps the `cloudflare` SDK with `CF_API_TOKEN` and provides `zoneList`, `emailRoutingList` (paginated; keeps only enabled rules with a concrete matcher value and a forward target) and `deleteEmailRoutingRule`. `create.ts` adds, for every zone in the account, up to 200 rules that forward faker-generated addresses to `IMAP_EMAIL_ADDRESS`. `delete.ts` deletes every listed rule in every zone.
- `src/imap/index.ts`: `@jazz-man/email-listener` fed from the `IMAP_*` variables, filtered on `FROM IMAP_EMAIL_FROM_TEST`. It only logs the mail text; extraction of the verification link is commented out.
- `src/otp.ts` generates TOTP codes with `otpauth`. `src/faker.ts` exports a `FakerService` layer and a plain `faker`.
- `src/ip-info/old.ts` and `src/ip-info/src/ipServices.ts` are `@deprecated` but still re-exported from `src/ip-info/index.ts`.

### Conventions

- Service logic uses `Effect.gen`. async/await appears only in the standalone scripts.
- Domain errors are `Schema.TaggedErrorClass<..>("@scraper/app/<Name>")` (hero) or `Data.TaggedError` (`src/ip-info/src/IpInfoService.ts`).
- `src/` is tab-indented with double quotes. `biome.jsonc` formats with 2-space indent instead: `biome format src` flags 20 of 25 files, and only `src/hero/type.ts` when run with `--indent-style=tab`.
- `tsconfig.json` extends `@tsconfig/bun` and turns `allowImportingTsExtensions` back off. `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess` are on, so `Bun.env.X` (`string | undefined`) and indexed access results need narrowing before they can be used as `string`.

### Dependency overrides and patches

- `workspaces: ["resolutions/*"]`, wired through `package.json` `resolutions`:
  - `better-sqlite3` → `resolutions/better-sqlite3`: a `bun:sqlite`-backed reimplementation with CJS and ESM entry points. `@ulixee/datastore`, `@ulixee/datastore-core` and `@ulixee/hero-core` require it, which is why the `cloud` CLI exits under Node with `Cannot find module 'bun:sqlite'` and loads under Bun.
  - `utf7` → `resolutions/utf7`: required by `imap`, which `@jazz-man/email-listener` uses.
- `patches/@ulixee%2Fhero-core@2.0.0-alpha.34.patch` (bun `patchedDependencies`): changes `require("../index")` to `require("../index.js")` in hero-core's `lib/CorePlugins.js`.
- `effect`, `@effect/platform-bun` and `@effect/sql-sqlite-bun` are pinned to `4.0.0-beta.33`.
- `@jazz-man/email-listener` ships `.ts` source, so `tsc` reports errors from inside the package.

### Environment

`.env.example` is the template; Bun loads `.env` from the project root. Variables read by code: `CF_API_TOKEN`, `IMAP_EMAIL_ADDRESS`, `IMAP_EMAIL_PASSWORD`, `IMAP_SERVER`, `IMAP_PORT`, `IMAP_EMAIL_FROM_TEST`, `DATABASE_PATH`, plus the `ULX_*` set for the Hero cloud server.

## Current state (audited 2026-11-28)

The repo is being moved off a `packages/*` workspace layout (git: `Move ip-info to src`, `removed @scraper/prisma`, `Remove @scraper/hero package`). `bun tsc --noEmit` reports 67 errors: 56 in `src/`, 11 inside `@jazz-man/email-listener`.

- Missing packages: `src/hero/HeroAppService.ts` imports `@scraper/ip-info` and `@scraper/prisma`, `src/ip-info/src/IpInfoService.ts` imports `@scraper/fetch`. None of them exist anymore (`ip-info` now lives in `src/ip-info`, `node_modules/@scraper` is absent).
- Effect API drift in `src/hero/*` and `IpInfoService.ts`: `Effect.Service`, `<Service>.Default`, `Effect.tryMapPromise`, `Effect.firstSuccessOf`, `Schedule.onDecision`, `DateTime.unsafeMake` and `DateTime.zoneUnsafeMakeNamed` do not exist in `effect@4.0.0-beta.33`.
- `src/db/index.ts` and `src/db/repos.ts` import with `.ts` extensions, which the tsconfig override rejects.
- Undefined names: `TSameSiteCookie` (`src/hero/HeroClient.ts`) and `IpInfoResponseUnion` (re-exported by `src/ip-info/index.ts`).
- `string | undefined` assigned to `string`: `src/cloudflare/create.ts`, `src/ip-info/old.ts`.
- The 11 dependency errors come from the package's own `.ts` source (no types for `imap` and `mailparser`).

Every other file in `src/` type-checks. The service and layer definitions that match the installed Effect version are `src/faker.ts` (`ServiceMap.Service` with a static `layer`) and `src/db/client.ts` (`SqliteClient.layerConfig`).

Two documented commands are dead: `bun run imap:test` (its filter `@scraper/imapflow` matches no workspace) and the README's `bun run index.ts` (`index.ts` was deleted in `05d01cf`).
