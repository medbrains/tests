# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/collect-anywhere.spec.ts >> (a) the lab desk takes the lab's dues from the chip in two moves, and never sees All dues
- Location: e2e/journeys/collect-anywhere.spec.ts:46:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: due chip is visible

expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: '₹1,200.00 due · Collect' })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - due chip is visible getByRole('button', { name: '₹1,200.00 due · Collect' }) with timeout 10000ms
  - waiting for getByRole('button', { name: '₹1,200.00 due · Collect' })

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: A
  - paragraph: Anan lab_technician
  - paragraph: lab technician
- navigation:
  - heading "Laboratory (LIS)" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Laboratory Add to favourites":
    - /url: /lab
    - text: Laboratory
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · d1567a4 · Dec 24, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Laboratory":
          - /url: /lab
      - listitem:
        - link "Orders":
          - /url: /lab/orders
      - listitem: New
  - heading "New Lab Order" [level=1]
  - button "Laboratory":
    - img
    - text: Laboratory
  - radiogroup "Order type":
    - radio "Walk-in (no doctor's order here)" [checked]
    - text: Walk-in (no doctor's order here)
    - radio "Against a visit"
    - text: Against a visit
  - text: Patient
  - img
  - textbox "Patient":
    - /placeholder: Search by name, phone, UHID or Aadhaar
    - text: E2E1798101691814 Patient1798101691814 (UHID-00004)
  - alert "Patient alerts couldn't load. Check allergies before prescribing":
    - img
    - text: Patient alerts couldn't load. Check allergies before prescribing
    - button "Try again"
  - paragraph: Tests
  - text: Add a test
  - img
  - textbox "Add a test":
    - /placeholder: Search by test name, code, short name (CBC, LFT) or LOINC...
  - paragraph: No tests yet — search above and pick each one.
  - paragraph: Referred by
  - radiogroup "Referred by":
    - radio "Self" [checked]
    - text: Self
    - radio "Hospital doctor"
    - text: Hospital doctor
    - radio "Outside doctor"
    - text: Outside doctor
  - text: Priority
  - combobox "Priority": Routine
  - img
  - text: Clinical history
  - textbox "Clinical history":
    - /placeholder: e.g. fever 3 days
  - button "Book tests and raise bill"
```

# Test source

```ts
  1  | /**
  2  |  * Accessibility and reachability checks every journey runs on the screens it
  3  |  * visits (WCAG 2.2 AA — medbrains/docs/WCAG-2.2-RULES.md).
  4  |  */
  5  | import { expect, type Locator, type Page } from "@playwright/test";
  6  | import axe from "axe-core";
  7  | 
  8  | const AA_TAGS = ["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"];
  9  | 
  10 | /**
  11 |  * Violations already present on a screen before this work, by axe rule id.
  12 |  * A journey fails on anything new; an entry here is debt with a name, to be
  13 |  * removed when fixed — never a place to hide a new finding.
  14 |  */
  15 | const KNOWN: Record<string, readonly string[]> = {};
  16 | 
  17 | /** axe WCAG 2.2 AA on the page's main region; fails on any unrecorded violation. */
  18 | export async function expectScreenAccessible(page: Page, screen: string): Promise<void> {
  19 |   await waitForSettledScreen(page);
  20 |   await page.addScriptTag({ content: axe.source });
  21 |   const violations = await page.evaluate(async (tags) => {
  22 |     const root = document.querySelector("main") ?? document;
  23 |     const result = await (window as unknown as { axe: typeof axe }).axe.run(root, {
  24 |       runOnly: { type: "tag", values: tags },
  25 |       resultTypes: ["violations"],
  26 |     });
  27 |     return result.violations.map((v) => ({
  28 |       id: v.id,
  29 |       impact: v.impact,
  30 |       help: v.help,
  31 |       nodes: v.nodes.slice(0, 3).map((n) => ({
  32 |         target: n.target.join(" "),
  33 |         html: n.html.slice(0, 160),
  34 |         why: n.failureSummary?.split("\n").slice(1, 2).join(" ").trim(),
  35 |       })),
  36 |     }));
  37 |   }, AA_TAGS);
  38 |   const known = new Set(KNOWN[screen] ?? []);
  39 |   const fresh = violations.filter((v) => !known.has(v.id));
  40 |   expect(fresh, `${screen}: WCAG 2.2 AA violations\n${JSON.stringify(fresh, null, 2)}`).toEqual([]);
  41 | }
  42 | 
  43 | /**
  44 |  * The control is there, enabled, reachable by keyboard, and nothing covers it:
  45 |  * a trial click fails when another element (a floating launcher, an overlay)
  46 |  * would receive the click instead.
  47 |  */
  48 | export async function expectUsable(control: Locator, name: string): Promise<void> {
> 49 |   await expect(control, `${name} is visible`).toBeVisible();
     |                                               ^ Error: due chip is visible
  50 |   await expect(control, `${name} is enabled`).toBeEnabled();
  51 |   // A live list re-renders its rows on every poll, which can steal focus
  52 |   // between focus() and the check; retry until focus holds.
  53 |   await expect(async () => {
  54 |     await control.focus();
  55 |     await expect(control, `${name} is keyboard focusable`).toBeFocused({ timeout: 1_000 });
  56 |   }).toPass({ timeout: 10_000 });
  57 |   await control.click({ trial: true, timeout: 5_000 });
  58 | }
  59 | 
  60 | /**
  61 |  * The screen has settled: the loading skeleton is gone and every finite
  62 |  * animation (page fade-in, drawer slide) has finished. Scanning earlier caught
  63 |  * text half-way through a fade and reported contrast the user never sees.
  64 |  * Infinite decorative loops are ignored. No fixed sleeps.
  65 |  */
  66 | export async function waitForSettledScreen(page: Page): Promise<void> {
  67 |   await expect(page.getByRole("status", { name: "Loading page" })).toHaveCount(0, {
  68 |     timeout: 20_000,
  69 |   });
  70 |   await page.waitForFunction(
  71 |     () =>
  72 |       document
  73 |         .getAnimations()
  74 |         .every(
  75 |           (a) =>
  76 |             a.playState !== "running" ||
  77 |             a.effect?.getComputedTiming().iterations === Number.POSITIVE_INFINITY,
  78 |         ),
  79 |     undefined,
  80 |     { timeout: 10_000 },
  81 |   );
  82 | }
  83 | 
```