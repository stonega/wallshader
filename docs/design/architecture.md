# Architecture

Wallshader is a standalone GNOME app. GJS ES modules own the GTK 4/libadwaita
interface, persistence, file dialogs, and wallpaper settings. There is no web app
framework, Electron process, or network service.

Native UI text uses a gettext domain initialized before widgets are constructed.
Shared catalog metadata retains canonical English strings and is translated only
for presentation; shader parameters, stored names, and exported code stay lossless.
The renderer bundle includes its own catalogs. See
[translation maintenance](../implementation/translations.md) for the extraction,
installation, and contributor workflow.
The app menu's native Preferences dialog lists installed translations by their
own names, with System Default and English always available. The saved choice
is loaded before UI construction on the next launch; changing it does not
restart the app or desktop playback.

## Interface

The artwork carries the visual identity. Adwaita supplies the system font,
window colors, controls, and accent. The collection and preview occupy the main
pane; a trailing inspector holds composition and wallpaper apply controls. Below 880 px,
the inspector becomes an overlay. A palette icon in the header toggles the
Customize inspector, with the tooltip “Customize wallpaper.” Labels are left
aligned, the preview follows the output aspect ratio, and the gallery uses two or
three columns. Gallery rows
stay at their natural height so surplus vertical space does not stretch the cards.
Gallery thumbnails in All and its category filters show each template's first
**Original** preset. The All split button returns to the complete gallery when
clicked; its right arrow offers Effects, Image Filters, and Logo Animations,
matching [Paper's catalog](https://shaders.paper.design/).
Favorites and Recent are separate views with cards for exact preset configurations;
each card places its preset name at the right of the title row. Kitty entries in
Recent show its logo beside the shader title. The tab row scrolls horizontally
when needed, and switching views
retains the current search. Selected gallery and
preset tiles use accent-colored label text as their selection indicator.
The preview header shows the wallpaper name followed by Save Preset, Export PNG (an image icon),
Copy Settings (a share icon), Reset Changes,
and favorite icon buttons, without a subtitle. Play/pause sits inside the preview's
bottom-left corner on a circular black background at 60% opacity. The presets and
saved configurations sit directly below the preview in the main pane, above the
collection, with no intervening status toolbar or visible grid heading.
Save Preset uses the supplied disk artwork with the existing 2.5-unit stroke weight
as a named symbolic icon. Its outline is expanded to filled paths for GTK 4.14 compatibility, so it
inherits widget foreground colors in light, dark, and high-contrast appearances.
The wallpaper apply control is a native split button: its main area applies to the
selected destination, and its right arrow opens a Desktop/Kitty menu. The
destination persists across app restarts. The Wallpaper Settings icon sits in a
circular 44 × 44 px button, vertically centered to the right of the apply button.
It opens an adaptive native dialog for wallpaper mode, animation frame rate,
rendering mode, desktop playback controls, and output resolution. Desktop controls
are hidden for Kitty. A shared restoration section always offers separate
**Restore Desktop Wallpaper** and **Restore Kitty Background** buttons, regardless
of the selected destination. Each is enabled only when its previous background
is available; desktop restoration stops animation before restoring GNOME settings.
The dialog retains
its selections when closed and reopened during the same app session. Wallpaper mode
defaults to Animated shader when the app opens.

The palette uses Adwaita's window background, foreground and accent with neutral
text; the initial artwork uses midnight `#171346`, violet `#6456C8`, sky
`#A1CEE8`, and lilac `#E4AFE5`. System colors remain authoritative in light and
dark appearances. This keeps visual emphasis on actual shader output.
Favorited stars in the preview header and original gallery cards use yellow
`#F5C211`. Favorites keep preset snapshots, so later edits do not change them.

## Rendering

`src/renderer/renderer.js` imports all 30 original Paper shader strings, their
helpers, and ShaderMount. Bun bundles these into a local IIFE.
WebKitGTK 6.0 renders only the canvas; all buttons, thumbnails, dialogs and
controls are native GTK widgets. GJS cannot directly call the OpenGL entry points
needed by Gtk.GLArea without an additional native library. Using Paper's existing
WebGL 2 renderer preserves shader behavior and avoids a separate GLSL port.

Before WebKit launches, `Preview` defaults `WEBKIT_SKIA_ENABLE_CPU_RENDERING` to
`1`. WebKit's Skia GPU painting path reproduced triangle-shaped gaps in animated
previews on the tested WebKitGTK 2.52 / GTK 4.22 stack. Skia rasterizes page content
on the CPU with this setting; WebGL shaders, WebKit compositing and GTK's renderer
remain accelerated. WebKit controls 2D canvas acceleration separately and can
still accelerate it with Skia CPU painting; frequent pixel reads can instead use
an unaccelerated canvas. Image preprocessing retains Paper's JavaScript and
2D canvas operations. The wallpaper page has a static background around the WebGL
canvas. The same initialization covers editor and desktop windows. An explicit
environment override is honored for editor comparisons. For desktop windows, the
extension sets this variable explicitly to `1` for Compatibility (the default) or
`0` for GPU (experimental), before launching GJS/WebKit. Both modes leave WebGL
enabled; selecting GPU permits Skia GPU painting and cannot guarantee hardware
acceleration on an unsupported driver. See the
[rendering incident notes](../../postmortem/2026-09-15-renderer-flicker.md).

`Preview` sends validated state through WebKit's JavaScript API and receives
JSON results through a named UserContentManager handler. A request queue serializes
selection, thumbnail, and full-resolution capture work. Captures use a temporary ShaderMount
at the requested physical size, with the live frame's animation time or an explicit
frame for the animated wallpaper's static background. Resources
and WebGL contexts are disposed after each capture. The preview is capped at 1080p; export is capped
at 35,389,440 pixels. PNG decoding is checked before files or settings are written.

The renderer uses a restrictive content security policy and rejects navigation
away from its bundled page. Startup errors and terminated WebKit processes are
visible in the preview. The application works offline after building.

The optional debug panel is a native GTK overlay on each live desktop wallpaper.
The app preview stays unchanged. While enabled on the desktop, a separate rAF
observer samples Paper's public frame time and posts diagnostics to GJS once per
second. It does not alter the playback loop
or capture canvas. Disabling it cancels both the observer and reporting timer.
The canvas row shows its physical dimensions and the renderer's current pixel
budget in megapixels, including changes to the applied output resolution.
Observed FPS describes changes seen by WebKit, not GPU or compositor timing.
The saved `debugInfo` preference defaults to false; the desktop watches the config
directory for atomic state-file replacements so toggling it requires no wallpaper
apply, Shell protocol change, or renderer restart. The watch is cancelled on exit.

Captures size the temporary canvas in physical pixels and draw with `setFrame`
synchronously, before its resize observer runs. They do not depend on animation
callbacks, which WebKit can suspend when a window is obscured. This also keeps PNG
dimensions independent of the desktop's display scale.

The displayed canvas uses an unpreserved WebGL drawing buffer, without multisample
antialiasing or a depth buffer. Paper draws a fullscreen quad and computes its
shapes in the fragment shader, so those buffers add GPU work without improving
edge quality. PNG captures use their own preserved buffer. Desktop frames are
drawn from `requestAnimationFrame`, paced to 30 or 60 fps by `frame-clock.js`.
Elapsed time controls animation speed, including reverse playback; missed repaints
never queue catch-up draws, and a single long stall advances at most one second.
Pause cancels the pending callback and resume starts a fresh clock. This aligns
WebGL drawing with WebKit's repaint cycle instead of submitting frames from an
independent interval. The Shell test verifies that animation also continues in
the overview, where GNOME's background actors present the wallpaper surface.

## Paper editor

`paper-catalog.js` contains generated metadata for 30 shaders, 124 upstream presets,
and 282 shader-specific fields. `scripts/sync-paper.js` reads a matching upstream
checkout's static preset declarations, uniform mappings, enum exports, range
annotations, and shader parameter definitions (`min`/`max` hard limits and
`recommendedRange` slider bounds). The generated file is committed with the app;
React is not needed to build or run it. `catalog.js` adds common positioning and
animation controls, validates values against hard limits, and preserves the
original nine wallpaper defaults.

`paper-migration.js` converts legacy Paper Texture parameters before validation
for persisted state, saved presets, imported settings, and desktop configurations.
Removed 0.0.80 properties identify the old format; normalization removes them so
the conversion runs once. It follows upstream's approximate 0.0.81 migration,
clamps to the new control ranges, and preserves image and composition settings.
The rewritten shader cannot reproduce the old pixels exactly.

`editor.js` builds native controls from these definitions. Numeric controls with
matching hard and recommended limits share a GTK adjustment between their slider
and spin button; uncapped or extended parameters keep the slider on Paper's
recommended range while allowing exact numeric inputs and imports up to the hard
limit. Variable palettes support
opacity and ordering, while independent colors retain their own shader properties.
The renderer converts state into the same uniform values as Paper's wrappers,
including image presence flags, mipmaps, and the library's shared noise texture.

`preset-grid.js` presents the wallpaper default, upstream Paper presets, and named
configurations for the current shader in a native thumbnail grid below the preview,
with three to six columns depending on available width.
Paper's Default is labeled **Paper Default**. When it exactly matches Original,
only the leftmost Original tile is shown. Other Paper presets retain their upstream
indices and saved presets remain separate.
Thumbnails use independent captures through the existing renderer queue; a bounded
texture cache avoids repeated renders. Generation checks discard obsolete work
when the selected wallpaper changes. Selection compares complete shader parameters,
so edits cannot leave a stale selection highlight. Saved configurations remain usable
across collection entries sharing a shader, without modifying the saved copy.
On startup and when opening another collection entry, remembered settings retain
a matching built-in or saved preset. If none matches, the editor loads and selects
Original. Editing or clicking the current collection entry does not trigger this fallback.
Image edits affect only the current configuration. Built-in and saved preset
options retain their own image sources, so editing an image does not rebuild
the grid's thumbnails or carry that image into another preset.
Saved tiles have a delete icon button on the right of their caption, separate
from the selection button. Deletion persists before removing the cached PNG;
a failed settings write leaves the saved entry and preview intact. Deleting a
preset keeps the current editor configuration and desktop wallpaper unchanged.

The Save Preset dialog captures the current configuration and animation frame,
shows its preview, and suggests an editable random hex color name such as
`#A3F07C`. Generated names avoid existing names for the same shader.
Applying a still or animated wallpaper also saves a named configuration when
neither the editor settings nor the captured settings match an Original, Paper,
or saved preset. Matching the editor settings before playback advances prevents
duplicate saves on repeated applies. The grid's preferred key retains the saved
preset being edited when its settings no longer match the tile. Applying updates
that entry and its PNG in place, preserving its ID and name, even when the edited
settings match a built-in preset. Selecting a built-in preset or importing new
settings replaces that editing origin. A new preset retains the applied frame and
becomes the selected tile. Auto-save starts after the still wallpaper is applied,
so failed captures or wallpaper writes do not add presets. A preset save failure
is reported without cancelling the wallpaper or animation request.
`saved-presets.js` writes a private PNG
under the XDG data directory's `wallshader/presets/`, then atomically saves a new
`savedPresets` entry in state.json, or replaces the current saved entry. A failed
settings write restores the previous PNG for updates, removes it for new entries,
and leaves in-memory state intact. The additive state field retains version 2
compatibility. Invalid entries are discarded individually during normalization;
missing or damaged thumbnails are rendered again from their settings. Desktop
playback and output preferences are independent of these shader configurations.

`images.js` imports images through GdkPixbuf, limits input to 32 MB, normalizes it to
a PNG at most 2048 pixels per side, and stores it in the app's data directory.
Local imports cross into WebKit only as decoded PNG data. Heatmap, Liquid Metal, and Gem Smoke
use Paper's original image preprocessing. The shared sample is Paper's
`docs/public/images/image-filters/0018.webp`, bundled unchanged as
`src/renderer/sample.webp`. The build embeds it as a data URL so canvas export
stays readable without network or file-origin exceptions. Templates that need an
image, Paper Texture, and Water default to this sample;
other optional procedural inputs stay empty. The same
sample is available through **Use Sample** for every image input, including logo
effects. Saved local images and explicitly removed images retain their selection.

Liquid Metal's fragment source has one compatibility correction after import:
its zero-width image frame uses `step` instead of `smoothstep` with equal edges.
GLSL leaves the latter undefined; Mesa on Ubuntu can make the entire image mask
transparent even when image decoding and texture upload succeed. The same
corrected source serves preview, capture, desktop playback and Kitty export.
The pinned Paper package and its preprocessing remain unchanged.

The preview header's share button opens Copy Settings. `sharing.js` exports settings
JSON with custom images embedded as base64 PNG data, so configurations work on other
devices without the original file. The sample and removed-image markers remain
portable. Import accepts up to 45 MB of settings, validates embedded PNG data up to
32 MB, and decodes it through the same size-limited image importer into the receiving
device's private image directory before updating the preset. The import dialog
waits for preview startup and decoding, so an early import cannot save an image
without scheduling its render. It shows failures without replacing the current
configuration.
Existing settings with local file URIs remain importable on their original device.
Paper component import parses literal values without evaluating JavaScript. Remote
image URLs require the user to choose a local source.

## State and desktop integration

`catalog.js` is runtime-independent and validates all persisted numeric and color
values. State version 3 reads existing version 2 saved presets and favorites.
`storage.js` atomically replaces the settings JSON under the XDG config
directory. Edits are debounced. `wallpaper.js` writes a unique PNG under the XDG
data directory, then sets both GNOME background URI keys and the zoom layout.
Legacy shader-only favorites migrate to snapshots of their remembered settings.
Version 3 also reverses older favorite lists once so the latest favorite appears
first; new favorites are inserted at the front.
Recent keeps the last 20 unique applied presets across desktop and Kitty; applying
one again moves it to the front and updates its destination.
The original light/dark URIs and layout are saved before the first apply and
restored by the app menu or Undo. Applying again preserves the original backup.

Only an explicit apply action changes the selected wallpaper. Editor startup,
previews, and tests do not change the real desktop. An enabled Shell extension
resumes the user's last applied animated wallpaper at login.
Animated apply captures its starting frame at the selected output resolution and
applies it through `wallpaper.js` before requesting animation. The capture and live
configuration use the same frame time, even while the editor preview advances.
Both background URI keys receive this still image, and the original wallpaper
backup is preserved. If animation setup or startup fails, the still image remains.

## Kitty backgrounds

`kitty.js` writes a captured PNG and, for supported animated shaders, a Slang
source and pipeline under the XDG data directory. Only explicit apply changes
`kitty.conf`. `kitty-config.js` manages a single marked block, preserving all
unrelated text and rejecting damaged or duplicated markers. Reapply puts that
block last; restore removes it without reverting subsequent user edits. Writes
follow symlinks and use GIO etags to reject concurrent edits; a missing config is
created exclusively. Failed apply removes only the new attempt's assets. Kitty
normally reloads its own config; the app does not signal processes or enable
remote control. Its config path honors `KITTY_CONFIG_DIRECTORY`, then the XDG
config directory. Kitty operations never call the desktop wallpaper controllers.

Still backgrounds use all existing Paper captures, `cscaled` image layout and a
65% background tint. `renderer/kitty-shader.js` adapts all 30 pinned Paper shaders
to Kitty's Slang fragment interface. `kitty-compat.js` implements the GLSL
operations used by these sources, including column-based matrix multiplication,
array constructors, derivatives and floor-based modulo. Object, responsive,
pattern and image coordinates follow Paper's vertex shader at pixel ratio 1.
The converter uses the same uniform values and image preprocessing as the preview.
It is scoped to the pinned catalog rather than arbitrary GLSL.

Kitty has no external texture bindings. `kitty-texture.js` exports bounded image
copies (128 pixels on the longest edge, 256 RGBA colors), packs palette indices
sixteen per `uint4`, and supplies texture decoding passes in named buffers `a` and `b`.
Noise-only shaders and the three Logo Animations embed their paletted atlas in
the final pass, avoiding a separate full-window texture pass during Kitty
configuration reload.
Vector tables avoid expensive scalar-array lowering during cold graphics-driver
compilation, which blocks Kitty's event loop on configuration reload.
Paper's 128-pixel paletted noise is lossless. Image preprocessing happens before
resizing; mipmap levels are included where Paper requests them. The final pass
implements clamp-to-edge, bilinear and trilinear sampling from image buffers or
embedded texture data.
The sampler preserves original texture dimensions for Paper's pixel-sized kernels.
Small viewports below the texture atlas size can reduce detail. Bounding the
embedded data prevents pathological graphics-driver compilation costs; original
images and presets are never rewritten. Assets require no running Wallshader
process or remote control and include Paper's LICENSE and NOTICE.

Premultiplied sRGB output is converted to Kitty's linear RGB, then blended at 35%
into pixels near the configured background colors. Fully transparent Kitty
background pixels receive the shader and become opaque, so a zero dynamic
background opacity does not hide the wallpaper. Transparent input RGB is replaced
with Kitty's background color before blending because that RGB is undefined.
Terminal glyphs retain their original alpha.
This is a color-based mask, not a semantic text mask. All catalog entries keep
both wallpaper modes available; selecting a shader never changes the chosen mode
or applies a background. Static Paper shaders request no periodic redraw.

Kitty's timestamp drives animation with the saved frame as an offset. Its phase
is independent of the editor and of other Kitty processes. Speed 0 requests no
periodic redraw; 30/60 FPS use 33/17 ms intervals subject to Kitty's repaint delay.
Animation replaces the configured custom shader chain until a still apply or
restore removes that override. Kitty 0.49+ is checked before animated apply; its
Slang compiler remains an optional Kitty runtime dependency. No shader code runs
inside GNOME Shell as part of this integration.

## Animated desktop

`extension/desktop-menu.js` adds **Open Wallshader** after GNOME's **Change
Background…** action. It activates the installed desktop application, reusing an
existing window. Background-manager signals restore the action when backgrounds
or monitors change. The action follows Shell's settings visibility, remains
available when playback stops, and is removed when the extension is disabled.
Preferences saves `showDesktopMenu` (enabled by default) in `state.json`.
The extension watches the config directory for atomic replacements and updates
the shortcut's visibility immediately, without restarting playback. Disable
cancels this monitor along with the menu's signals and pending work.

`extension/extension.js` exports a small session D-Bus interface used by `live.js`.
It validates and persists a separate `live-wallpaper.json`, then launches the
bundled GJS `desktop-renderer.js` through Mutter's `Meta.WaylandClient`.
Only windows owned by that Wayland client are managed. They provide the external
rendering surfaces; `extension/background.js` presents their frames through
GNOME's existing `Meta.BackgroundActor` objects. The owned window actors have
zero opacity while their backgrounds are attached. GNOME 50's
`Meta.Window.set_type(DESKTOP)` keeps those source windows behind applications,
on all workspaces and out of task lists. Input regions are empty so desktop
interaction passes through. No Shell methods are replaced and no Paper shader
code runs in Shell.

The renderer creates one undecorated GTK/WebKit window per monitor, with its
minimum size set to the full monitor size so GTK cannot clamp it to the work area.
GTK chooses its rendering backend, honoring `GSK_RENDERER` when explicitly set.
Renderer startup logs and diagnostics report the actual GSK backend. Forcing
OpenGL did not resolve reported triangle flicker during foreground window changes,
so the desktop process does not override GTK's default.
The extension keeps each window at the full monitor bounds, including the area
behind the panel. It clears fullscreen state on owned wallpaper windows during
placement and after fullscreen-state changes: Mutter otherwise hides the panel
even for a desktop window. Empty workspaces keep the top bar visible, and regular
fullscreen applications retain GNOME's normal panel behavior.
Visible wallpaper retains a balanced `Meta.Compositor` unredirect inhibitor.
This preserves the existing protection for Shell chrome while presentation moves
from opaque desktop windows to background actors. Manual pause retains the
inhibitor because the wallpaper is still visible. Window mapping, stacking,
minimization and workspace changes update coverage immediately. The hold is
released when all monitor work areas are
covered, or on stop, failure and disable, without releasing other Shell components'
references. This API applies to the whole compositor: a visible wallpaper on one
monitor also inhibits direct scanout on another until all displays are covered.
See the [top-bar investigation](../../postmortem/2026-09-15-top-bar.md) for evidence
and the limits of headless verification.
It coalesces size, position and fullscreen-state changes into a deferred placement
check, so a late
Wayland configure cannot leave a work-area-sized gap at the bottom. The check only
resizes when bounds differ; pending checks are cancelled when windows are released.
The renderer reuses the editor's original Paper shaders and image processing,
uses the selected output resolution's pixel budget per monitor, and advances
shader time at 30 or 60 FPS with a monotonic clock. Each monitor retains its aspect
ratio and rendering does not exceed its native physical size. Negative
speed works; speed 0 freezes. The application process can close independently.
The editor saves the requested `liveRendering` preference in state.json and passes
it as `rendering` when applying. The live configuration persists the applied mode;
missing or invalid values normalize to `compatibility` for older settings. A mode
change stops the owned renderer and waits for its exit before starting a process
with the new environment. Same-mode applies reuse the renderer through reload.
Renderer diagnostics expose the requested mode and the Skia environment value;
these report configuration, not proof of physical GPU use.
Animated apply resolves the output dimensions once for both the first-frame PNG
and the live configuration's validated `resolution` object. Missing dimensions in
older configurations default to 1920 × 1080. The desktop renderer passes this
budget to Paper's `maxPixelCount` at startup and reload; the editor preview keeps
its independent 1080p budget. The applied resolution persists across login and
monitor-layout restarts.
GApplication actions carry pause, reload, readiness and diagnostics. The extension
waits for the renderer's D-Bus owner before subscribing to its action group.

`extension/background.js` captures each owned surface once through a Clutter
clone into an explicit offscreen framebuffer, preserving Mutter's handling of
buffer transforms, subsurfaces and Wayland frame callbacks. Desktop, workspace and
thumbnail backgrounds on the same monitor share this capture. Its fixed source
aspect ratio and selected pixel budget include the monitor's resource scale;
overview allocations cannot create a full-monitor capture for every preview. The clone paints before
the Shell scene and follows the background's color space, drawing no pixels into
the stage itself.
Applying a new resolution resizes existing shared captures as well as shader
canvases, so Shell presentation does not downscale higher-resolution rendering.
The framebuffer's orthographic viewport covers exactly the clone's canvas at
resource scale. It excludes `Clutter.OffscreenEffect`'s transparent paint-volume
padding, so desktop edges and all overview consumers sample only wallpaper pixels.

Backgrounds without rounded clipping draw the shared texture directly through a
Clutter texture node. Rounded backgrounds draw their opaque center and side strips
directly, and capture only the four corner rectangles of GNOME's original
`Meta.BackgroundContent`. Each small RGBA framebuffer uses an orthographic view
of its original actor coordinates aligned to the stage view's physical pixel grid,
including the workspace's scale and fractional position. This preserves the native
curve and antialiasing without filtering the mask a second time or allocating a
full-monitor mask. The rectangles include
work-area insets and a filtering margin. A standard Cogl layer combiner multiplies
the corresponding portion of the shared live frame by each corner's alpha.
Unusually small allocations with overlapping corner rectangles retain the full
native mask path.

The masks retain RGBA storage so their alpha is preserved by the framebuffer's
channel mapping. Buffers and pipelines are reused, with native content repainted
when dirty, when rounding changes, or when their pixel-aligned bounds change. GNOME supplies the curve and animated clip
bounds; no rounded-curve geometry or GLSL source is duplicated. Source damage
invalidates the shared capture and repaints consumers while allowing unchanged
masks to stay cached. There is no CPU frame readback, additional WebKit process,
or polling animation loop in Shell.

`extension/overview.js` attaches this presentation to the existing workspace
background actors on every monitor. Workspace thumbnails receive a background
actor beneath their window previews, using the monitor's existing background.
The shared capture lives outside GNOME's workspace layout, so its desktop
dimensions cannot enlarge workspace previews. Workspace and background container changes handle new
workspaces and replaced background actors. Both desktop and overview synchronize
new backgrounds before compositor redraw, including thumbnails created by later
overview handlers, so the saved still cannot paint before its live texture is
attached. Closing the overview cancels pending redraw callbacks and releases its
effects and signals. The last consumer releases its shared capture and source
signals. Stop and disable also restore the source
window opacity and remove the desktop effects, revealing GNOME's saved still
image. Shell methods and saved background settings remain untouched.

Only the user's Pause control pauses playback. Maximized applications, covered
workspaces and screen lock do not send pause commands or reset the animation
clock. When all monitors are covered and Activities is closed, the shared captures
are hidden; uncovering a workspace invalidates them before the next redraw.
Playback state remains unchanged while normal compositor throttling can apply.
Active workspace changes update capture visibility and the compositing hold
immediately, without waiting for the two-second coverage poll. Activities shows the animated shader
and honors manual pause. The extension supports both `user` and `unlock-dialog`
session modes so its renderer and windows survive locking and unlocking. GNOME's
lock-screen background still uses the captured still image; the desktop renderer
stays beneath the lock screen. WebKit/compositor repaint callbacks can be
throttled while surfaces are fully obscured or displays are off.

Monitor changes restart the renderer after the old process exits.
All signals, timers, D-Bus objects and owned
windows are released on disable. A renderer failure is reported to the app and
requires an explicit apply to retry. Stop reveals the static first frame installed
by the editor. Restore Desktop Wallpaper stops animation and restores the
original GNOME background. The extension itself does not write background settings.

`scripts/build-extension.js` produces a self-contained bundle with the renderer,
shared modules, and third-party notices. The native installer copies it into the
user's extension directory and enables only its own UUID. GNOME discovers new
extensions at login, so first installation may require logout/login. `live.js`
signals this with `LoginRequiredError`; animated apply presents a native
`Adw.AlertDialog` explaining the one-time logout/login and subsequent apply.
The notice stays open until dismissed. There is no automatic logout or Shell restart.

On app startup, `extension-install.js` compares an existing per-user installation
with the bundled files, including removed files and renderer resources. A changed
bundle is staged and replaces only Wallshader's directory, with rollback on a
failed replacement. First-time installation remains an explicit animated apply.
Startup does not enable extensions, write wallpaper settings, or restart playback.
The build hashes the Shell modules, their shared dependencies and metadata into
`wallshader-shell-id`. The identifier is embedded in `build-info.js`; `GetStatus`
reads its imported constant, tracking the modules cached in the running Shell.
An outdated loaded identifier
shows **Log Out to Finish Update** and blocks animated apply before saving a still
frame. Reopening the app keeps this notice until a fresh Shell loads the new code.
Renderer-only changes refresh the files without requiring a new Shell session.

Overview containers attach live backgrounds to newly added thumbnails immediately,
before their first visible paint. A queued refresh still handles subsequent layout
and container changes, including GNOME 50's secondary-monitor thumbnails.

Packages can set `WALLSHADER_MANAGED_EXTENSION` to an immutable installed bundle.
In this mode the editor validates the bundle and compares its Shell identifier
without copying files or enabling the extension. A shadowing per-user copy produces
an actionable error and is left untouched. Upgrades and rollbacks both require a
fresh session when the loaded identifier differs. The build can set
`WALLSHADER_RENDERER_LAUNCHER` to an absolute GJS wrapper; its path is hashed with
the Shell code and exported from `build-info.js`. This lets Nix provide the
renderer with its own GTK/WebKit runtime environment independently of the editor.
See [NixOS packaging](../implementation/nixos.md).
