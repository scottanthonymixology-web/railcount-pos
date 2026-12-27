# RailCount POS — Rough Draft & Architecture Handoff

Everything built in this session is organized below so you can hand it straight to your partner, test the interactive rough draft together, and pick up implementation without losing context.

---

## 1. What’s Included in This Handoff

1. **Interactive Rough Draft (`railcount-pos-prototype.html`)**
   * Styled in your **dark slate & gold** palette (`#131416`, `#16171a`, `#191a1e`, `#1e2025`, `#26282e`, gold `#e5b54f`, and emerald `#10b981` / `#34d399` for active open tabs).
   * **Service Floor:** Switch venues (`SoCo` / `Marlo's`) and service areas (`Beer Garden`, `Main Bar Rail`, `Marlo's Lounge & Bar`). Available tables appear in dark slate; tables with open tabs highlight in emerald with live dollar totals. Tapping any table pops open the **Tab Drawer** to open a new tab, add items or custom rounds, split items into a separate tab, transfer a tab to another table (including merging if the target table already has an open tab), or settle and close.
   * **Floor Layout Editor:** Add round, square, or diamond tables, barriers, fixtures, and labels; drag elements across the grid canvas; edit `#`, `Size`, `Width`, `Height`, and `Revenue Center` in the bottom inspector bar; and publish changes back to the Service Floor.
   * **Menu Manager + Settings & Bulk Drawer:** Browse `Full menu`, `Items`, `Modifiers`, and `Price levels`, inspect/86 items on the right, and open **Settings & Bulk Tools** for bulk price adjustments with rounding rules, prep station reassignments, undo snapshots, tax rates, and allergen tags.

2. **Local-First Architecture & Sync Layer (`Dexie + Supabase Outbox`)**
   * `db.ts` schema using Dexie (`floorNodes`, `serviceTabs`, `syncOutbox`).
   * `useServiceFloor.ts` reactive live queries for floor elements and open tabs mapped by `tableId`.
   * `tabActions.ts` atomic transactions (`db.transaction('rw', ...)`) for opening tabs, adding items, transferring tabs, splitting items into a new tab, and closing tabs while appending entries to `syncOutbox`.
   * `syncWorker.ts` and `useOutboxSync.ts` for draining `syncOutbox` to Supabase (`onConflict: 'id'`) with retry tracking (`MAX_ATTEMPTS = 5`) and `online` / periodic triggers.

3. **Supabase Database Schema (`schema.sql`)**
   * Tables for `floor_nodes`, `service_tabs` (with `jsonb` line items), and `menu_items` (cents-based pricing, prep station, tax rate, allergen array, `is_86d`, `is_visible`).
   * Automatic `set_updated_at()` triggers and Row-Level Security (RLS) policies scoped by `venue_members`.

---

## 2. How to Share Everything With Your Partner

### Option A: Quickest Way (Send the Interactive Prototype + This Handoff)
1. Download or copy **`railcount-pos-prototype.html`** from the editor/artifact panel.
2. Download or copy **`railcount-partner-handoff.md`**.
3. Send both files to your partner via message, email, or AirDrop/Drive.
4. Your partner can double-click `railcount-pos-prototype.html` to open it in any browser (Chrome, Safari, Edge, mobile) and click through every screen immediately—no terminal, `npm install`, or database setup required.

### Option B: Put It in a Git Repo (Best for Ongoing Collaboration)
If you and your partner are coding together in a repository, organize the pieces cleanly:

```text
railcount-pos/
├── prototype/
│   └── railcount-pos-prototype.html
├── docs/
│   └── railcount-partner-handoff.md
├── supabase/
│   └── schema.sql
└── src/
    ├── db.ts
    ├── useServiceFloor.ts
    ├── tabActions.ts
    ├── syncWorker.ts
    └── useOutboxSync.ts
```

1. Create a repo (e.g., on GitHub/GitLab) and invite your partner as a collaborator.
2. Commit `railcount-pos-prototype.html` and `railcount-partner-handoff.md` first so your partner has a clickable visual reference right away.
3. Wire `src/` and `supabase/schema.sql` into your main app codebase as you connect live Supabase credentials.

---

## 3. Suggested Walkthrough Agenda With Your Partner

* **Step 1 — Service Flow (3 mins):** Open `railcount-pos-prototype.html` on **Service Floor**. Tap an available table (e.g., `20` or `106`), open a tab, watch it turn emerald, add a couple of items, split one item into a second tab, transfer the tab to another table, and close it.
* **Step 2 — Floor Map & Inspector (2 mins):** Switch to **Floor Layout Editor**, add a table or label, drag it on the canvas, tweak `#` and `Revenue Center` in the bottom bar, and click **Publish** to verify it updates the floor.
* **Step 3 — Menu & Bulk Tools (2 mins):** Switch to **Menu Manager**, check a few items on **Items**, open **Settings & Bulk Tools**, preview a price change or station update, apply it, and test **Undo Bulk Update**.
* **Step 4 — Sync & Schema Alignment (5 mins):** Review `db.ts`, `syncWorker.ts`, and `schema.sql` together to confirm table/column names (`venue_id`, `service_area_id`, camelCase ↔ snake_case mapping) match your existing RailCount tables.

---

## 4. Reference Code Blocks From This Session

### A. Dexie Database & Outbox (`db.ts`)
```typescript
import Dexie, { Table } from 'dexie';

export type TableShape = 'circle' | 'square' | 'diamond' | 'oval' | 'rect';
export type FloorNodeKind = 'table' | 'fixture' | 'label';
export type OutboxTable = 'service_tabs' | 'floor_nodes' | 'menu_items';

export interface FloorNode {
  id: string;
  serviceAreaId: string;
  label: string;
  shape: TableShape;
  xPct: number;
  yPct: number;
  wPx: number;
  hPx: number;
  rotation?: number;
  revenueCenter: string;
  kind: FloorNodeKind;
}

export interface TabLineItem {
  id: string;
  name: string;
  qty: number;
  priceCents: number;
  note?: string;
}

export interface ServiceTab {
  id: string;
  serviceAreaId: string;
  tableId: string | null;
  guestLabel: string;
  status: 'open' | 'closed';
  openedAt: string;
  closedAt?: string;
  updatedAt: string;
  items: TabLineItem[];
}

export interface SyncOutboxEntry {
  id?: number;
  table: OutboxTable;
  operation: 'UPSERT' | 'BULK_UPSERT';
  payload: unknown;
  createdAt: string;
  attempts?: number;
  lastError?: string;
}

class RailCountDB extends Dexie {
  floorNodes!: Table<FloorNode, string>;
  serviceTabs!: Table<ServiceTab, string>;
  syncOutbox!: Table<SyncOutboxEntry, number>;

  constructor() {
    super('RailCountPOS');
    this.version(1).stores({
      floorNodes: 'id, serviceAreaId, kind',
      serviceTabs: 'id, serviceAreaId, tableId, status, updatedAt',
      syncOutbox: '++id, table, createdAt',
    });
  }
}

export const db = new RailCountDB();
```

### B. Supabase Schema (`schema.sql`)
```sql
create extension if not exists "pgcrypto";

create table if not exists public.floor_nodes (
  id uuid primary key default gen_random_uuid(),
  venue_id uuid not null,
  service_area_id text not null,
  label text not null default '',
  shape text not null check (shape in ('circle', 'square', 'diamond', 'oval', 'rect')),
  kind text not null check (kind in ('table', 'fixture', 'label')),
  x_pct numeric(6, 2) not null check (x_pct >= 0 and x_pct <= 100),
  y_pct numeric(6, 2) not null check (y_pct >= 0 and y_pct <= 100),
  w_px integer not null check (w_px > 0),
  h_px integer not null check (h_px > 0),
  rotation numeric(6, 2) not null default 0,
  revenue_center text not null default 'None',
  published boolean not null default true,
  updated_at timestamptz not null default now()
);

create table if not exists public.service_tabs (
  id uuid primary key default gen_random_uuid(),
  venue_id uuid not null,
  service_area_id text not null,
  table_id uuid references public.floor_nodes(id) on delete set null,
  guest_label text not null,
  status text not null check (status in ('open', 'closed')),
  opened_at text not null,
  closed_at timestamptz,
  items jsonb not null default '[]'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table if not exists public.menu_items (
  id uuid primary key default gen_random_uuid(),
  venue_id uuid not null,
  category_id uuid,
  name text not null,
  price_cents integer not null check (price_cents >= 0),
  station_id text,
  tax_rate_id text,
  allergen_ids text[] not null default '{}',
  is_86d boolean not null default false,
  is_visible boolean not null default true,
  updated_at timestamptz not null default now()
);
```