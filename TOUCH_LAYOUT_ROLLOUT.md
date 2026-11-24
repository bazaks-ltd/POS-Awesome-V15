# Rollout: posawesome touch layout (cafeteria, 1024x768)

**Status:** prepared 2026-10-23, **not deployed**. Verified only on the local `pcare.local` site.
**Risk:** low. Opt-in per POS Profile; with the checkbox off the UI is byte-for-byte the stock layout.
**Change size:** 1 new stylesheet, small edits to 4 Vue files, 1 custom field.

## What ships
| File | Change |
|---|---|
| `frontend/src/posapp/styles/touch.css` | new; every rule scoped to `body.posa-touch` |
| `components/pos/Pos.vue` | adds/removes `posa-touch` on `<body>` from `pos_profile.posa_touch_layout` |
| `components/pos/ItemsSelector.vue` | category rail, skips the `max-height` code that collapsed the grid, no drag in touch mode |
| `components/pos/Invoice.vue`, `InvoiceSummary.vue` | class hooks only |
| `posawesome/fixtures/custom_field.json`, `hooks.py` | new Check field `POS Profile-posa_touch_layout` |

## Things to know first
- `apps/posawesome` has **only an `upstream` remote** (`bazaks-ltd/POS-Awesome-V15`), branch `pcare`, and **these changes are uncommitted**. Commit them and decide how production gets the commit (push to that remote, or whatever `bench update` pulls from today). I have not committed or pushed.
- `posawesome/public/dist` is **gitignored**. Production must run `bench build --app posawesome`; a git pull alone ships no UI change.
- Building needs `frontend/node_modules`. Use **npm** (`npm install` in `apps/posawesome/frontend`); the yarn cache on the dev machine is corrupted.
- The field is created by `bench migrate` (fixture sync). Migrate has blocked before on an unrelated doctype (`item_composition.json`, see memory), so a manual fallback is below.
- Browsers cache `posawesome.umd.js`. After deploy, the till needs a hard refresh (Ctrl+Shift+R) once, or the old UI stays.

## Before you start
- [ ] Quiet period, cashier available for 15 minutes, not mid-service.
- [ ] Fresh, verified DB backup: `bench --site <site> backup --with-files`, then check the file sizes.
- [ ] Note the current `Cafefacilities` setting for **Default Card View** (the touch layout forces card view; the stock layout is untouched).
- [ ] Agree who decides to roll back, and on what signal (see Rollback).

## Rollout (production bench)
1. **Commit and get the code onto the server** (your normal path; see above).
2. **Install frontend deps and build**
   ```bash
   cd apps/posawesome/frontend && npm install --no-audit --no-fund --no-package-lock
   cd ../../.. && bench build --app posawesome
   ```
3. **Create the field** (no behaviour change yet: it defaults to off)
   ```bash
   bench --site <site> migrate
   ```
   Confirm the field exists (prints `POS Profile-posa_touch_layout`, or `None` if missing):
   ```bash
   bench --site <site> execute frappe.db.exists --args '["Custom Field","POS Profile-posa_touch_layout"]'
   ```
   If migrate fails for an unrelated reason and it prints `None`, create it in the desk: *Customize Form > POS Profile > add Check field*, fieldname `posa_touch_layout`, label "Touch Layout (1024x768)", insert after `posa_default_card_view`.
4. **Restart and clear cache**
   ```bash
   bench --site <site> clear-cache
   bench restart        # supervisor/systemd per your setup
   ```
5. **Smoke test with the layout still OFF**: open `/app/posapp` after a hard refresh. It must look exactly as it does today. This proves the new bundle did not regress the stock UI.
6. **Turn it on**: POS Profile `Cafefacilities` > tick **Touch Layout (1024x768)** > Save. No restart needed.
7. **Cashier hard-refresh** the till (Ctrl+Shift+R). A new shift is not needed; an open shift keeps working.
8. **Verify on the real till (1024x768)**
   - [ ] Item grid scrolls by touch drag; category buttons filter it
   - [ ] Tap an item, then +/- and delete work
   - [ ] Total, PAY, Save & Clear, Load Drafts, Cancel Sale, Print Draft all visible without scrolling
   - [ ] Real sale: Cash, then Submit & Print, and the receipt prints
   - [ ] Real sale: Card and MAUCAS QR payment screens open and submit
   - [ ] Close shift dialog fits the screen and scrolls
   - [ ] Offline: unplug the network briefly; a sale still queues (posawesome's existing offline mode, which this change does not touch)

## Rollback (under a minute, no deploy)
**Untick the checkbox.** POS Profile `Cafefacilities` > untick **Touch Layout (1024x768)** > Save, then Ctrl+Shift+R on the till. The stock layout returns. The field is only read by the UI; nothing about invoices, stock, GL or printing depends on it.

Roll back if any of these happen during the first day:
- a cashier cannot add items, change quantity, or reach PAY or Submit
- a payment mode or the receipt print fails that worked before
- the item grid or cart is unreadable on the actual till screen

If the **stock** layout is also broken after the deploy (step 5 failed), roll back the code: check out the previous commit of `apps/posawesome`, `bench build --app posawesome`, `bench restart`, hard-refresh. The custom field can stay; it is harmless.

## Not covered by this change
- Payment screen is unchanged (works at this size; still shows net total, tax, sales person).
- Drafts and Returns dialogs not audited at this size.
- Portrait (768x1024) not checked.
- Held order numbers, modifiers and favourites remain Tilla backlog.
- No effect on Tilla; the cafeteria cutover runbook (`apps/tilla/docs/cutover-runbook.md`) still applies later.
