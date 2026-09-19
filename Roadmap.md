# Zerzura GTA 5 Roadmap

qbox is installed, the recipe ran, the database connected, the server boots. This is the build order from here: work down the list roughly in sequence — each phase leans on the one before it. A static snapshot, not a live tracker — edit this file by hand as items get done.

**Overall progress: 5 / 49 done (10%)**

> **Before you install anything by name**
>
> The qbox/FiveM resource ecosystem forks and renames constantly, and I couldn't run a live search while building this checklist. Where an item below names a resource family (`ox_*`, `qbx_core`), that's confirmed from the qbox docs and your existing Los Santos Ledger brief. Where an item is tagged verify current name, treat the description as the category to search for on the qbox docs, the Cfx.re forum, or Tebex — not a literal install command.
>
> **On Benny's specifically** — see the note in Phase 2. Short version: the building exists on the map, the special customization interior does not work out of the box.

---

## 00 — Foundation check

Confirm the base install is actually solid before layering anything on top — a bad database or resource-start order will bite you three phases from now instead of today.

- [x] **Server boots clean with no red errors in console** — Restart once fresh and read the whole console output, not just the last few lines — missing dependencies often print early and scroll off.
- [x] **fxmanifest / resource start order is correct** — `oxmysql` and `qbx_core` need to start before anything that depends on them — check `server.cfg`'s `ensure` order matches the qbox recipe's own ordering.
- [x] **You can connect, spawn, and see a default character** — Even with no customization, confirm you actually load into a playable character, not just an empty world.
- [x] **Take a full backup of the fresh database + server files** — Do this now, while it's a known-good empty state. Every phase after this gets harder to roll back from.

## 01 — Core life-support

The systems every other feature assumes exist: how you look, how you interact with the world, how you carry things. All of this is "install and configure," not "build from scratch."

- [x] **Character creation / appearance editor** — Shipped as `z-player-charcreation` — a fully custom Next.js NUI (not qbx_core's built-in flow, `useExternalCharacters = true`), driving `illenium-appearance`'s exports for the actual body/face/tattoo data. Covers first-time creation; the mirror/clothing-store re-edit later is still open.
- [x] **Loading screen** *(verify current name)* — Even a simple branded one (server name, rules link, a loading tip) beats the default — and it's usually a 20-minute swap once picked.
- [ ] **ox_inventory + hotbar** *(ox_ ecosystem)* — Item metadata and weight limits here are the foundation every crafting chain (drugs, parts, trucking cargo) in later phases hooks into — worth configuring weight/slot limits deliberately now.
- [ ] **ox_target interaction** *(ox_ ecosystem)* — Drives every prop, door, and NPC interaction point you'll add later, including the admin tool in Phase 3.
- [ ] **Phone resource** *(verify current name)* — Even bare-bones (contacts, messages, calls) — you'll wire banking, dispatch calls, and fence contacts into it in later phases, so pick one before building on top.
- [ ] **Fuel system (ox_fuel or equivalent)** *(ox_ ecosystem)* — Feeds directly into the economy sinks in your blueprint doc — fuel cost is one of the small recurring drains that makes cash feel real.
- [ ] **Vehicle indicators / signals / lock toggle** *(verify current name)* — Turn signals, hazards, engine toggle, lock/unlock on a keybind. Small, but it's the difference between "roleplay server" and "singleplayer with friends."
- [ ] **Emote wheel / animation menu** *(verify current name)* — Wave, sit, lean, hands-up — the baseline social-RP toolkit. Cheap to add, disproportionately used.
- [ ] **Whatever base jobs ship with your qbox recipe** *(Out of the box)* — Clock in with these first (often something like garbage/mining/delivery starters) purely to confirm job payouts, duty toggles, and the pay-into-bank pipe all work before you build custom jobs on the same pipe.

## 02 — World & vehicles

Since this is a private friends-only server, you're free to reskin and rebrand without worrying about licensing — that opens up the "replace" approach, which is far less work than it sounds.

- [ ] **Decide: replace vs. add-on vehicles** *(Decision)* — **Replace** packs swap the model on the existing GTA vehicle slot — every shop entry, spawn command, and script reference keeps working with zero code changes, at the cost of losing the original vehicle entirely. **Add-on** packs stream in alongside the originals under new names, which is more flexible but means re-pointing every vehicle shop, garage, and NPC spawn list yourself. For "replace the existing ones with realistic counterparts," replace packs are almost always the right call.
- [ ] **Source realistic replacement models by class** *(verify current name)* — Work class-by-class against your existing vehicle shop categories (sedans, sports, SUVs, muscle, trucks — and the semi/trailer combo you'll need for Phase 5's trucking job) rather than one giant undifferentiated pack, so nothing gets missed.
- [ ] **Tune handling.meta for the new models** *(Custom pass)* — A dropped-in real-badged model with the stock GTA handling underneath still drives like the original car. Worth a deliberate pass per class rather than accepting pack defaults.
- [ ] **Add interior MLOs (housing, shops, hangouts)** *(verify current name)* — Prioritize by what Phase 4 needs first: the hotel room / cheap apartment interiors for the bottom of the housing ladder, then business-purchase interiors, then pure social hangout spots.
- [ ] **Visual/graphics pass (timecycle, weather, vibrant streaming assets)** *(verify current name)* — Do this after the vehicle and interior passes, not before — lighting and weather mods are easiest to judge once the world actually has your content in it.

> **Benny's Original Motor Works — direct answer:** the building itself (Strawberry, on the map) exists in FiveM because it's part of the base GTA V map, same as it is in singleplayer. But the special customization menu and functional interior that Benny's has in GTA Online was added by the Lowriders DLC as its own bespoke system — it is **not** wired up out of the box in qbox, QBCore, or vanilla FiveM. To get a working Benny's, you need a dedicated script (sometimes bundled with an MLO, sometimes standalone) that opens the doors, adds the interaction points, and hooks the unique upgrade menu into your vehicle-mod system. I couldn't run a live search this session to hand you a specific current resource name with confidence — search the Cfx.re forum or Tebex for "Benny's" scripts before you build one from scratch, since this is a well-worn request in the FiveM scene and something almost certainly exists.

## 03 — Admin placement tool

Your own project: an in-game editor so you can select a prop, ped, marker, or zone and reposition/rotate/resize it without fighting AI-generated coordinate math. Worth building early — you'll use it for every interior, job location, and marker in every phase after this one.

- [ ] **Entity picker (raycast under crosshair)** *(Custom build)* — Client-side raycast from the camera to find the nearest object, ped, or vehicle under the cursor, using natives like `GetEntityPlayerIsFreeAimingAt` or a manual ray/hit test against `GetClosestObjectOfType` results. This is the entry point for everything else.
- [ ] **Category filter: prop / ped / marker / zone** *(Custom build)* — Markers and zones (job blips, trigger areas) aren't real entities, so they need their own selectable representation — a small always-visible gizmo prop, or highlighted when the tool is active, that maps back to a marker ID in your config.
- [ ] **Move gizmo (translate on X/Y/Z, with a nudge mode)** *(Custom build)* — Keybind-driven nudge (arrow keys + modifier for axis, small/large step toggle) is far faster to build and use reliably than a mouse-drag 3D gizmo — you can add drag later once the keybind version works.
- [ ] **Rotate control (heading + full pitch/roll if needed)** *(Custom build)* — `SetEntityRotation` with a keybind or scroll-wheel step. Most props only need heading; save pitch/roll control for the cases that actually need it.
- [ ] **Resize / scale control** *(Custom build)* — Native scale support is limited for many prop types — you may end up swapping between a few pre-scaled model variants rather than true runtime scaling for some objects. Worth confirming per prop type before assuming free scaling works everywhere.
- [ ] **NUI panel: numeric fine-tune + entity list** *(Custom build)* — A small HTML/JS overlay showing exact coordinates/rotation and a searchable list of placed objects — keybind-only editing gets tedious once you have more than a handful of placed items.
- [ ] **Save/load to database (not just runtime memory)** *(Custom build)* — Every placed prop, marker, and NPC needs to persist across server restarts — write to a table on save, and spawn everything from that table on resource start.
- [ ] **Ace-permission gate the whole tool** *(Custom build)* — Restrict activation to your admin ace group from day one — easy to forget until a friend finds the command by accident.

## 04 — Housing & business ladder

The bottom-to-top money sink your blueprint doc's economy section depends on: start broke, rent a room, work up to ownership. This is the system that gives early cash somewhere to go.

- [ ] **Starting cash + starter job wired to bank** *(Config)* — Small enough that a hotel room is a real decision, not a rounding error — tune against whatever the cheapest room costs per night.
- [ ] **Rentable hotel room tier (nightly/weekly rent, no ownership)** *(verify current name)* — The floor of the housing ladder — needs basic storage but no furnishing, and should be unrentable-if-unpaid rather than instant eviction, to keep it low-stakes.
- [ ] **Apartment tier (owned/leased, storage + furnishing)** *(verify current name)* — First real ownership rung. Confirm the housing script supports tiered rent/mortgage rather than a flat one-size price — that's what makes the climb feel like a climb.
- [ ] **Business purchase system** *(verify current name)* — Needs an ownership record, not just a physical shop — whoever owns it should be able to lock others out, sell it, or hand it off.
- [ ] **Business customization/config (like GTAO's business upgrades)** *(Custom build)* — What the business "comes with" and what you can pay to upgrade — staff slots, production speed, storage capacity. This is closer to Phase 3's admin tool territory (placing shelving, staff NPCs, decor) than an off-the-shelf script.
- [ ] **Passive income tick for owned businesses** *(Custom build)* — A capped trickle that accrues even offline, per your blueprint doc's design (never out-earning active play) — a scheduled server-side job that pays out per owned business on an interval.

## 05 — Trucking career

Your fully-specced job: deliver goods, level up, unlock longer and riskier routes. Legal freight is the safe income floor; illegal freight is the high-risk, high-reward ceiling.

- [ ] **Base delivery loop: pick up, haul, drop off, get paid** *(Custom build)* — Start with one truck, one trailer type, short routes — get the core loop solid before adding the leveling and risk layers on top of it.
- [ ] **Job XP/level system tied to completed deliveries** *(Custom build)* — Store level + XP per character in its own DB table; gate everything below behind level thresholds rather than unlocking it all at once.
- [ ] **Cargo condition tracking (damage reduces payout)** *(Custom build)* — Tie a "cargo health" value to trailer damage events or hard driving — drops in value on impact, final payout scales off remaining condition at drop-off.
- [ ] **Long-haul tier: longer routes, higher base pay, unlocked by level** *(Custom build)* — Legal but slower and further — the "grind" rung that rewards patience without any risk layer yet.
- [ ] **Illegal freight tier: contraband loads, higher pay ceiling** *(Custom build)* — Same delivery loop, different cargo flag — contraband runs pay more but should trip your dispatch/police-alert system per your blueprint's heat mechanics.
- [ ] **Police/gang interception risk on illegal runs** *(Custom build)* — Random or dispatch-triggered ambush points on contraband routes — ties directly into the same territory/gang-rep systems from Phase 6 and your blueprint's criminal ladder, so build it to read from the same rep values rather than a standalone risk roll.
- [ ] **Trailer/cargo variety (flatbed, tanker, reefer, etc.)** *(verify current name)* — Different trailer types can gate different cargo categories (hazardous, refrigerated, oversized) as another progression axis within the job itself.

## 06 — Heists

Straight from your blueprint doc's four-tier table — street, local, major, signature. Build bottom-up; Tier 3–4 are genuinely bespoke dev work, not something you'll find off the shelf matching your exact numbers.

- [ ] **Tier 1 — street-level (store/ATM), 1–2 crew, minimal prep** *(Custom build)* — Build this one first as your template — prep item check, timed minigame or objective, payout, cooldown. Every later tier reuses this skeleton.
- [ ] **Tier 2 — local (jewelry/armored truck), prep items required** *(Custom build)* — Adds a real prep-item gate (thermite, disguises) sourced from Phase 5/6's criminal supply chains once those exist.
- [ ] **Tier 3 — major (bank/cargo ship), multi-stage, 3–5 crew** *(Custom build)* — Multiple linked objectives in one session, raises the city-wide police alert level per your blueprint's dispatch design.
- [ ] **Tier 4 — signature (federal reserve/casino), multi-session setup** *(Custom build)* — The big one — setup missions spread across sessions, full crew loadout, inside contact. Budget this as its own mini-project once Tiers 1–3 are proven out.
- [ ] **Per-head payout scaling + cooldowns wired to all tiers** *(Custom build)* — Payout-per-head should shrink as crew size grows (bigger job, not a bigger split) — build this into the shared heist skeleton once, not per-tier.

## 07 — Polish & cadence

Not a one-time phase — revisit this list once the above is playable.

- [ ] **Full playtest pass with the actual friend group** *(Ongoing)* — Nothing above substitutes for watching someone who isn't you try to use it cold.
- [ ] **Rebalance economy numbers against real playtime data** *(Ongoing)* — Your blueprint's numbers are a starting draft — watch actual payout-per-hour once people are playing and adjust.
- [ ] **Custom UI pass on borrowed resources** *(Ongoing)* — You mentioned wanting to re-skin whatever you pull in off the shelf — do this after function is proven, not before, so you're not re-skinning something you end up replacing.
- [ ] **Scheduled crew nights (turf wars, heist events)** *(Ongoing)* — Per your blueprint's Phase 3 roadmap — the calendar anchor that keeps a small roster showing up together.
- [ ] **Revisit this checklist and add the next batch** *(Ongoing)* — This is a living list, not a finish line — add rows as new ideas come up.

---

Companion to your [Los Santos Ledger](https://claude.ai/code/artifact/50edf7c3-a1b7-4181-b7b1-fc0ab08b6947) systems brief. Static reference — edit this file directly to update progress, it no longer tracks state in the browser.
