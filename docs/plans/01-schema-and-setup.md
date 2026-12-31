# Plan 01: Setup and schema (days 1–2, Dec 31 – Jan 1)

Status: **approved 2026-12-31**. Going with the recommended defaults below; the repo stays private
for now. Versions checked against laravel.com/docs/installation on 2026-12-31: Laravel 13.x,
php.new installs PHP 8.5.

## Decisions to approve
1. **Stack: Laravel + the official Vue starter kit (Inertia + Vue 3 + TypeScript + Tailwind).**
   Inertia lets Laravel controllers render Vue pages directly, so you don't need a separate API,
   CORS or token auth. Login, registration and session auth come built in, which is the
   framework default and saves most of day 3. The trade-off: there's no public JSON API for the
   dashboard. That's fine, because the webhook is the only external API.
2. **Database: Postgres 17, already running locally on port 5432.** Use 17 rather than 18 because
   more hosting providers support it. I'll confirm your day-5 host supports it during plan 02.
3. **Queue, cache and session: the `database` driver** (Laravel's default). No Redis to install
   or host.
4. **PHP install: php.new**, the Laravel docs' one-line Windows installer. It installs PHP,
   Composer and the Laravel installer. The alternative is Laravel Herd, a GUI app that also runs
   local sites. Either works. php.new is lighter and runs the same way it will on the server.
5. **Repo:** `A:\fulfillment-dashboard`, pushed to GitHub as `jpkdeveloper/fulfillment-dashboard`.
   Private until the README is done? (your call)

## Scope

### Day 1: toolchain and skeleton
- Install PHP 8.5 and Composer. Enable `pdo_pgsql`, which php.new may leave off. Check with
  `php -m`.
- Create the Laravel app with the Vue starter kit. `laravel new` needs an empty folder, so create
  the app beside this one, move it in, and keep `CLAUDE.md` and `docs/`.
- Create role `fulfillment` and databases `fulfillment` and `fulfillment_test`. Point `.env` and
  `phpunit.xml` at them.
- `git init`, first commit on `main`, push to GitHub. From then on, every feature gets its own
  `feat/...` branch and PR.

### Day 2: schema (you write it, I critique)
- You write `docs/schema.md`: tables, columns, keys, and **which query each index exists for**.
- You write the migrations. I review them against the checklist below and leave comments on the
  PR. I don't rewrite them.
- I write small factories and a seeder (2 merchants, about 200 orders each), so day 3 has data to
  show. The 500k seed waits until day 9.

### Review checklist (questions your schema should answer)
- **Tenancy:** Which tables carry `merchant_id`? Do child tables (`order_items`, `shipments`)
  carry it too, or get it through their parent? What does each choice cost?
- **Users and merchants:** Does each user belong to exactly one merchant, or can one user belong
  to many? (The simplest version is one, and that's probably right for 2 weeks.)
- **Suppliers:** Are they global or per merchant?
- **Idempotency:** Which unique constraint makes a duplicate webhook harmless? Is it on
  `webhook_events`, on `orders (merchant_id, external_id)`, or both?
- **Money:** Integer cents or `decimal`. Never float.
- **Status:** A string column with a check constraint, or a Postgres enum? How easy is it to add
  a new status later?
- **Delete behaviour:** cascade, restrict, or soft delete for each foreign key.
- **Indexes:** Every foreign key and unique rule needs one. Don't add composite indexes "just in
  case". Day 9 is about measuring a real slow query, and guessing now makes that story weaker.

## Out of scope
Changes to the auth screens, the webhook, Vue pages, the queue, deployment, and the 500k seed.

## Done when
- [ ] `php -v`, `composer -V` and `php -m | grep pdo_pgsql` all succeed
- [ ] `composer run dev` serves the starter-kit login page, and I can register and log in locally
- [ ] `php artisan migrate:fresh --seed` runs cleanly against Postgres
- [ ] `php artisan test` passes against `fulfillment_test`
- [ ] All 8 tables exist with foreign keys, uniques and indexes. Check with `\d orders` and so on
      in psql, and paste the output into the PR.
- [ ] `docs/schema.md` explains each index and each tenancy choice
- [ ] Repo is on GitHub: `main` has the skeleton, and the schema is merged through PR #1 after
      your review

## If day 2 slips
Cut the factories and seeder down to one merchant. Don't move schema work into day 3.
