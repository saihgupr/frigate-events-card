# Changelog

## [Unreleased]
- Added: **Optional snapshot timestamp overlay** - `show_timestamp` sets whether the event details modal shows Frigate's timestamp overlay on its snapshot. It defaults to `true`, so nothing changes unless you set `show_timestamp: false`.

## [2.8.0.1] - 2026-12-09
- Fixed: **Gallery no longer stays on old events** — the gallery asked Frigate only for events that already had a snapshot. Frigate sets `has_snapshot` only once a snapshot is written, so newer detections could be filtered out and the tiles stayed on older events while notifications and the Timeline, which never filtered, kept moving. The gallery now loads the newest events and falls back to the event thumbnail when there is no snapshot. The offline freeze that keeps tiles from flashing is also limited to 60 seconds now, so a `sensor.frigate_status` stuck on unavailable can no longer stop refreshes for good.
- Fixed: **Add mask now says when the integration is too old** — Frigate Temporary Mask 1.1.0 cannot create a mask from a camera and polygon without an event, so the button only produced `Could not add the mask.` The card now reads the mask sensor, blocks Add mask until the integration is 1.2.0 or newer, and shows a Marketplace update notice; a rejected save also repeats those instructions instead of the generic error.

## [2.8.0] - 2026-12-03
- Added: **Add masks without an event** — the mask editor now has an **Add mask** button. Pick a camera, drag the starting rectangle over its live snapshot, set labels and a duration, and save. The card creates the mask id and calls `frigate_temp_mask.add_mask` with the polygon, so no event is needed. The integration's `add_mask` action now accepts a manual mask (`camera` + `polygon`, optional `label`, no `event_id`) and generates a `manual-<timestamp>` id. Requires **Frigate Temporary Mask 1.2.0** or newer.
- Added: **Configurable default timeline playback rate** — `timeline_default_playback_rate` sets the speed the Timeline opens at (`0.5` through `4096`; `'4x'` is also accepted), defaulting to `1`. Clicking the speed readout still resets playback to `1x`.
- Added: **Timeline timestamp sync config** — `timeline_sync_offset` shifts the clock mapping by a few seconds so the displayed time lines up with the visible frame on recordings that start slightly early or late. Accepts `-3`, `-3s`, or `'+2.5s'`, applies to the time badge and every seek, and has no UI controls.
- Changed: **Temp mask menu is now Manage Masks** — the event and live-feed context menus say **Manage Masks**, and the modal title and docs follow it.
- Fixed: **Mask toasts now say when Frigate restarts** — on Frigate 0.18+ the card used `supports_dynamic_toggle` for the add toast and said only `Mask applied.`, even though a new mask still saves the config with `save_option=restart`. `add_mask` now reports whether it restarted Frigate, so applying a mask says `Mask applied. Frigate is restarting.`, and editing one says `Mask updated. Frigate is restarting.` only when the polygon or label changed. Plain re-saves still say `Mask updated.` because they do not restart Frigate.
- Fixed: **`dedupe_window_seconds` compared seconds as milliseconds** — Frigate event `start_time` values are Unix epoch seconds, but the card multiplied the configured window by 1000, so only events starting within thousandths of a second counted as duplicates. The card now compares seconds, so near-simultaneous detections on the same camera and label actually collapse.
- Fixed: **Home Assistant WebRTC signaling** — the card now negotiates through HA's `camera/webrtc/offer` subscription (with `camera/webrtc/get_client_config` and candidate messages) and falls back to the legacy `camera/web_rtc_offer` on Home Assistant versions before 2024.11.
- Docs: **macOS Companion App WebRTC note** — the macOS app runs in WKWebView, which restricts WebRTC and local-network access; use a browser or an HTTPS PWA if the live feed does not play in the app. Updated timeline and mask screenshots.

## [2.7.4] - 2026-11-19
- Fixed: **Timeline events on Frigate 0.18 now start on the event** — 0.18 could begin a VOD chunk on the recording segment before the requested second. On 0.18+ the card starts the chunk on the event and uses the event thumbnail frame minus 2 seconds; 0.13 keeps the old behavior, and `timeline_event_seek_offset` still wins when set.
- Fixed: **Timeline markers are easier to click** — short events drew a ~3px bar, so clicks beside it hit the scrubber and skipped the event offset. The bars now have a wider invisible hit area.
- Fixed: **Stale modals no longer keep an old config** — an open Timeline or Mask Manager closes when the card re-renders, so editing the YAML takes effect on the next open.
- Improved: Quick jumps also move the window start, so the Start chip follows `-15m`, `-1h`, `-3h`, and `-12h`.

## [2.7.3] - 2026-11-17
- Fixed: **Temporary mask action from the iPhone and Apple Watch** — the mask buttons relied on `action_data` and `tag`, which iOS drops when an action is tapped on the Watch, so `frigate_temp_mask.add_mask` ran with an empty `event_id` and nothing was masked. The event id now travels inside the action identifier (`TEMP_MASK_24H:<event id>`) and the blueprint reads it back out, while `action_data` and `tag` are still used for older notifications.
- Fixed: **Duplicate mask calls on iOS** — a single tap fires both `ios.notification_action_fired` and `mobile_app_notification_action`. The blueprint now listens only to `mobile_app_notification_action`, so one tap no longer makes two `add_mask` calls, the second of which failed with a 502 while Frigate restarted.

## [2.7.2] - 2026-11-16
- Fixed: **Timeline quick jumps now use the current time** — `-15m`, `-1h`, `-3h`, and `-12h` moved relative to the playhead, so the same button landed in a different place depending on where the timeline was sitting. They now always jump to that amount before the current wall-clock time, and `Start of day` goes to the first footage from today.
- Improved: **Finer timeline skips** — the transport now uses `-1m`, `-30s`, `-10s`, `+10s`, `+30s`, and `+1m` instead of the coarse `±5m` buttons, so it is easier to nudge a few seconds without overshooting.
- Added: **Editable start time** — the hour and minute values in the Start picker can be typed directly, with a one-click AM/PM toggle. The steppers still work.
- Improved: **Timeline controls restyled** — the Start and Window controls, scrubber, transport, and speed stepper now sit in grouped tonal panels that match the dashboard's rounded card language. The scrubber has a progress fill and a real round handle.
- Changed: **Timeline open defaults** — opening from an event now uses a 30-minute window on desktop while phone/tablet/TV keep 15 minutes. Opening without an event, such as from the live feed, starts with the last 24 hours.

## [2.7.1] - 2026-11-16
- Fixed: **Timeline Start time opened a native calendar** — the old `datetime-local` field is gone. A `Start` chip opens an in-card picker with day arrows, hour and minute steppers, and the quick jumps, so you can set an exact minute without a browser calendar popping up. The chip reads `Today 8:37 AM` or `Yesterday 11:39 PM` when the window crosses a day.
- Fixed: **Timeline skips stuck at the loaded chunk** — `-5m`, `-1m`, `-30s`, `+30s`, `+1m`, and `+5m` clamped at the start or end of the loaded VOD chunk, so `-1m` did nothing once the playhead reached video position 0. Skips now move by wall-clock time, shift the window and load the previous or next footage when needed, stop at now or the oldest recording, and keep paused playback paused.
- Improved: **Timeline controls polish** — the window row includes `2h` and `24h`, scrubber edge labels add `Today`/`Yesterday` across midnight, forward and back skips disable at the live edge or oldest footage, and the compact/TV picker expands inside the settings sheet instead of floating over it.
- Added: **Multiple object labels per temporary mask** — the Label field accepts comma-separated labels such as `person, dog`, and the same mask polygon is written under each label's Frigate filter. Discovery merges the copies back into one mask after a restart, and removing or expiring the mask removes every copy.
- Fixed: **Changing only a mask's label now rewrites Frigate config** — a label-only edit used to be mistaken for a duration-only update, so the new object type never reached Frigate. Label changes now force the config save and restart path.
- Fixed: **Grey play button on the TV live view** — Android WebView and TV Bro paint their default grey play button over a `<video>` that has no frame yet, and they ignore the page poster for WebRTC streams. The live video now stays hidden (showing the theme card background, white in light mode) until a real frame is playing, with a transparent poster as a fallback. Tapping the feed starts playback when the browser blocks autoplay.
- Fixed: **Event tiles lost their shadow in light mode** — only the empty placeholders had one, so the grid looked flat as soon as real snapshots loaded. Event tiles now use the same theme card shadow.
- Fixed: **Expired masks prune themselves again** — the integration was building `ServiceCall` objects by hand for every automatic removal (expiration timers, the 30-second sync prune pass, the config audit pass, and the card's "Prune expired" button). Home Assistant's `ServiceCall` now takes `hass` as its first argument, so those calls arrived with an empty payload and `remove_mask` bailed out at its empty-id guard, which is why an expired mask sat there until you removed it by hand. Internal callers now go through the removal helper directly, so masks that expire while Frigate is off get queued and then cleaned out of Frigate's config as soon as it comes back.
- Fixed: **Adopted masks can expire** — a mask adopted from Frigate's config (no persisted expiry) stayed marked as an orphan after you gave it a duration, so the prune pass always skipped it. Picking a finite duration now clears that flag.
- Added: **`event_click_action` option (issue #24)** — set which modal opens when clicking an event: `timeline` (default, current behavior) or `detail`. Takes precedence over legacy `timeline_on_click: false`, which keeps working as `detail` for backward compatibility.
- Fixed: **Empty event placeholders in light mode** — blank slots were hardcoded `#1c1c1c`, so they showed as black boxes on light themes. They now use `var(--ha-card-background, var(--card-background-color))` with the theme's card shadow, and the event row reserves shadow room internally (padding offset by negative margin) so the shadow isn't clipped and the 8px card gap is unchanged.
- Fixed: **TV timeline theater mode** — `is-tv` class is now actually emitted (was dead code falling back to compact), TV detection covers `TV Bro` with space plus Fire TV/BRAVIA/webOS/Tizen/Roku/CrKey and more, timeline video goes full-bleed on 16:9 1080p with overlay scrubber, settings open as a centered D-pad-friendly dialog instead of a phone bottom sheet, and opening an event on TV defaults to a 15-minute window like mobile (desktop keeps `timeline_default_window_hours`). Test with `?timeline_layout=tv`.
- Added: **Drag mask shapes and edges in the editor** — grab the polygon fill to move the whole mask at once (shape never distorts at frame edges), or grab an edge to slide it: vertical edges move left/right, horizontal edges move up/down, diagonal edges translate freely. Vertex pins, Expand/Shrink/Reset, and Escape-to-cancel all still work.
- Fixed: **Stale Frigate version cache across container swaps** — the integration now refreshes the cached Frigate version on sync, remove, and prune-all paths (with forced refresh) and updates the cache whenever `add_mask` detects the version from config, instead of keeping a stale version when switching between Frigate 0.13 and 0.18 containers.
- Fixed: **Preserve bounding box on polygon edits** — saving a polygon edit now derives and stores the bounding box from the polygon when no box was supplied, so the mask record keeps its geometry metadata.
- Added: **Testing version toggle** — when `testing: true`, `Ctrl+Opt+Cmd+D` toggles the version badge without editing Lovelace config. Persists in `localStorage` across refreshes. Independent of `debug`, so `debug: true` still shows the badge on every device even when the hotkey override is off.
- Fixed: **Freeze event gallery while Frigate is off** — when `sensor.frigate_status` is `unavailable`/`unknown`, the card keeps the last loaded events and skips the 10s poll, so boxes stay put instead of flashing in/out. Also keeps cached events if the API returns empty during the shutdown window, and no longer blanks the card to empty on load errors.
- Fixed: **Hide live view while Frigate is off** — suppresses any live-view error when `sensor.frigate_status` is offline (different browsers/report different messages, e.g. TV Bro vs Mac), so the live box stays put without unhelpful text. When online, all errors still show for debugging/setup.
- Fixed: **No blank flash on refresh** — the event grid renders placeholder boxes immediately while events load, instead of a blank loading space.
- Added: **Edit masks in the Temporary Mask Manager** — each active mask now has an Edit button opening an inline editor with a draggable-polygon preview over the camera snapshot, Expand/Shrink/Reset size controls, and a label field. Saving updates the mask geometry in Frigate via `add_mask`.
- Improved: `add_mask` service now converts normalized polygons to pixel coordinates when the target Frigate config uses the pre-0.14 list format. Previously, saving an edited mask on Frigate 0.13 wrote decimal coordinates the old Frigate can't parse, which prevented it from starting.
- Improved: `add_mask` service docs now list the `polygon` and `label` fields used by mask editing.
- Added: **Optional event deduplication (`dedupe_events`, issue #18)** — Frigate logs a separate event for every object it tracks, so two people walking up together produce two tiles of the same moment. Turning this on collapses events on the same camera and label whose start times fall within `dedupe_window_seconds` (default 5), keeping the earliest one. The card fetches extra events while deduplication is on so the gallery stays full, and the Timeline still shows every event.
- Fixed: **Timeline started on the lead-in instead of the action** — opening an event in the Timeline sought to Frigate's reported start time, which can be a few seconds before the object is actually visible in the recorded stream, so you waited through an empty scene. When `timeline_event_seek_offset` is not set, the Timeline now reuses `video_start_skip_seconds` (or `video_start_padding`), including per-label and per-zone maps, so it starts where your event clips start. Set `timeline_event_seek_offset: 0` to go back to Frigate's raw start time.

## [2.6.2] - 2026-10-27
- Added: **Mobile, tablet and TV timeline** — the timeline now picks a layout for the device: video first with the scrubber sitting under it on phones, a compact popup card on tablets, and D-pad friendly controls on Android TV and TVBro. Desktop is unchanged.
- Added: **Settings sheet on mobile** — start time, window presets and playback speed moved behind a gear button so the video gets the whole screen.
- Improved: **Tapping an event on a phone or tablet opens a 15-minute window**, so the event actually fills the scrubber. Desktop and TV keep `timeline_default_window_hours`.
- Improved: **The selected window preset is now obvious** — accent fill with white bold text instead of a card-coloured pill that vanished against the settings sheet.
- Improved: iPad and other touch devices reliably get the mobile layout, including the HA companion app WebView and iPads with a trackpad attached.
- Fixed: **Scrubber track and mute button** — the track no longer disappears on iPad and older WebViews, and the mute button floats over the footage again instead of adding a black row under it. It now also honours `show_mute: false`.
- Fixed: **Tiny video on iPad** — Safari collapsed the player to a thumbnail; it now sizes from the video's own ratio at full card width.
- Fixed: Stray `}} />` text rendering under every event thumbnail.

## [2.6.1] - 2026-10-27
- Improved: **Timeline UI Redesign** — Modernized timeline player layout, scrubber track, event markers, and controls.
- Improved: **Temporary Mask Manager UI** — Redesigned mask management cards, countdown indicators, and polygon preview overlays.
- Added: **24-Hour Timeline Window Preset & Auto-Chunking** — Preset 24h window option with intelligent chunked loading to handle Frigate's nginx-vod playlist limits (~3h/1080 clips) and skip empty overnight gaps seamlessly.
- Fixed: **Timeline continuous playback on iOS Safari and the HA Companion App** — VOD HLS playlists and MP4 fallbacks are now signed with `authSig` before loading, so the Frigate integration's segment proxy no longer returns 401 Unauthorized. This also fixes timeline playback behind Nabu Casa/authenticated proxies on all browsers.
- Improved: Timeline window playback pages seamlessly through recordings, and seeking or clicking an event outside the loaded chunk loads the correct footage. Event marker loading now supports up to 500 events for wider windows.

## [2.6.0] - 2026-10-25
- Added: **Active Masks sensor** — `sensor.frigate_active_masks` diagnostic entity exposing the active mask count, mask details, pending-restart state, and detected Frigate version for dashboards and automations.
- Added: **Live mask previews** — the Mask Manager captures a fresh camera snapshot when opened and overlays each mask polygon, so you can see exactly what is currently being masked. Falls back to the event snapshot when no camera entity is available.
- Improved: **Temporary mask lifecycle** — expired and orphaned masks are now cleaned up reliably, including masks discovered after Frigate reconnects from an outage. Masks are retained across restarts, and per-mask duration changes apply without restarting Frigate.
- Improved: Thinner, cleaner mask polygon outlines in the Mask Manager previews.
- Improved: Timeline and Mask Manager integration is more resilient when opened from the live feed or an event's context menu.
- Fixed: `auth/sign_path` WebSocket calls now use the correct `expires` parameter (previously `expires_ticks` was rejected by Home Assistant), so signed snapshots and camera previews load reliably instead of showing the fallback background.
- Fixed: Temporary mask save, config, and duration errors, including the admin service input schema and Frigate 0.13/0.14/0.18 configuration formats.
- Security: Event deletion now goes through the admin-only `frigate_temp_mask.delete_event` service, `frigate_temp_mask` proxy views require authentication, hard-coded Frigate URL and camera fallbacks were removed, and event/mask details are rendered with `textContent` to prevent HTML injection.
- Note: Update the companion `custom_components/frigate_temp_mask` integration and restart Home Assistant to enable the new sensor and admin-only event deletion.

## [2.5.0] - 2026-10-08
- Fixed: Expired temporary masks are now removed when Frigate reconnects after being offline, including masks discovered in its configuration.
- Added: **Timeline & Continuous Playback (Frigate 0.13+ VOD)** — Stream continuous video recordings directly in a dedicated player with an interactive visual scrubber track, color-coded event markers, quick jump intervals (`-15m`, `-1h`, `-3h`, `-12h`, `Start of Day`), and variable playback speeds (up to 8x/16x).
- Added: **Click to Timeline Navigation** — Clicking an event thumbnail opens directly into the Timeline centered on the event's start time (`timeline_on_click: true`).
- Added: **Timeline Auto-Advance & Gapless Playback** — Reduced black flashes between clips and auto-advances smoothly across hour recording chunks.
- Added: **Audio Mute Controls** — Hover mute toggle button in both the live WebRTC camera feed and Timeline modal player (`show_mute`, `timeline_show_mute`), with WebRTC audio transceiver negotiation.
- Fixed: **Authenticated Thumbnail URLs** — Added Home Assistant `auth/sign_path` integration with client-side caching to resolve 401 Unauthorized errors for thumbnails and snapshots behind auth proxies.
- Added: **Dynamic Temporary False-Positive Masking v18+ Compatibility** — Support for Frigate 0.18+ dictionary configuration formats and robust mask lifecycle management.

## [2.4.0] - 2026-09-12
- Added: Right-click (desktop) and long-press (mobile/touch) context menu with **Delete Event** to permanently remove events, snapshots, and recordings from Frigate directly from the dashboard.
- Added: Dynamic Temporary False-Positive Masking — turn false alerts (parked vehicles, spiderwebs, shadows) into auto-padded polygon masks with a single click and customizable duration presets (1h to 7d or custom hours).
- Added: Live WebRTC Feed Mask Manager modal with active mask countdown timers, snapshot minimaps, polygon coordinates, and per-mask controls.
- Added: Companion Home Assistant integration (`custom_components/frigate_temp_mask`) with zero-downtime removals, mask extensions, and actionable notification blueprint.
- Fixed: Resolved cross-origin and proxy deletion failures by introducing `frigate_temp_mask.delete_event` service integration with automatic backend proxying.
- Improved: Live WebRTC CPU optimization — automatically halts stream decoding and WebRTC sessions when the dashboard tab or window is hidden or minimized, dropping GPU/media CPU usage to near 0%.
- Improved: Immediate local gallery pruning and modal dismissal when an event is deleted.

## [2.3.0] - 2026-08-11
- Added: Optional live WebRTC camera feed (`live_view: true` + `live_view_entity: camera.*`) rendered above the event gallery. Uses Home Assistant's native `camera/webrtc_offer` WebSocket protocol for a true continuous peer connection — no periodic refresh, no black-frame flash. Connection is gated by IntersectionObserver (opens when ≥10% of the card is visible, closes with a 10s grace period when the card scrolls out of view), and is fully torn down in `disconnectedCallback` with no leaked peer connections.
- Added: `live_view_aspect_ratio` config option (default `16 / 9`) to override the live feed container aspect ratio.
- Fixed: Fallback snapshot image to event thumbnail if snapshot disabled or missing.

## [2.2.0] - 2026-07-06
- Added: Vertical Grid Layout (`layout: grid`) supporting custom `grid_columns` and `grid_max_height` styles.
- Added: Details modal navigation buttons (◀/▶) and keyboard shortcuts (`ArrowLeft`/`ArrowRight`/`Escape`) to easily cycle through events.
- Added: `show_modal_navigation` config option (default: `false`) to toggle the visibility of the modal navigation arrows (keyboard navigation remains always-active).
- Added: `muted` config option (default: `true`) to toggle muted state on videos to ensure browser autoplay compliance.
- Improved: Grid layout placeholder padding is now automatically rounded up to the nearest multiple of `grid_columns` to keep the layout aligned.
- Improved: Modal navigation now updates the existing DOM container in-place rather than destroying and recreating it, completely eliminating background flashing.
- Improved: Visually centered Unicode triangle arrows within the modal navigation circular buttons.

## [2.1.61] - 2026-06-23
- Added: `show_bounding_box` configuration option (default: `true`) to allow toggling bounding boxes on event snapshots.
- Improved: Implemented dynamic snapshot cache-busting using the event's `end_time` to automatically load the finalized, clean snapshot when an active event completes.
- Developer: Integrated automatic live WebSocket resource updating directly into `deploy.sh`.

## [2.1.53] - 2026-06-21
- Changed: Enabled video clip playback by default (`video: true`).

## [2.1.52] - 2026-06-21
- Changed: Enabled show_duration by default to `false` in details modal config.

## [2.1.51] - 2026-06-21
- Changed: Enabled horizontal gallery scroll mode by default (`scroll: true`).

## [2.1.50] - 2026-06-21
- Improved: Adjusted details modal font size for both object label and event time to match at `20px` (using the time element as the guide).

## [2.1.49] - 2026-06-21
- Improved: Adjusted event time font size to `24px` in the details modal, matching the object label's font size on the left.

## [2.1.48] - 2026-06-21
- Added: `show_camera_name` (default: `true`) and `show_zones` (default: `true`) configuration options to allow optionally hiding the camera name and physical zones (locations) in the details modal.

## [2.1.47] - 2026-06-21
- Improved: Matched line spacing of the left column (label, camera, and accuracy) in the details modal with the right column (time, zones, and duration) by removing margin-bottom and applying a uniform line-height of 1.2 across all metadata elements.

## [2.1.46] - 2026-06-21
- Added: `show_description` config option (default: `true`) to optionally toggle visibility of GenAI event descriptions in the details modal.
- Improved: Reorganized the Configuration Options in the README into clean Basic and collapsible Advanced settings to make the list less daunting for new users.

## [2.1.44] - 2026-06-21
- Changed: Moved the optional accuracy score (e.g. `96%`) to render on Line 3 in the left column (directly under `Wyze Camera`) instead of the right column.

## [2.1.43] - 2026-06-21
- Changed: Moved the AI-generated description to the center area of the bottom metadata bar (between left and right metadata blocks).
- Improved: Center-aligned the description text and styled it to automatically wrap to multiple lines for a highly integrated look.

## [2.1.42] - 2026-06-21
- Improved: Increased font sizes of the object label (`24px`) and event time (`20px`) inside details modal for better visual prominence.
- Added: `show_accuracy` option (default `false`) to toggle rendering of accuracy score; when enabled, score is shown on the right side below the duration line.
- Added: `show_duration` option (default `true`) to toggle rendering of event duration (e.g. `9s` or `Ongoing`) on the right side.

## [2.1.41] - 2026-06-21
- Changed: Moved the detection accuracy percentage to the camera line (e.g. `Wyze Camera · 96%`) for a cleaner top-level header.
- Improved: Positioned the duration (e.g. `9s`) to be displayed clearly below the locations line.

## [2.1.40] - 2026-06-21
- Changed: Completely redesigned the details modal metadata section with a clean, text-only minimal layout.
- Removed: Emojis, borders, and background chip elements to prevent an over-designed "AI look".
- Improved: Unified layout into two baseline-aligned rows, utilizing middle dot (`·`) dividers for secondary inline metadata (e.g. `9s · Front A, Front B`).

## [2.1.39] - 2026-06-21
- Improved: Redesigned the event details modal metadata panel layout using a clean, modern grid.
- Added: Rounded chip badges with modern border borders/backgrounds for Time, Date, and Duration metrics.
- Added: Integrated category icons (📹 for Camera, 📍 for Zones) to enhance readability and visual alignment.

## [2.1.38] - 2026-06-21
- Added: `show_date` option (default `false`) to toggle date visibility in details modal.
- Fixed: Extracted detection score from `data.top_score` and `data.score` objects to resolve missing accuracy percentages in modern Frigate versions.
- Improved: Enforced hour formatting without leading zeroes (e.g. `5:35:54 PM`) and capitalized AM/PM string in event details modal.

## [2.1.37] - 2026-06-21
- Added: Display event date, detection score badge, and AI-generated description (if available) inside the event details modal popup.

## [2.1.34] - 2026-06-09
- Fixed: Completely hid the scrollbar in scrollable gallery mode for all modern browsers.

## [2.1.33] - 2026-06-09
- Fixed: Resolved an issue in scroll mode where placeholder tiles (black boxes) would fill the entire scroll limit at the end of the scrollable list when using `daily_clear_time`.

## [2.1.32] - 2026-06-09
- Added: `show_scroll_arrows` config option (default: `false`) to control the visibility of navigation arrows in scroll mode.

## [2.1.31] - 2026-06-05
- Added: Horizontal scrolling gallery mode via new `scroll` and `scroll_limit` config options. When enabled, `event_count` controls the number of visible thumbnails and hover-triggered navigation arrows appear on desktop.
- Fixed: Scrollbar is now hidden on all browsers (WebKit and Firefox) in scroll mode for a clean, native-feeling gallery.
- Fixed: Placeholder tile count no longer overflows the visible viewport in scroll mode, preventing excessive blank/black tiles at the end of the timeline.
- Improved: Compatibility with Home Assistant's Sections view — the card now uses proper grid layout options and spans full width correctly.


## [2.1.26] - 2026-05-06
- Changed: `video_on_hover` is now enabled (`true`) by default.
- Documentation: Removed non-functional options `show_camera`, `show_label`, and `show_timestamp` from the README.

## [2.1.25] - 2026-05-06
- Added: Example configuration section in README for advanced tracking settings.

## [2.1.24] - 2026-05-06
- Changed: Renamed `video_skip_seconds` configuration to `video_start_skip_seconds` for clarity.

## [2.1.23] - 2026-05-06
- Changed: `tracking_smoothing` default value is now `1.0` (smoothest).

## [2.1.22] - 2026-05-06
- Refactored: Re-implemented `tracking_smoothing` with a true moving-average time window over raw Frigate keyframes to provide a stable, soft glide motion instead of a single-frame exponential moving average.

## [2.1.21] - 2026-05-06
- Changed: Mapped `tracking_smoothing` config value from an exponential scale to a 0.0 - 1.0 range, where 1.0 is smoothest and 0.0 is rigid.

## [2.1.20] - 2026-05-06
- Documentation: Updated README with latest configuration options including `tracking_pan_delay` and `tracking_smoothing`.
- Changed: `tracking_pan_delay` now uses milliseconds for finer control.

## [2.1.19] - 2026-05-05
- Fixed: Corrected tracking synchronization logic by accounting for `video_start_padding` and `video_start_skip_seconds`. Tracking data now aligns perfectly with video playback time.
- Fixed: Resolved an issue where hierarchical configuration values (e.g., `car`, `person:front_driveway`) were not being correctly applied to video skip settings.
- Added: Re-implemented `_getConfigValueForEvent` to provide robust, hierarchical configuration lookups across all event-specific settings.
- Debug: Fixed debug overlay timestamps to accurately show relative tracking offsets.

## [2.1.17] - 2026-05-05
- Renamed `video_position_offset_x` back to `tracking_pan_delay` to correctly reflect its purpose as a temporal delay for tracking synchronization.
- Removed unused spatial offset terminology in favor of temporal delay.

## [2.1.16] - 2026-05-05
- Enhanced tracking synchronization with reciprocal key support (e.g., `zone:label` as well as `label:zone`).
- Added `tracking_smoothing` configuration to fine-tune camera responsiveness.
- Improved debug overlay with real-time playback synchronization data.
- Increased default tracking smoothing for better responsiveness.

## [2.1.14] - 2026-05-05
- Replaced `tracking_pan_delays` with more flexible `video_position_offset_x` configuration.
- Supported hierarchical offsets: `label:zone`, `label`, `zone`, and `default`.
- Optimized "Lazy Tracking" comfort zone to 20% to further reduce jitter.

## [2.1.13] - 2026-05-05

### Added
- Feature: Added `tracking_pan_delays` configuration option. Allows specifying a delay in seconds before auto-tracking pans start for specific object types or zones (e.g. `front_driveway:car: 2`). This helps sync the pan with the video when Frigate's detection data is ahead of the video stream.
- Feature: Implemented "lazy tracking" for hover video crops. The view now stays static as long as the tracked object remains within a 20% comfort zone, reducing unnecessary camera movement and jitter.

## [2.0.2] - 2026-04-28

### Added
- Feature: Added `debug` configuration option to display the card version number above snapshots for troubleshooting.

## [2.0.1] - 2026-04-28

### Fixed
- Fixed: Chrome compatibility for hover animations by prioritizing MP4 sources and ensuring explicit muted properties.
- Fixed: Hover flicker issue in some browsers by adding `pointer-events: none` to the overlay video.
- Fixed: Special characters and spaces in camera names/ids are now correctly handled via URL encoding.
- Feature: Officially added `video_on_hover` to the configuration schema.

## [2.0.0] - 2026-04-27

### Added
- Feature: Made hover video playback its own separate configuration option (`video_on_hover: true`), allowing users to play videos on rollover independently of the main `video` setting.
- Feature: Added `reverse` option to configuration to render events right-to-left.
- Feature: Added `offset` option to configuration to skip the latest `<number>` events.
- Feature: Added proper support for viewing video clips from events natively within the browser, falling back between HLS streams (`.m3u8`) and direct MP4 clips depending on browser compatibility (e.g. Safari vs Chrome).

### Fixed
- Fixed Safari failing to play Frigate video clips due to strict byte-range request requirements by implementing an HLS (`master.m3u8`) fallback stream directly from the Frigate Integration.

### Removed
- Removed the debug version tag overlay from the top right corner of the card.
