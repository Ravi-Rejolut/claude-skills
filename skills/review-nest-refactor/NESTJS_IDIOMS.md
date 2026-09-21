# NestJS Idiom Reference

The reference standard for "is this refactor actually idiomatic NestJS, or Express
code wearing Nest decorators." Organized around NestJS's own building blocks
(https://docs.nestjs.com/) — each section gives the idiomatic pattern, the
give-away that a service still isn't there, and what to look for in a diff.

Sibling of [SKILL.md](SKILL.md) — read from there when running the Step 4 NestJS
Idiom Check. Resolve this path against the skill's own directory, not the repo
being reviewed.

## Table of Contents
1. [Module decomposition](#1-module-decomposition)
2. [Controllers](#2-controllers)
3. [Providers & dependency injection](#3-providers--dependency-injection)
4. [DTOs, validation, pipes](#4-dtos-validation-pipes)
5. [Guards](#5-guards)
6. [Interceptors](#6-interceptors)
7. [Exception filters](#7-exception-filters)
8. [Configuration (`@nestjs/config`)](#8-configuration-nestjsconfig)
9. [Lifecycle hooks](#9-lifecycle-hooks)
10. [Testing (`@nestjs/testing`)](#10-testing-nestjstesting)
11. [Health checks (`@nestjs/terminus`)](#11-health-checks-nestjsterminus)
12. [OpenAPI / Swagger](#12-openapi--swagger)

---

## 1. Module decomposition

**Idiomatic:** feature modules (one per domain area — e.g. `OrdersModule`,
`UsersModule`, `BillingModule`) each exporting a focused set of providers,
wired together via `imports`. A root
`AppModule` composes feature modules; it does not itself hold providers or
controllers.

**Red flag:** one `AppModule` (or one giant module per service) that declares
every controller and provider directly — a "god module." Also watch for two
feature modules reaching into each other's internals instead of one exporting
what the other needs (circular `imports` is a decomposition smell, not just a
NestJS wiring bug).

**In the diff:** count controllers/providers per `@Module()` decorator. A
service with 10+ routes and one module is under-decomposed.

## 2. Controllers

**Idiomatic:** controllers are thin — they parse the request (via DTOs, see §4),
call exactly one provider method, and shape the response. No business logic,
no direct DB/external-service/file access, no manual JSON parsing Nest
already does for you.

**Red flag:** a controller method with `if`/`switch` branching on business
state, inline validation (`if (!body.amount) throw ...`) instead of a DTO +
pipe, or a controller calling another controller's provider directly instead
of going through its own service — a sign the "port" kept the old handler
function and just taped `@Controller()`/`@Get()` decorators onto it.

**In the diff:** if a controller method is more than ~15-20 lines or contains
domain logic, that logic belongs in a provider.

## 3. Providers & dependency injection

**Idiomatic:** services/providers are constructed via Nest's DI container —
dependencies arrive through the constructor (`constructor(private readonly x:
XService)`), registered in a module's `providers` array. Providers are stateless
or hold state Nest manages the lifetime of (singleton scope by default).

**Red flag:** `new SomeService()` anywhere outside a module's `providers`
array or a test; a module-level singleton (`export const client = new
Client()`) that Nest doesn't know about; a provider reaching for a global
(`process.env` read inline, a module-scope mutable variable) instead of having
config/state injected. These defeat testability — you can't substitute a mock
without monkeypatching.

**In the diff:** grep the changed files for `new ` — anything constructing a
class that's also `@Injectable()` elsewhere is a red flag.

## 4. DTOs, validation, pipes

**Idiomatic:** every controller boundary (request body, query params, route
params it trusts) is typed as a DTO class with `class-validator` decorators
(`@IsString()`, `@IsNumber()`, `@IsEnum()`, …) and validated via `ValidationPipe`
(global or per-route), with `class-transformer` handling type coercion
(`@Type(() => Number)`, `enableImplicitConversion`).

**Red flag:** a controller method typed as `body: any` or a hand-rolled
interface with no validator decorators — the request shape is trusted, not
checked. Manual `if (typeof x !== 'string')` checks scattered in the handler
are the pre-Nest pattern this is supposed to replace.

**In the diff:** every new `@Body()`/`@Query()`/`@Param()` parameter should
resolve to a class with validator decorators, not a bare interface or `any`.
This matters most for whatever boundary is externally reachable or
ultimately authorizes a sensitive downstream action; an unvalidated body is
a bigger deal there than in a purely internal service.

## 5. Guards

**Idiomatic:** authentication/authorization is a `CanActivate` guard applied
via `@UseGuards()` (route, controller, or global), not inline logic in the
handler. A guard either allows or denies before the handler runs; it doesn't
also do business work.

**Red flag:** an `if (!isAuthorized(req))` check inside a controller method
instead of a guard; a guard that does more than authorize (e.g., mutates
state, triggers a side-effecting call). Also watch for a guard that checks
*some* permission but drops a distinction the old inline logic made (e.g.
collapsing two separately-scoped roles into one check). A guard is the
natural place a permission boundary gets enforced — or silently narrowed or
widened — during a port; treat any such change as behavior drift and check
it against whatever this repo documents about that boundary (see
[BEHAVIOR_PRESERVATION.md](BEHAVIOR_PRESERVATION.md) §1).

## 6. Interceptors

**Idiomatic:** cross-cutting concerns that wrap a request/response — logging,
timing, response transformation, caching — live in an `Interceptor`
implementing `NestInterceptor`, applied via `@UseInterceptors()`.

**Red flag:** `console.log`/manual timing calls sprinkled through handlers
instead of one logging interceptor; response-shape transformation duplicated
in every controller method instead of a single `TransformInterceptor`.

## 7. Exception filters

**Idiomatic:** errors thrown as Nest's built-in HTTP exceptions
(`BadRequestException`, `NotFoundException`, …) or domain exceptions caught
by a custom `ExceptionFilter` (`@Catch()`), normalizing the error response
shape in one place. A global filter (`app.useGlobalFilters()`) is the usual
home for this.

**Red flag:** `try { ... } catch (e) { res.status(500).json({error: e.message})
}` copy-pasted per handler — the exact ad-hoc pattern a filter exists to
replace. Also watch for a filter that swallows an error silently where the
old code surfaced it (logged it, alerted, returned a distinct status code)
— that's a regression, not a cleanup; cross-check against whatever error
behavior the pre-refactor code relied on (see
[BEHAVIOR_PRESERVATION.md](BEHAVIOR_PRESERVATION.md) §2).

## 8. Configuration (`@nestjs/config`)

**Idiomatic:** `ConfigModule.forRoot()` with a validation schema (Joi or a
`zod`/class-validator-based custom factory) that fails fast at startup if a
required env var is missing or malformed. Config is injected via
`ConfigService`, not read ad hoc from `process.env` inside providers.

**Red flag:** `process.env.FOO` reads still scattered through services after
the port — means `ConfigModule` was added but not actually adopted. The
bigger question is directional: if a missing/malformed env var used to cause
a silent fallback (mock client, default endpoint, feature disabled without
notice), does the Nest port make that *fail startup* instead — an
improvement worth calling a positive — or does it introduce a *new* silent
default where there wasn't one before, which is a regression regardless of
how much cleaner the config code now looks? Check which direction any
existing fallback moved (see
[BEHAVIOR_PRESERVATION.md](BEHAVIOR_PRESERVATION.md) §2, "Fallback vs.
fail-fast"). A missing validation schema with no directional change either
way is a Migration Gap, not a Finding.

## 9. Lifecycle hooks

**Idiomatic:** startup/shutdown work uses Nest's lifecycle interfaces
(`OnModuleInit`, `OnApplicationBootstrap`, `OnModuleDestroy`,
`beforeApplicationShutdown`) instead of a standalone script run before/after
`main.ts`. Recurring work (crank jobs, polling, watchdogs) uses
`@nestjs/schedule` (`@Cron()`, `@Interval()`) or an explicit injected scheduler,
not a bare `setInterval` floating in module scope.

**Red flag:** a `setInterval`/`setTimeout` at module load time (runs before DI
is fully wired, survives module teardown in tests); startup logic left in a
separate shell/JS bootstrap script the Nest app now merely calls out to,
duplicating what `OnModuleInit` is for. Whenever recurring/scheduled work is
involved, check that cadence and overlap-prevention are preserved, not just
"still runs eventually" — see
[BEHAVIOR_PRESERVATION.md](BEHAVIOR_PRESERVATION.md) §2, "Scheduled/recurring
work."

## 10. Testing (`@nestjs/testing`)

**Idiomatic:** unit tests instantiate a provider through `Test.createTestingModule`
with mocked dependencies (`overrideProvider`), so business logic is testable
without booting the whole app. E2E tests spin up a real `TestingModule` +
`supertest` against the actual HTTP layer, exercising guards/pipes/filters
together.

**Red flag:** a provider that *can't* be unit tested without the full app
context (because it reaches for a global instead of an injected dependency —
see §3) is a sign the DI port is incomplete, not just a missing test. A
refactor that drops existing test coverage (fewer assertions post-port than
pre-port for the same behavior) is a regression, not a style nit.

## 11. Health checks (`@nestjs/terminus`)

**Idiomatic:** a `/health` (or existing status-port-equivalent) endpoint built
on `@nestjs/terminus`'s `TerminusModule` + `HealthCheckService`, composing
indicators (DB ping, chain RPC reachability, disk, memory) instead of a
hand-rolled status handler.

**Red flag:** if the service already exposes some status/health signal
(a status port, a `/ping`, a script other tooling polls), check what
consumes it before assuming a Nest health endpoint is a strict improvement.
A Nest port that changes the health response shape without keeping (or
deliberately migrating) those consumers is a breaking-contract finding, not
just a missing feature — find the consumers first (grep the repo for the
old port/path), then judge.

## 12. OpenAPI / Swagger

**Idiomatic:** `@nestjs/swagger`'s `DocumentBuilder` + `@ApiProperty()` /
`@ApiOperation()` decorators on DTOs and controllers, so the same DTOs used
for validation (§4) also generate accurate API docs — one source of truth.

**Red flag:** hand-maintained API docs (README tables, Postman collections)
left as the only documentation after the port, when the DTOs already carry
enough shape information that `@nestjs/swagger` would generate this for
free. Missing Swagger decorators are a **Migration Gap**, not a Finding —
don't over-weight this relative to correctness/architecture issues.
