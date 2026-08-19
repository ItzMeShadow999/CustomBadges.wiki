<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CustomBadges — Project Wiki</h1>
<blockquote>
<p>A <a href="https://github.com/Vendicated/Vencord">Vencord</a> client plugin that adds a custom profile badge (image, description, styling) plus <strong>UserBoard</strong>, an in-Discord dashboard for managing it.</p>
</blockquote>


---

## Badge Preview [Dom card]

**1. Hover** — shows the badge tooltip

<img src="https://files.catbox.moe/brmqre.png" width="500" />

**2. Click** — opens the full badge popup card

<img src="https://files.catbox.moe/unhdgj.png" width="500" />





<hr>
<h2>1. Overview</h2>

  |  
-- | --
Type | Vencord (Discord client mod) plugin
Language | TypeScript
License | GPL-3.0-or-later
Backend | Cloudflare Workers + KV
Repo | [ItzMeShadow999/CustomBadges](https://github.com/ItzMeShadow999/CustomBadges)


<hr></body></html><!--EndFragment-->
</body>


CustomBadges lets a user attach a custom badge to their Discord profile, including an image, a description, and visual styling (color, shape, animation), with hover tooltips and a click to expand popup. Users can save multiple badges and rotate between them ("My Badges"), apply presets, and import/export shareable "packs." All of this is bundled with **UserBoard**, a dedicated sidebar button that opens a full page, black themed dashboard inside Discord so none of this requires digging through Vencord's settings UI.

Badge data is stored server side, keyed to the user's Discord ID, via a small Cloudflare Worker backed by KV storage with rate limiting, so a badge follows the user across devices as long as the plugin is installed and enabled.

The project currently exists in two forms: the **main branch**, covered in sections 3 through 6 below, which injects the custom UserBoard button and dashboard directly into Discord's DOM, and the **`CustomBadges React` branch**, covered in section 10, which rebuilds the same functionality entirely as native Vencord settings components instead. See section 10.4 for guidance on which to use if the main branch's injected dashboard stops working.

---

## 2. Feature Summary

- **Custom profile badge**: image plus description plus style (color, shape, animation)
- **Multiple badge slots**: save several badges, one "active" at a time (rotation, "My Badges")
- **Presets**: quick apply styling templates
- **Badge packs**: import a pack from a URL, or generate/export your own to share
- **UserBoard dashboard**: sidebar button opens a full in-app management page
- **Account verification and session tokens**: tie badges to a verified account, revoke sessions
- **Cross device sync**: badge data lives server side, keyed by Discord user ID
- **Server side rate limiting**: via the Cloudflare Worker

---

## 3. Repository Layout

```
CustomBadges/
├── index.tsx                    # Plugin entry point (Vencord plugin definition)
├── native.ts                    # Native/Node-side functions (e.g. API calls to the worker)
├── How the plugin works.md      # Author's own internal explainer
├── LICENSE                      # GPL-3.0-or-later
├── README.md                    # Install / usage / self-hosting instructions
└── dashboard/                   # The "UserBoard" in-app dashboard UI
    ├── types.ts                 # Shared dashboard state + button type definitions
    ├── bridge.ts                # Typed contract between dashboard UI and plugin logic
    ├── button.ts                # Sidebar button injection & routing/selection logic
    ├── buttonRegistry.ts        # Registry that renders/tracks custom sidebar buttons
    ├── dashboardView.ts         # Renders the dashboard's HTML into the DOM
    ├── html.ts                  # Raw HTML/template strings for the dashboard page
    └── wireSettings.ts          # Wires Vencord settings ↔ dashboard bridge
```

---

## 4. Architecture

### 4.1 High level flow

1. **`index.tsx`** registers the plugin with Vencord (settings schema, lifecycle hooks) and calls into `native.ts` for any calls that need to leave the renderer (e.g. talking to the Cloudflare Worker API).
2. On render/route changes, **`dashboard/button.ts`** injects a custom "User Dashboard" button into Discord's private channels sidebar, alongside the native DM/Friends buttons.
3. Clicking the button toggles `state.isDashboardActive` (from **`dashboard/types.ts`**) and calls **`renderDashboardView()`** (`dashboard/dashboardView.ts`), which injects the dashboard's markup (built in **`dashboard/html.ts`**) into the page.
4. The dashboard UI talks back to plugin logic only through a single typed contract: **`DashboardBridge`**, defined in **`dashboard/bridge.ts`** and set once via `setDashboardBridge()`.
5. **`dashboard/wireSettings.ts`** connects Vencord's plugin settings object to that bridge, so changes made in the dashboard persist through Vencord's normal settings storage (and, ultimately, the server).

### 4.2 Module responsibilities

#### `dashboard/types.ts`
The smallest file in the project. It holds the one piece of shared mutable UI state (`state.isDashboardActive`) and the `CustomSidebarButton` interface used by the button registry.

```ts
export const state = { isDashboardActive: false };
export function setDashboardActive(active: boolean) { state.isDashboardActive = active; }

export interface CustomSidebarButton {
  id: string;
  label: string;
  iconSvg: string;
  onClick: (event: MouseEvent) => void;
  isActive?: () => boolean;
}
```

#### `dashboard/bridge.ts`
Defines the **`DashboardBridge`** interface: the full surface area of actions the dashboard UI can invoke, plus the shape of the preview data it renders. This is the cleanest place to see everything the dashboard is capable of doing.

| Bridge member | Purpose |
|---|---|
| `settings` | Reference to the plugin's live Vencord settings object |
| `presetLabels` | Names of available style presets |
| `getPreviewData()` | Async; fetches badge preview (image, name, color, shape, size, background) |
| `shareMyBadge()` | Produce a shareable badge code/link |
| `revertBadge()` | Undo unsaved changes |
| `refreshBadgeCache()` | Force a re-fetch of cached badge data |
| `importBadgeFromCode()` | Import a single badge from a share code |
| `applySelectedPreset()` | Apply a chosen style preset |
| `createNewBadgeSlot()` | Add a new badge slot |
| `importPackFromUrl()` | Import a badge pack hosted at a URL |
| `makePack()` | Export the user's badges as a shareable pack |
| `browsePacks()` | Browse available/known packs |
| `onBadgeModeChange(mode)` | Switch between styling/behavior modes |
| `verifyAccount()` | Kick off account verification |
| `revokeSessionToken()` | Async; invalidate the current session token |
| `switchToBadge(id)` | Async; set a saved badge as active |
| `deleteBadgeSlot(id)` | Async; remove a saved badge |

A module level singleton (`bridge`) is set once via `setDashboardBridge()` and read via `getDashboardBridge()`. It's a simple dependency injection pattern so the dashboard's plain HTML/JS doesn't need direct imports of plugin internals.

#### `dashboard/button.ts`
Owns sidebar integration:
- `registerDashboardButton()`: registers the "User Dashboard" icon button (custom SVG) with the button registry; its `onClick` toggles dashboard visibility and, if needed, navigates to `/channels/@me` via Discord's `NavigationRouter`.
- `onRouteChanged()`: polls (via `requestAnimationFrame`, up to 60 tries, with a 500ms fallback) until the sidebar DOM exists, then inserts the button and wires up native button listeners. This defensive retry loop exists because Discord's sidebar mounts asynchronously as the SPA routes change.
- `setupNativeButtonListeners()`: attaches click listeners to Discord's *native* sidebar buttons (DMs, friends, etc.) so that clicking them while the dashboard is open correctly closes the dashboard and lets normal navigation proceed.
- `updateSelectionState()`: keeps visual "selected" styling in sync between the custom button and Discord's native ones (strips Discord's own `selected_*` classes off native buttons while the dashboard is active).
- `insertDashboardButton()`: the actual DOM insertion, delegated to `buttonRegistry.renderAll()`.

#### `dashboard/buttonRegistry.ts`
(Referenced, not fetched in full.) A registry pattern that tracks all registered `CustomSidebarButton`s and is responsible for rendering them into the sidebar and updating their active/selected state as a group (`register()`, `renderAll()`, `updateAllStates()`).

#### `dashboard/dashboardView.ts`
Renders the dashboard's markup (from `html.ts`) into the DOM when the dashboard is toggled open, and tears it down when closed.

#### `dashboard/html.ts`
Holds the raw HTML/CSS template strings that make up the black themed UserBoard page: badge editor, preview pane, preset picker, pack import/export controls, and so on.

#### `dashboard/wireSettings.ts`
Bridges Vencord's reactive settings object to the `DashboardBridge`, so the dashboard reads/writes the same settings the native Vencord "Plugins" tab would.

---

## 5. Backend (Cloudflare Worker)

- Badge data is synced server side via a **Worker + KV namespace**, keyed by Discord user ID.
- Self hosting:
  1. `wrangler kv namespace create BADGES_KS`, then put the resulting ID into `wrangler.toml`.
  2. `wrangler deploy`.
  3. Point the plugin at the custom worker by passing a custom `apiBase` wherever `native.ts` calls the API.
- Includes server side rate limiting on badge writes.

---

## 6. Installation (manual, source build)

```bash
git clone https://github.com/Vendicated/Vencord
cd Vencord
pnpm install
```

1. Locate (or create) `Vencord/src/userplugins/`.
2. Create `userplugins/customBadges/` and copy the project files in, preserving structure:

**Main branch:**
```
userplugins/customBadges/
├── index.tsx
├── native.ts
└── dashboard/
    ├── types.ts
    ├── bridge.ts
    ├── button.ts
    ├── buttonRegistry.ts
    ├── dashboardView.ts
    ├── html.ts
    └── wireSettings.ts
```

**`CustomBadges React` branch:**
```
userplugins/customBadges/
├── index.tsx      # Full plugin definition (settings, badge state, sharing/packs, rendering, registration)
└── native.ts      # Worker calls: fetchBadge, setBadge, setActiveBadge, deleteBadge
```
> Both `index.tsx` **and** `native.ts` are required on the React branch — `index.tsx` alone will not build, since all worker communication still goes through the four functions in `native.ts` (see section 10.1).

3. Rebuild:
   - Source build: run `pnpm build` (or `npm run build`), then `pnpm inject` if not already injected.
   - Installer build with plugin auto detection: just restart Discord.
4. Enable **CustomBadges** in Vencord Settings, under Plugins.
5. Restart Discord (Ctrl/Cmd+R).

---

## 7. Usage

- Configure the badge (image, description, style) from the plugin's Vencord settings tab, **or**
- Use the new **UserBoard** sidebar button in the DM list to open the full dashboard, where you can:
  - Switch between saved badges
  - Import/apply presets
  - Import a pack from a URL
  - Generate your own pack to share
- The active badge is stored server side against the user's Discord ID, so it persists across devices as long as the plugin stays installed and enabled.

> ⚠️ **Verify your account before doing anything else.** Run account verification (`verifyAccount()` in the bridge, or the verification button in the settings tab / React tab) and confirm the session token is valid **before** saving a badge, importing a pack, or switching your active badge. Badge writes (`setBadge`, `setActiveBadge`, `deleteBadge`) are tied to your Discord user ID server side attempting them before verifying can leave a stale or unauthenticated session token, causing writes to silently fail or apply against the wrong session.

---

## 8. Community, Safety & Licensing

- **GPL-3.0-or-later**, inherited from its dependency on Vencord (also GPLv3). Modified/distributed versions must remain source available under the same license.
- Third party client modification. **Not affiliated with or endorsed by Discord Inc.**; using client mods is against Discord's ToS, at the user's own risk.
- Abuse reporting: NSFW/hateful/abusive badge content should be reported via the project's Discord server rather than ignored.
- Support flow: check the community FAQ channel, then the issues help chat, then the bug/abuse "Reports" channel, all on the linked Discord server. DMs to the maintainer are discouraged (likely filtered).

---

## 10. React Branch (`CustomBadges React`)

If the sidebar and DOM based UserBoard dashboard described above ever breaks, for example after a Discord UI update changes the sidebar markup that `dashboard/button.ts` depends on, there are two ways forward:

1. Keep using the main branch, but rely on Vencord's own React rendered settings tab instead of the injected UserBoard button. Vencord already renders every plugin's settings panel, including this one's `OptionType.COMPONENT` fields, as a normal React tab under Plugins, so badge editing, presets, packs, and account verification all still work from there even if the custom sidebar button injection fails.
2. Switch to the `CustomBadges React` branch entirely. This branch removes the DOM injected UserBoard dashboard (`dashboard/button.ts`, `dashboard/buttonRegistry.ts`, `dashboard/dashboardView.ts`, `dashboard/html.ts`, `dashboard/wireSettings.ts`) and rebuilds every control as native React components inside `index.tsx`, still backed by `native.ts` for the actual worker calls, rendered through Vencord's own settings tab system rather than being hand mounted into Discord's sidebar.

The React branch is **two files, not one**: `index.tsx` holds the UI, settings schema, and badge/state logic, while `native.ts` remains the only piece that actually talks to the Cloudflare Worker. Both must be present under `userplugins/customBadges/` for the plugin to build and run — see section 6 for the exact layout.

### 10.1 `native.ts` (React branch)

Much smaller than the main branch's equivalent, since almost everything else moved into `index.tsx`. It exposes four plain async functions that Vencord calls through `VencordNative.pluginHelpers.CustomBadges`:

| Function | Purpose |
|---|---|
| `fetchBadge(userId, apiBase?)` | GET request to the worker, keyed by `userId` |
| `setBadge(userId, badgeId, imageUrl, description, style?, apiBase?)` | POST with `action: "setBadge"` |
| `setActiveBadge(userId, badgeId, apiBase?)` | POST with `action: "setActiveBadge"` |
| `deleteBadge(userId, badgeId, apiBase?)` | POST with `action: "deleteBadge"` |

All four fall back to the shared default worker (`https://custom-badges.shadow-164.workers.dev`) when no custom `apiBase` is supplied, matching the main branch's self hosting.

### 10.2 `index.tsx` (React branch)

This single file is the entire plugin definition, covering everything the main branch splits across `dashboard/*.ts`. Its structure, roughly top to bottom:

**Settings schema.** `definePluginSettings()` declares every field shown in the plugin's tab: worker URL, account verification button, session token input, badge image and name, live preview, share/import/revert buttons, preset picker, the saved badges list, pack import and export, behavior toggles (tooltip, Vencord tag, hide own badge, mutual servers only), style controls (color, size, shape, hover effect, glow color), and a cache refresh button. Several fields use `OptionType.COMPONENT` to embed full React components (`BadgePreview`, `SessionTokenInput`, `MyBadgesList`, `MakePackButton`, and others) directly inside the settings list.

**Badge state and persistence.** Badge slots are kept as JSON in a hidden setting (`myBadgesJson`, capped at 12 entries), with a separate `myActiveBadgeId` pointer. Helper functions (`getMyBadges`, `setMyBadgesLocal`, `findBadgeEntry`, `genBadgeId`) read and write that list, and `updateMyBadgeFromSettings()` is the central function that takes whatever is currently in the image, name, and style settings and publishes it as the active badge, both locally and to the worker via `setMyBadge()` (which calls through to `native.ts`'s `setBadge`).

**Sharing and packs.** `encodeBadgeCode()` and `decodeBadgeCode()` base64 encode a badge's image, name, style, and preferences into a portable string. `shareMyBadge()` copies a single badge's code to the clipboard; `makePack()` bundles the user's whole badge list into a versioned JSON pack and copies it, along with a link to the community packs repo (`ItzMeShadow999/Badges`); `importPackFromUrl()` fetches a pack from a `raw.githubusercontent.com` URL, validates and decodes each entry, and adds them as new badge slots, only accepting that host since GitHub's normal `blob` view returns HTML rather than raw JSON.

**History and safety.** `pushBadgeHistory()` and `revertBadge()` keep the last two published badge snapshots in `localStorage` so a bad edit can be undone. `isBlockedBadgeName()` checks new badge names against a blocklist of names that impersonate official Discord roles ("Discord Staff," "Verified Bot Developer," and similar) and rejects them before they can be published.

**Rendering the badge itself.** `CustomBadgeComponent` is the piece registered with Vencord's badge API (`addProfileBadge`). It fetches and caches the target user's badge data (via `native.ts`'s `fetchBadge`), resolves it against `DEFAULT_BADGE_STYLE`, and renders an `<img>` with the chosen shape, size, and hover effect (`scale` or `glow`), wrapped in Vencord's `Tooltip` component when tooltips are enabled. `shouldShowBadgeFor()` and `hasMutualGuild()` implement the optional "only show badges from people I share a server with" setting.

**Plugin registration.** `start()` registers the badge via `addProfileBadge` and pushes a custom entry (`CustomBadgesTab`) into Vencord's own settings section list, so the whole UI in `CustomBadgesTab()` shows up as a normal tab, with no sidebar button injection or DOM polling required. A small patch (`find: '"UserProfileStore"'`) hooks `getUserProfile` so that opening any profile also triggers a badge fetch for that user, via `trackProfileView`.

> ⚠️ **Verify before you touch anything else.** On first load of the React tab, call `verifyAccount()` and confirm the session token resolves before using `updateMyBadgeFromSettings()`, `importPackFromUrl()`, or `switchToBadge`/`deleteBadgeSlot`-equivalent actions. Since all four `native.ts` functions are keyed by `userId` with no additional auth check on the client side, an unverified or stale session can let a write silently target the wrong account state server side.

### 10.3 Main branch vs React branch, at a glance

| | Main branch (`dashboard/`) | React branch (`CustomBadges React`) |
|---|---|---|
| Files involved | `index.tsx`, `native.ts`, plus all of `dashboard/` | `index.tsx` **and** `native.ts` only |
| UI mounting | Hand injected DOM button, plus `innerHTML` templates from `html.ts`, polled into the sidebar via `requestAnimationFrame` | Native Vencord settings tab, built entirely from React components |
| Coupling to Discord's sidebar markup | Tight; depends on the DOM structure staying stable | None; rides on Vencord's own settings tab system instead |
| UI to logic contract | Explicit `DashboardBridge` interface (`bridge.ts`) | Direct function calls inside `index.tsx`, calling into `native.ts` for worker I/O no separate bridge |
| Badge popups | Supported (referenced via `popupAnimation`, `popupBackgroundMode`, and related style fields) | Not implemented; imported codes or packs containing popup data are accepted but applied without the popup |

### 10.4 Recommendation

Treat the sidebar button as the more fragile of the two entry points, since it depends on Discord's private channel sidebar keeping a stable structure that `dashboard/button.ts` can find and poll for. If that button stops appearing, or stops toggling the dashboard correctly, badge management is not actually lost: the plugin's settings tab, rendered through Vencord's normal React path, still exposes every control, just without the custom black themed page. If a persistent, dedicated dashboard matters more than popup support, moving to the `CustomBadges React` branch trades the DOM injected UserBoard for a build that cannot break in the same way, at the cost of the popup feature until it is reimplemented there. Whichever branch is used, **verify the account first** (section 7 / 10.2) before relying on badge writes.

---

## 11. Quick Reference: File to Responsibility

| File | Role |
|---|---|
| `index.tsx` | Plugin definition & Vencord lifecycle hooks |
| `native.ts` | Node side calls (e.g. to the Cloudflare Worker API) |
| `dashboard/types.ts` | Shared UI state + button type |
| `dashboard/bridge.ts` | Typed UI to logic contract (`DashboardBridge`) |
| `dashboard/button.ts` | Sidebar button injection, routing, selection sync |
| `dashboard/buttonRegistry.ts` | Tracks/renders all custom sidebar buttons |
| `dashboard/dashboardView.ts` | Mounts/unmounts the dashboard page |
| `dashboard/html.ts` | Dashboard page markup/templates |
| `dashboard/wireSettings.ts` | Connects Vencord settings to the bridge |
| `index.tsx` (React branch) | Full plugin definition: settings schema, badge state, sharing/packs, rendering, registration |
| `native.ts` (React branch) | Four worker calls: `fetchBadge`, `setBadge`, `setActiveBadge`, `deleteBadge` **required alongside `index.tsx`**, not optional |

---