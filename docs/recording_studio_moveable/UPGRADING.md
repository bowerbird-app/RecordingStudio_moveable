# Upgrading RecordingStudio Moveable

## Upgrading to Moveable 6.2.0

Moveable 6.2.0 keeps the 6.1 move API. There is no Moveable migration. Development and the dummy pin RecordingStudio `v7.17.0` (`~> 7.17`), Accessible `v0.71.0` (`~> 0.71`), Trashable `v1.3.4` (`~> 1.3`), Metrics `v0.12.0` (`~> 0.12`), Icons `v0.6.0` (`~> 0.6`), FlatPack `v0.5.42` (`~> 0.5`), and dummy Internationalization `v0.4.0` (`~> 0.4`). The dummy also pins Logs `v0.9.0`, API `v1.33.0`, Admin `v2.34.1`, Orderable `v0.12.4`, Cache `v0.11.0`, Attachable `v0.49.2`, Site Settings `v0.7.1`, Oauth `v0.30.0`, and MCP `v0.58.0`. The published ranges stay RecordingStudio `>= 7.0`, `< 8.0`, Accessible `>= 0.44.0`, `< 1.0`, and FlatPack `>= 0.1.331`. Runtime of the published gem is unchanged.

Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not. This dummy does not copy those three.

```ruby
gem "recording_studio_moveable", "~> 6.2"
```

## Upgrading to Moveable 6.1.1

Moveable 6.1.1 keeps the 6.1 move API. There is no migration.

When the host also loads `recording_studio_mcp` `>= 0.45`, `~> 0.45`, include the move tool on the MCP server:

```ruby
RecordingStudioMcp.register_server(:public, api: :public) do
  include_tools(*RecordingStudioMoveable::McpCopy.tool_names)
end
```

`RecordingStudioMoveable::McpCopy.tool_names` lists one tool for each type with `:movable` enabled. The name comes from `RecordingStudioMcp::ToolName.call(type_name, :move)`. `PressKit` is `move_press_kit`. `Page` is `move_page`. There is no shared `move` tool. A type without `:movable` is absent. Installing the gem does not enable `:movable`. `destination_id` is the new parent. `parent_id` and `new_parent_id` stay aliases. Register each recordable type with `RecordingStudioMcp.register_type`. Do not include `capability_action` on that server for this action. A server that still includes `capability_action` can list it beside the named move tools. Hosts that do not load MCP keep the UI and the HTTP action only. This gem does not depend on `recording_studio_mcp`.

## Upgrading to Moveable 6.1.0

Moveable 6.1.0 keeps the 6.0 move API. There is no Moveable migration. Development and the dummy pin RecordingStudio `v7.8.0` (`~> 7.8`), Accessible `v0.56.0` (`~> 0.56`), Trashable `v1.2.3` (`~> 1.2`), Metrics `v0.10.0` (`~> 0.10`), Icons `v0.5.0` (`~> 0.5`), FlatPack `v0.2.0` (`~> 0.2`), and dummy Internationalization `v0.3.1`. The published ranges stay RecordingStudio `>= 7.0`, `< 8.0`, Accessible `>= 0.44.0`, `< 1.0`, and FlatPack `>= 0.1.331`.

Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not. This dummy does not copy those three.

flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.

```ruby
gem "recording_studio_moveable", "~> 6.1"
```

## Upgrading to Moveable 6.0.3

Moveable 6.0.3 keeps the 6.0 move API. There is no Moveable migration. Development and the dummy pin RecordingStudio `v7.7.1`, Accessible `v0.54.1` (`~> 0.54`), Trashable `v1.2.1`, Metrics `v0.9.2`, Icons `v0.4.2`, FlatPack `v0.1.378`, and dummy Internationalization `v0.3.1`. The published ranges stay RecordingStudio `>= 7.0`, `< 8.0` and Accessible `>= 0.44.0`, `< 1.0`. Accessible `0.54` requires RecordingStudio `>= 7.7.0`.

Hosts that install RecordingStudio 7.7 MUST run these core migrations before booting:

1. `20261116230000_add_recording_studio_recordings_root_type_creation_index` (RecordingStudio 7.4)
2. `20261117120000_enforce_recording_studio_recording_root_invariant` (RecordingStudio 7.5)
3. `20261117200000_replace_recording_studio_recordings_root_index` (RecordingStudio 7.7)

This dummy does not copy those three.

```ruby
gem "recording_studio_moveable", "~> 6.0"
```

## Upgrading to Moveable 6.0

Moveable 6.0 removes the template hook registry and service base. There is no migration. `move_to!` is unchanged.

```ruby
gem "recording_studio_moveable", "~> 6.0"
```

1. Delete references to `RecordingStudioMoveable::Hooks`, `RecordingStudioMoveable::Services::BaseService`, `RecordingStudioMoveable::Services::ExampleService`, and `RecordingStudioMoveable.configuration.hooks`.
2. Register hooks on `RecordingStudio.configuration.hooks`. Inherit host services from `RecordingStudio::Services::BaseService`.
3. Stop reading `:hooks_registered` from `RecordingStudioMoveable.configuration.to_h`.

## Upgrading to Moveable 5.0

Moveable 5.0 requires RecordingStudio `>= 7.0`, `< 8.0` and RecordingStudio Accessible `>= 0.44.0`, `< 1.0`. There is no Moveable migration.

```ruby
gem "recording_studio", ">= 7.0", "< 8.0"
gem "recording_studio_accessible", ">= 0.44.0", "< 1.0"
gem "recording_studio_moveable", "~> 5.0"
```

1. Create a root with `RecordingStudio.create_root_recording!(recordable, actor:)`. `RecordingStudio.root_recording_for(recordable)` returns the existing root, or `nil`.
2. Set `RecordingStudio.configuration.authorize_write`. Writes need an actor.
3. `move_to!` still locks with `RecordingStudio.lock_for_move!` and retries `RecordingStudio::MoveConflict` up to 5 times. Core 7 raises `RecordingStudio::SlotTaken` from that lock when the moved type is declared single under the destination parent and another row already occupies it. Moveable does not declare a single child, so a normal move keeps the 6.11 lock path.

## Upgrading to Moveable 4.2

Moveable 4.2 requires RecordingStudio `>= 6.11.0`. Moves take their locks with `RecordingStudio.lock_for_move!` and retry `RecordingStudio::MoveConflict` up to 5 times. There is no Moveable migration. Hosts already on RecordingStudio 6.11 have `recording_studio_events.root_recording_id`. The dummy app copies core's 6.9 migration so it boots.

```ruby
gem "recording_studio", ">= 6.11.0"
gem "recording_studio_moveable", "~> 4.2"
```

1. Run core's migrations (`bin/rails db:migrate`, or `recording_studio:migrations` on a fresh install) before booting app code that writes events.
2. An exhausted move conflict redirects with the flash `recording_studio.moveable.flashes.tree_changed` ("The tree changed, please try again"). The API move action returns 409 with the API error payload (`error.code` `conflict`).
3. A cycle or a chain deeper than 1000 raises `RecordingStudio::TreeWalkError` from core. Moveable does not catch it.

## Upgrading to Moveable 4.1.1

Moveable 4.1.1 drops the unused public layout view `app/views/layouts/recording_studio_moveable.html.erb`. Full-page move screens still wrap through `recording_studio_layout` (core default layout unless you set `config.layout`). Dummy Internationalization is tagged `v0.2.1`. No migration.

```ruby
gem "recording_studio_moveable", "~> 4.1"
```

## Upgrading to Moveable 4.0

Moveable 4.0 requires RecordingStudio `>= 6.1.0` and FlatPack `>= 0.1.315`. `config.full_page_layout` is gone. See `MIGRATION_NOTES.md` for the host steps.

```ruby
gem "recording_studio_moveable", "~> 4.0"
```

1. Set `RecordingStudioMoveable.configuration.layout` instead of `full_page_layout`. `nil` follows `RecordingStudio.configuration.layout`, then `"recording_studio/default_layout"`.
2. Remove `RecordingStudio::UsesDefaultLayout` and any hard-coded `layout "recording_studio/default_layout"`.
3. Put full-page titles in `content_for :title` and `content_for :subtitle`. Use `flat_pack_page_nav` for back and close, and `register_page_nav` for page actions.
4. Load FlatPack stylesheets before Tailwind.

Move authorization, descendant protection, and the hierarchy transaction are unchanged.

## Upgrading to Moveable 3.4

Moveable 3.4 finishes i18n wave 2 leftovers (boot-order host override guard, locales load-path scan, legacy notice coverage). No migration. English output is unchanged from 3.3.x. `Copy.t` does not inject English defaults; missing keys still surface I18n “Translation missing” when no fallbacks are configured.

```ruby
gem "recording_studio_moveable", "~> 3.4"
```

1. Override copy by defining the same `recording_studio.moveable.*` keys in the host's `config/locales`. The engine does not append its own `i18n.load_path`.
2. The legacy flash key `recording_studio_moveable.moveables.update.notice` remains deprecated and still wins when present.
3. Do not add `RecordingStudio_Internationalization` to this gem. Add it on the host when you want a language selector.

Recording and folder names stay untranslated.

## Upgrading to Moveable 3.3

Moveable 3.3 hardens host locale overrides for Rails 8.1. No migration.

```ruby
gem "recording_studio_moveable", "~> 3.3"
```

1. Override copy by defining the same `recording_studio.moveable.*` keys in the host's `config/locales`. The engine does not append its own `i18n.load_path`.
2. The legacy flash key `recording_studio_moveable.moveables.update.notice` is **deprecated**. It still wins when present; new overrides should use `recording_studio.moveable.flashes.moved`.
3. Do not add `RecordingStudio_Internationalization` to this gem. Add it on the host when you want a language selector.

Recording and folder names stay untranslated.

## Upgrading to Moveable 3.1

Moveable 3.1 adds Rails I18n for customer-facing move copy. No migration. This is a minor release because the old success-flash key still works.

```ruby
gem "recording_studio_moveable", "~> 3.1"
```

1. Copy `recording_studio.moveable.*` from this gem's `config/locales/en.yml` into the host's `config/locales/<locale>.yml` for every language you offer.
2. Leave `recording_studio_moveable_root_label` and any host I18n override as they are. Those still win over locale defaults.
3. If the host overrode `recording_studio_moveable.moveables.update.notice` (deprecated), that string still shows. New overrides should use `recording_studio.moveable.flashes.moved`.
4. Do not add `RecordingStudio_Internationalization` to this gem. Add it on the host when you want a language selector.

Recording and folder names stay untranslated.

## Upgrading to Moveable 3.0 / RecordingStudio 4.2

Moveable 3.0 requires RecordingStudio `~> 4.2` and Accessible `~> 0.6`. The host verb is now keyword-only `.to`, which wraps core's enablement factory. Move behavior itself is unchanged: destination parent types still come from core declarations, and Moveable still owns same-root / cross-root rules, authorization, UI, and move event logging.

### Dependency bump

```ruby
gem "recording_studio", "~> 4.2"
gem "recording_studio_accessible", "~> 0.6"
gem "recording_studio_moveable", "~> 3.0"
gem "flat_pack", github: "bowerbird-app/flatpack", tag: "v0.1.198"
```

Stay on Moveable `2.1.x` if the host must remain on RecordingStudio 3.

### Switch to the `.to` host verb

```ruby
class RecordingStudioPage < ApplicationRecord
  recording_studio_recordable \
    label: "Page",
    root: false,
    allowed_parent_types: ["Workspace", "RecordingStudioFolder"]

  include RecordingStudio::Capabilities::Moveable.to(allow_cross_root: true)
end
```

`.to` is a thin wrapper around `RecordingStudio::Capabilities.include_for(:movable, **options)`. Installing the gem still does not enable `:movable` on any type. Parent rules stay on `recording_studio_recordable`.

`.enabled(...)` remains as an alias of `.to`. Positional destination types still raise:

```ruby
include RecordingStudio::Capabilities::Moveable.to("Workspace", "RecordingStudioFolder")
```

### RecordingStudio 4 host steps

1. Run `bin/rails generate recording_studio:migrations` and `bin/rails db:migrate` so the harden / unique-root indexes are installed.
2. Replace any reliance on Recording's old implicit newest-first order with `.recent` or an explicit `order:`.
3. Keep Event history append-only; use SQL `delete_all` for intentional purges.
4. Configure Accessible actor allowlisting before creating new grants:

```ruby
RecordingStudioAccessible.configure do |config|
  config.access_actor_types = ["User"]
end
```

### Optional API

Moveable still registers an optional `move` action when `recording_studio_api` is present. Re-enable that engine in host apps only after API declares RecordingStudio `~> 4.2`. Until then, keep Moveable UI and Accessible authorization as the supported path.

Full-page move screens now default to `recording_studio/default_layout`. Set `RecordingStudioMoveable.configuration.full_page_layout` if you still need a host shell.

---

# Upgrading RecordingStudio Moveable for RecordingStudio 3

The RecordingStudio Moveable 2.x line targets RecordingStudio core V3. Moveable no longer defines destination parent types.

## What changed

- RecordingStudio core owns structural hierarchy through `recording_studio_recordable`.
- Moveable owns move behavior, cross-root opt-in, self/descendant protection, authorization integration, destination UI, and move event logging.
- Destination UI uses core allowed-parent declarations, then applies Moveable same-root/cross-root rules, self/descendant protection, and authorization filtering.
- The move write path calls `RecordingStudio.assert_parent_allowed!`, so core hierarchy validation is enforced before hierarchy fields are updated.
- Root recordables should be created through `RecordingStudio.root_recording_for(recordable)`.

## Replace positional `Moveable.to(...)`

Before:

```ruby
class RecordingStudioPage < ApplicationRecord
  include RecordingStudio::Capabilities::Moveable.to(
    "Workspace",
    "RecordingStudioFolder",
    allow_cross_root: true
  )
end
```

After (Moveable 3 / RecordingStudio 4.2):

```ruby
class RecordingStudioPage < ApplicationRecord
  recording_studio_recordable \
    label: "Page",
    root: false,
    allowed_parent_types: ["Workspace", "RecordingStudioFolder"]

  include RecordingStudio::Capabilities::Moveable.to(allow_cross_root: true)
end
```

`allow_cross_root:` remains Moveable-specific. Destination and parent types must be declared only in core `recording_studio_recordable allowed_parent_types:`.

## Root declarations

Apps must define declarations for every configured recordable type:

```ruby
class Workspace < ApplicationRecord
  recording_studio_recordable label: "Workspace", root: true, allowed_parent_types: []

  RecordingStudio.enable_capability(:accessible, on: self)
end
```

Create or find root recordings with:

```ruby
RecordingStudio.root_recording_for(workspace)
```

Do not bypass core root eligibility with direct `RecordingStudio::Recording.create!` calls for root recordables.

## Removed API

These calls are no longer supported:

```ruby
include RecordingStudio::Capabilities::Moveable.to("Workspace", "RecordingStudioFolder")
include RecordingStudio::Capabilities::Moveable.to("Workspace", "RecordingStudioFolder", allow_cross_root: true)
include RecordingStudio::Capabilities::Movable.to("Workspace", "RecordingStudioFolder")
```

Positional `.to` raises an `ArgumentError` explaining that destination parent types moved to core declarations and callers should use keyword-only `Moveable.to(allow_cross_root: ...)`.
