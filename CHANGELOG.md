# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [6.2.0] - 2026-12-31

### Changed
- Development and the dummy pin RecordingStudio `v7.17.0` (`~> 7.17`), Accessible `v0.71.0` (`~> 0.71`), Trashable `v1.3.4` (`~> 1.3`), Metrics `v0.12.0` (`~> 0.12`), Icons `v0.6.0` (`~> 0.6`), and FlatPack `v0.5.42` (`~> 0.5`). The dummy pins Internationalization `v0.4.0` (`~> 0.4`), Logs `v0.9.0` (`~> 0.9`), API `v1.33.0` (`~> 1.33`), Admin `v2.34.1` (`~> 2.34`), Orderable `v0.12.4` (`~> 0.12`, required by Admin's git-only gemspec), Cache `v0.11.0` (`~> 0.11`), Attachable `v0.49.2` (`~> 0.49`), Site Settings `v0.7.1` (`~> 0.7`), Oauth `v0.30.0` (`~> 0.30`), and MCP `v0.58.0` (`~> 0.58`). Previously unconstrained dummy git pins for Internationalization, Site Settings, and Oauth now use `~> major.minor`. The dummy MCP pin is `~> 0.58` instead of `>= 0.45`, `~> 0.45`.
- These are development and test pins. Published runtime ranges stay RecordingStudio `>= 7.0`, `< 8.0`, Accessible `>= 0.44.0`, `< 1.0`, Icons `>= 0.1.0`, FlatPack `>= 0.1.331`, and ViewComponent `>= 4.14`, `< 5`. `recording_studio_mcp` stays out of the gemspec. Runtime of the published gem is unchanged.

### Upgrade Notes
- No Moveable migration. The move HTTP action and `move_to!` are unchanged.
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not.
- Hosts that load Recording Studio MCP should pin a current MCP tag. This gem still does not depend on `recording_studio_mcp`.
- Dummy boot now sets Recording Studio API `root_type` to `Workspace` and no longer sets `api_management_authorization_required`, which API 1.26 removed. Dummy schema includes the Oauth tables that Oauth 0.30 appends.
- Security: lockfile-only dependency updates (action_text-trix 2.1.21, bootsnap 1.27.1, brakeman 8.1.1, crass 1.0.10, image_processing 2.3.4, kamal 2.13.0, nokogiri 1.20.0, puma 8.2.1, rack 3.2.9, rdoc 8.2.0, simplecov 1.3.3, websocket-driver 0.9.2, websocket-extensions 0.3.0). Dummy `image_processing` constraint loosened from `~> 1.2` to `~> 2.0` so the patched 2.x line can install. `.ruby-version` is 3.3.14.

## [6.1.1] - 2026-11-23

### Added
- Named Recording Studio MCP tools, one per recordable type with `:movable` enabled. The name comes from `RecordingStudioMcp::ToolName.call(type_name, :move)` (`PressKit` becomes `move_press_kit`, `Page` becomes `move_page`). There is no shared `move` tool. A type without `:movable` gets no move tool. `destination_id` is the new parent. `parent_id` and `new_parent_id` stay aliases. The destination must already exist, be an allowed parent type, and be in the same root unless the recordable opts into `allow_cross_root`. It cannot be the record itself or a descendant.

### Changed
- The move action's OpenAPI summary, description, parameter text, and response text are written for HTTP clients. MCP tool text stays in `RecordingStudioMoveable::McpCopy` and is not reused on the API. The action name, route, and input fields are unchanged.
- The dummy pins Recording Studio API `v1.21.3` (`~> 1.21`) so it can load Recording Studio MCP `v0.45.2` (`>= 0.45`, `~> 0.45`). The dummy also loads Admin `v2.20.0`, Cache `v0.8.0`, Attachable `v0.34.4`, Site Settings `v0.6.0`, and Oauth `v0.25.1`. Published Moveable ranges are unchanged. `recording_studio_mcp` stays out of the gemspec.

### Upgrade Notes
- No migration. The move HTTP action and `move_to!` are unchanged. Installing the gem still does not enable `:movable`.
- MCP stays optional. This gem does not depend on `recording_studio_mcp`.
- Hosts that load Recording Studio MCP `>= 0.45`, `~> 0.45` include `RecordingStudioMoveable::McpCopy.tool_names` on the server. That list is `RecordingStudioMcp::ToolName` for each movable type, not `move`. Register each exposed recordable type with `RecordingStudioMcp.register_type`. Leave `capability_action` off that server. A server that still includes `capability_action` can list it beside the named move tools.

## [6.1.0] - 2026-11-19

### Changed
- Development and the dummy pin RecordingStudio `v7.8.0` (`~> 7.8`), Accessible `v0.56.0` (`~> 0.56`), Trashable `v1.2.3` (`~> 1.2`), Metrics `v0.10.0` (`~> 0.10`), Icons `v0.5.0` (`~> 0.5`), and FlatPack `v0.2.0` (`~> 0.2`). The dummy pins Internationalization `v0.3.1`.
- The dummy loads Recording Studio API `v1.20.0` (`~> 1.20`) and Logs `v0.9.0` (`~> 0.9`) so the previously skipped API and accessible-pages tests now run.
- The published dependency ranges stay RecordingStudio `>= 7.0`, `< 8.0`, Accessible `>= 0.44.0`, `< 1.0`, and FlatPack `>= 0.1.331`.

### Upgrade Notes
- No Moveable migration.
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not.
- flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.

## [6.0.3] - 2026-11-18

### Changed
- Development and the dummy pin RecordingStudio `v7.7.1`, Accessible `v0.54.1` (`~> 0.54`), Trashable `v1.2.1`, Metrics `v0.9.2`, Icons `v0.4.2`, and FlatPack `v0.1.378`. The dummy pins Internationalization `v0.3.1`.
- The published dependency ranges stay RecordingStudio `>= 7.0`, `< 8.0` and Accessible `>= 0.44.0`, `< 1.0`.

### Upgrade Notes
- No Moveable migration.
- Hosts MUST run RecordingStudio `20261116230000_add_recording_studio_recordings_root_type_creation_index` (7.4), `20261117120000_enforce_recording_studio_recording_root_invariant` (7.5), and `20261117200000_replace_recording_studio_recordings_root_index` (7.7) before booting RecordingStudio 7.7. This dummy does not copy those three.
- Accessible `0.54` requires RecordingStudio `>= 7.7.0`.

## [6.0.2] - 2026-11-18

### Changed
- The import map pin `recording_studio_moveable` sets `preload: "application"`. Only the `application` entry modulepreloads it. Another entry loads the module when that entry imports it.

### Upgrade Notes
- No migration. An `application` entry that imports `recording_studio_moveable` still modulepreloads it.
- A different entry no longer gets that modulepreload. Import `recording_studio_moveable` in that entry when the page uses move UI.

## [6.0.1] - 2026-11-17

### Changed
- The move API action describes what it does, which input to send, and what the response contains. `destination_id` is the documented input. `parent_id` and `new_parent_id` stay accepted aliases. Move rules are unchanged.

### Upgrade Notes
- No migration; no API change.

## [6.0.0] - 2026-11-15

### Breaking
- `RecordingStudioMoveable::Hooks` is gone.
- `RecordingStudioMoveable::Services::BaseService` and `RecordingStudioMoveable::Services::ExampleService` are gone.
- `RecordingStudioMoveable.configuration.hooks` is gone.
- `configuration.to_h` no longer includes `:hooks_registered`.
- The engine no longer runs `before_initialize`, `on_configuration`, `after_initialize`, `active_record_loaded`, or `action_controller_loaded`.

### Upgrade Notes
- Install Moveable `6.0.0`. No migration.
- Delete references to `RecordingStudioMoveable::Hooks`, `RecordingStudioMoveable::Services::BaseService`, `RecordingStudioMoveable::Services::ExampleService`, and `configuration.hooks` on this gem.
- Register hooks on `RecordingStudio.configuration.hooks`. A host service inherits `RecordingStudio::Services::BaseService`.
- The move path is unchanged. `move_to!` still writes the `moved` event through Core.

## [5.0.0] - 2026-11-15

### Breaking
- Require `recording_studio` `>= 7.0`, `< 8.0`. Development and the dummy pin RecordingStudio tag `v7.0.0`.
- Require `recording_studio_accessible` `>= 0.44.0`, `< 1.0`. Development and the dummy pin Accessible tag `v0.44.0`.

### Changed
- Dummy seeds and tests create roots with `RecordingStudio.create_root_recording!(recordable, actor:)`. `root_recording_for` only finds an existing root.
- The dummy `authorize_write` callback allows writes. Those writes pass an actor.
- Dummy pins that accept core 7: Trashable `v0.17.0`, Metrics `v0.9.0`, and Internationalization `v0.3.0`. FlatPack stays `v0.1.356`. Icons stay `v0.2.1`.
- The dummy Tailwind build writes `@source` paths from the installed Flatpack and Recording Studio gems before it compiles, so move screens pick up Flatpack utilities wherever Bundler put those gems.
- `move_to!` still locks with `RecordingStudio.lock_for_move!` and uses the returned recording, parent, root, and descendant ids. Core 7 raises `SlotTaken` from that lock only when the moved type is a declared single child. Moveable does not declare one, so the 6.11 move path stays.

### Upgrade Notes
- Install Moveable `5.0.0` with RecordingStudio `>= 7.0`, `< 8.0` (this repo pins tag `v7.0.0`) and Accessible `>= 0.44.0`, `< 1.0` (tag `v0.44.0`). No Moveable migration. Create roots with `create_root_recording!(recordable, actor:)`. See `docs/recording_studio_moveable/UPGRADING.md`.

## [4.2.0] - 2026-11-14

### Changed
- Require `recording_studio` `>= 6.11.0`. Development and the dummy pin RecordingStudio tag `v6.11.0`.
- `move_to!` locks with `RecordingStudio.lock_for_move!` and uses the returned recording, parent, root, and descendant ids. Moveable no longer locks rows or walks descendants itself.
- Cross-root moves `update_all` descendant `root_recording_id`s, then save the moved recording last so core rewrites event roots for the subtree, including the `moved` event.
- Retry `RecordingStudio::MoveConflict` up to 5 times. The move screen flashes "The tree changed, please try again". The API move action returns 409.
- The dummy app copies core's 6.9 migration so `recording_studio_events.root_recording_id` is `NOT NULL`.
- Development and dummy pins besides RecordingStudio stay FlatPack `v0.1.356`, Accessible `v0.32.0`, Icons `v0.2.1`, Metrics `v0.8.0`, and Trashable `v0.14.0`. Dummy Internationalization stays `v0.2.1`. The `flat_pack` floor stays `>= 0.1.331`.
- Remove `test/support/widen_recording_studio_requirement.rb`. These tags already allow RecordingStudio 6.
- Dummy Recording Studio config sets `authorize_write` and `allow_unauthorized_writes` for the 6.5 write gate. The dummy still creates recordings before a request actor exists.
- Lockfiles pick up audit fixes inside existing constraints: Puma `7.2.2`, and in the dummy `net-ssh` `7.3.10`, bcrypt `3.1.22`, Devise `5.0.4`, msgpack `1.8.7`, and Brakeman `8.1.0`. Resolving RecordingStudio `v6.11.0` also moves `irb` to `1.19.0` and `tailwind_merge` to `1.5.6`.
- Replace leftover `gem_template` names in CI Postgres, RuboCop excludes, and GitHub agent docs.
- Set gemspec authors to Bowerbird.
- Align optional API docs with this gem's RecordingStudio requirement. Admin is not a Moveable dependency.
- Remove stale `UPDATE_SUMMARY.md`.

### Upgrade Notes
- Install Moveable `4.2.0` with RecordingStudio `>= 6.11.0` (this repo pins tag `v6.11.0`). No Moveable migration. Run core's migrations before booting code that writes events. See `docs/recording_studio_moveable/UPGRADING.md`.

## [4.1.1] - 2026-11-04

### Changed
- Development and dummy pins: RecordingStudio `v6.3.0`, FlatPack `v0.1.341`, Accessible `v0.24.0`, Icons `v0.2.0`, Metrics `v0.7.2`, Trashable `v0.12.2`, and dummy Internationalization `v0.2.1`. Gemspec floors stay `recording_studio` `>= 6.1.0` and `flat_pack` `>= 0.1.331`.
- Remove unused public layout view `app/views/layouts/recording_studio_moveable.html.erb`. Controllers still use core's layout via `recording_studio_layout`.

### Upgrade Notes
- Install Moveable `4.1.1`. No migration. Point `flat_pack` at tag `v0.1.341`. Hosts can stay on RecordingStudio `>= 6.1.0`; this repo's development lock is `v6.3.0`.

## [4.1.0] - 2026-10-30

### Changed
- Require `flat_pack` `>= 0.1.331`. Development and the dummy pin FlatPack tag `v0.1.331`.
- Destination and workspace pickers pass `variant: :flush` instead of host `!border-0 !bg-transparent !shadow-none !rounded-none !p-0 sm:!p-0` class overrides. The flush body also uses `py-0` (was `py-4`).

### Upgrade Notes
- Install Moveable `4.1.0` with FlatPack `>= 0.1.331` (`tag: "v0.1.331"`). `flat_pack` is git-only. Rebuild host Tailwind so `border-0`, `bg-transparent`, `shadow-none`, `rounded-none`, `p-0`, and `py-0` are generated if the host did not already use them. RecordingStudio stays `>= 6.1.0`.

## [4.0.2] - 2026-10-28

### Changed
- The move screen's Change control is `FlatPack::Button::Component` (`text:`, `href:`, `style: :ghost`, `size: :sm`) instead of a raw `link_to`. Label, destination, and authorization are unchanged.

### Upgrade Notes
- Install Moveable `4.0.2`. No migration. The Change link is now a FlatPack ghost/sm button, so the control looks different. Hosts that restyle the old Change `link_to` CSS should target `.fp-button`.

## [4.0.1] - 2026-10-28

### Fixed
- OAuth-driven API moves stamp `authorized_by_type` and `authorized_by_id` on the `moved` event when the API action context provides `with_authorized_by`. API-key and client-credentials calls stay on the existing `api_action` / `api_client_id` / `api_credential_id` metadata. Contexts without the helper are unchanged.

### Upgrade Notes
- Install Moveable `4.0.1`. No migration. Hosts on RecordingStudio API `0.16.0` or later get the OAuth authorizer on move events. Older API contexts and API-key writes keep the previous metadata.

## [4.0.0] - 2026-10-27

### Breaking
- Require `recording_studio` `>= 6.1.0` and `flat_pack` `>= 0.1.315`. Development and the dummy pin RecordingStudio tag `v6.1.0` and FlatPack commit `1fcbafe94f8eb118f0a22182f63f5110fcc97a56` (`FlatPack::VERSION` `0.1.319`). The newest FlatPack tag is `v0.1.315`.
- Require `view_component` `>= 4.14`, `< 5`. The lock is `4.19.0`.
- Remove `RecordingStudioMoveable.configuration.full_page_layout`. Full-page screens use `config.layout`, which defaults to `nil`.
- Remove `RecordingStudio::UsesDefaultLayout` and hard-coded `layout "recording_studio/default_layout"`. Controllers call `recording_studio_layout { RecordingStudioMoveable.configuration.layout }`.
- Remove `recording_studio_page_nav` and inline page titles on full-page move screens. The default layout renders one `FlatPack::PageTitle` from `content_for :title` and `content_for :subtitle`. Back uses `flat_pack_page_nav`. Modal responses still render the title inside the dialog and use `layout: false`.

### Upgrade Notes
- Install Moveable `4.0.0` with RecordingStudio `v6.1.0` and FlatPack `>= 0.1.315` (this repo pins commit `1fcbafe` for `0.1.319`). `flat_pack` is git-only.
- Delete `config.full_page_layout`. Set `config.layout` only when this gem should use a different layout than `RecordingStudio.configuration.layout`. `nil` falls through to that setting, then `"recording_studio/default_layout"`. `false` skips the layout. A callable must be `->(controller:) { ... }` and return a String, `nil`, or `false`.
- Replace `recording_studio_page_nav` with `flat_pack_page_nav(round: true, style: :default, back_href:, back_tooltip:, anchor_href:, anchor_tooltip:)`. Register page actions with `register_page_nav`. Put the visible title in `content_for :title` so the layout renders one `<h1>`.
- `Card` no longer accepts `style:`. Use `background:`, `border:`, and `shadow:`.
- Accessible `v0.21.0`, Metrics `v0.6.1`, Trashable `v0.11.0`, and Internationalization `v0.1.7` still require `recording_studio` below 5. This repo loads `test/support/widen_recording_studio_requirement.rb` so Bundler can resolve `6.1.0`. Trashable `v0.12.0` already allows `>= 6.1.0`.
- Accessible `v0.18.0` manage screens do not render on FlatPack `0.1.319`. `user_invites.html.erb` passes `style:` to Card. `recording_accesses/index.html.erb` and `_form.html.erb` pass `anchor_href:` to `FlatPack::PageNav::Component`. `v0.21.0` and main `98e68a45` still pass `style: :default` to Card in `user_invites.html.erb`. Move behavior is unchanged. Same-root and descendant rules, `RecordingStudio.assert_parent_allowed!`, the hierarchy transaction, both authorization modes, and the 404 for an inaccessible source stay as they are.

## [3.4.0] - 2026-10-13

### Added
- Always-loaded dummy boot-order host override on the rarely shown `errors.destination_not_allowed` key (`test/dummy/config/locales/recording_studio_moveable_host.en.yml`), with a real-page flash assertion. Default move chrome stays on gem English.
- English controller-level coverage that a legacy `recording_studio_moveable.moveables.update.notice` host override still wins for the success flash.
- Locale regression: a locale with no key and no fallbacks returns the same `Translation missing: ...` string from `Copy.t` as from `I18n.t` (no injected English defaults).

### Changed
- `test_rails_i18n_load_path_includes_the_gem_english_locale_file` is a real `lib/**/*.rb` scan for `i18n.load_path` / `I18n.load_path` (it previously set the load path and then asserted inclusion).

### Upgrade Notes
- Install Moveable `3.4.0`. No migration. Host overrides of `recording_studio.moveable.*` and the legacy notice key keep working. Copy nested keys into host locale files for other languages. English output is unchanged from `3.3.x`. `Copy.t` still surfaces I18n “Translation missing” when a key is absent and no fallbacks are configured.

## [3.3.0] - 2026-10-09

### Added
- Host English override coverage: test-only fixture `test/dummy/test/locales/host_override.en.yml` plus an integration test that appends it last to `I18n.load_path`, reloads, asserts a nested `recording_studio.moveable.*` key wins on a real move modal, then restores the load path. The default dummy UI stays on gem English.
- Locale regression: every `lib/**/*.rb` file must not mention `i18n.load_path` / `I18n.load_path`; layout title / `application-name` meta pass an English `default:` so non-HTML surfaces never emit “Translation missing”.

### Changed
- Document the deprecated legacy flash key `recording_studio_moveable.moveables.update.notice` and that hosts override by defining the same nested keys in their own `config/locales` (the engine does not re-append its locales).

### Upgrade Notes
- Install Moveable `3.3.0`. No migration. Host overrides of `recording_studio.moveable.*` and the legacy notice key keep working. Copy nested keys into host locale files for other languages.

## [3.2.0] - 2026-10-08

### Added
- When `use_builtin_access` is true and a host sets `authorization_hook`, the hook runs first: `true` allows, `false` denies, `nil` falls through to the existing Accessible `:edit` checks on source and destination. The move UI and `authorize_move!` share this order.

### Upgrade Notes
- Install Moveable `3.2.0`. No migration. Hosts that leave the hook unset keep built-in-only behavior. Hosts that set `use_builtin_access = false` still let the hook decide alone.

## [3.1.0] - 2026-10-08

### Added
- Customer move-dialog, flash, helper, and user-facing error copy uses Rails I18n under `recording_studio.moveable.*`. The gem ships English only in `config/locales/en.yml`.
- Dummy app adds Recording Studio Internationalization (dummy only) with a French locale file covering every engine key.

### Changed
- Success flash key moves from `recording_studio_moveable.moveables.update.notice` to `recording_studio.moveable.flashes.moved`. A host override of the old key still wins.
- Dummy pins FlatPack `v0.1.209`. Destination and workspace pickers pass `empty_text` so I18n empty-state copy shows.
- Pin development and dummy bundles to RecordingStudio `v4.2.2` / tag `v4.3.0`.
- Pin development and dummy bundles to RecordingStudioAccessible `v0.11.1`.
- Upgrade the dummy app to Accessible `0.11`: string `role` values, `depends_on_recording_id`, access invitations, first-owner `bootstrap_owner_access!`, and later grants through `RecordingStudioAccessible.grant_access`.

### Upgrade Notes
- Install Moveable `3.1.0`. No migration. This is a minor release: the old notice key still works as a fallback, so hosts that overrode it are not silently broken.
- Copy `recording_studio.moveable.*` into host locale files for other languages.
- Helper override `recording_studio_moveable_root_label` and host I18n overrides still win over locale defaults.
- Recording and folder names stay data and are not translated.
- Support's HEAD gemspec pins `recording_studio_moveable ~> 3.0`, which includes `3.1.0` (`>= 3.0` and `< 4.0`). It does not exclude this version.

## [3.0.1] - 2026-09-02

Cloud Agent Builds match RecordingStudio_billing v0.9.13.

### Added
- Tracked `.cursor/` boot files: `environment.json`, `install.sh`, `fetch-skills.sh`, and `start.sh`.
- `test/cursor_install_test.rb` plus a dummy boot-files test that environment terminals point at `test/dummy`.
- [Cursor skills in Cloud Agents](docs/cursor-skills.md).

### Upgrade Notes
- No host or schema changes. Rebuild the Cloud Agent environment with Draft off so Build loads the pack.

## [3.0.0] - 2026-08-21

### Breaking
- Require RecordingStudio `~> 4.2` and RecordingStudioAccessible `~> 0.6`, dropping compatibility with RecordingStudio 3.x / Accessible 0.3–0.5.
- Host apps enable Moveable with keyword-only `RecordingStudio::Capabilities::Moveable.to(allow_cross_root: ...)`, which wraps `RecordingStudio::Capabilities.include_for(:movable, **options)`.
- Positional destination types on `.to` still raise. `.enabled` is now an alias of `.to`.
- Host apps must install RecordingStudio 4's harden / unique-root indexes and configure Accessible `access_actor_types` before granting access.

### Changed
- Pin development and dummy bundles to RecordingStudio `v4.2.0`, Accessible `v0.6.0`, and FlatPack `v0.1.129`.
- Dummy Tailwind `@source` globs scan vendored Flatpack and RecordingStudio templates so demo CSS compiles.
- Default full-page move screens to RecordingStudio's `recording_studio/default_layout`.
- Defer the optional RecordingStudio API dummy integration until that gem declares RecordingStudio `~> 4.2`. The Moveable API adapter remains and still registers when the API engine is loaded.

### Upgrade Notes
- See [docs/recording_studio_moveable/UPGRADING.md](docs/recording_studio_moveable/UPGRADING.md) for the RecordingStudio 4.2 path.
- Stay on Moveable `2.1.x` while remaining on RecordingStudio 3.

## [2.1.1] - 2026-08-05

### Changed
- Upgrade the dummy application and optional integration documentation to RecordingStudio API 0.2.0.
- Use RecordingStudio API's gem-owned, authenticated Scalar documentation surface in the dummy application.
- Register Moveable's action independently on public and named API 0.2.0 surfaces and filter named-route keys.

## [2.1.0] - 2026-07-29

### Added
- Optional `RecordingStudio::Moveable::API` integration that registers a move action for RecordingStudio API clients.
- API action documentation and dummy application coverage, including Scalar API reference navigation.

## [2.0.0] - 2026-06-05

### Breaking
- Require RecordingStudio `~> 3.0` and RecordingStudioAccessible `~> 0.3`, dropping compatibility with RecordingStudio 2.x.

### Changed
- Replace legacy Accessible child setup with RecordingStudio 3 capability enablement.
- Use `RecordingStudioAccessible.grant_access` in dummy setup and tests.
- Update installation, configuration, and upgrade documentation for RecordingStudio 3 capability setup.

## [1.0.0] - 2026-06-02

### Changed
- Require RecordingStudio core V2 and use core recordable hierarchy declarations for move parent validation.
- Replace `Moveable.to(...)` destination configuration with `Moveable.enabled(...)`.
- Use core root-recording helpers in dummy setup and move logic.

### Removed
- Removed Moveable-owned destination parent definitions from capability options.
- Removed support for positional destination arguments on `Moveable.to(...)` and `Movable.to(...)`.

## [0.1.0] - 2025-12-04

### Added
- Initial release
- Rails mountable engine structure
- PostgreSQL with UUID primary keys support
- TailwindCSS v4 integration
- GitHub Codespaces devcontainer configuration
- Docker Compose setup with PostgreSQL and Redis
- Install generator for host applications
- Comprehensive README and documentation
- Basic test suite with Minitest

[Unreleased]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.2.0...HEAD
[6.2.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.1.1...v6.2.0
[6.1.1]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.1.0...v6.1.1
[6.1.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.0.3...v6.1.0
[6.0.3]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v5.0.0...v6.0.0
[5.0.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v4.2.0...v5.0.0
[4.2.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v4.1.1...v4.2.0
[4.1.1]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v4.1.0...v4.1.1
[4.1.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v4.0.2...v4.1.0
[4.0.2]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v4.0.1...v4.0.2
[3.4.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v3.2.0...v3.3.0
[3.2.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/3.1.0...3.2.0
[3.1.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/3.0.1...3.1.0
[3.0.1]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/2.1.1...3.0.0
[2.1.1]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v1.0.0...2.0.0
[1.0.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/bowerbird-app/RecordingStudio_moveable/releases/tag/v0.1.0
