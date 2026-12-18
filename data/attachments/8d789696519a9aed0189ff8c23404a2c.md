# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/trial-signup.spec.ts >> a clinic starts a 30-day trial and signs in by its own code
- Location: e2e/journeys/trial-signup.spec.ts:13:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('combobox', { name: 'What kind of facility?' })

```

# Page snapshot

```yaml
- generic [ref=e4]:
  - generic [ref=e5]:
    - heading "Try MedBrains free for 30 days" [level=1] [ref=e6]
    - paragraph [ref=e7]: No card needed. Your own hospital, your own code, every module your facility uses.
  - alert "Trials start on app.medbrains.in" [ref=e8]:
    - generic [ref=e14]:
      - generic [ref=e15]: Trials start on app.medbrains.in
      - generic [ref=e17]: This server belongs to a hospital and does not take sign-ups. Start a trial at app.medbrains.in, or write to hello@medbrains.in.
```

# Test source

```ts
  1  | /**
  2  |  * A clinic owner finds MedBrains and starts a trial without talking to
  3  |  * anyone: says what the facility is and where it should run, sees what that
  4  |  * takes, names the hospital, and lands signed in on their own dashboard.
  5  |  * Then their staff can find the hospital by its code.
  6  |  *
  7  |  * Needs the backend started with TRIAL_SIGNUP=open (the trial server).
  8  |  */
  9  | import { expect, test } from "@playwright/test";
  10 | 
  11 | test.use({ storageState: { cookies: [], origins: [] } });
  12 | 
  13 | test("a clinic starts a 30-day trial and signs in by its own code", async ({ page }) => {
  14 |   const tag = `${Date.now().toString(36)}${Math.floor(Math.random() * 100)}`.toUpperCase();
  15 |   await page.goto("/trial");
  16 |   await expect(page.getByRole("heading", { name: /Try MedBrains free for 30 days/ })).toBeVisible();
  17 | 
> 18 |   await page.getByRole("combobox", { name: "What kind of facility?" }).click();
     |                                                                        ^ Error: locator.click: Test timeout of 30000ms exceeded.
  19 |   await page.getByRole("option", { name: "Clinic", exact: true }).click();
  20 |   await page.getByRole("textbox", { name: "Beds" }).fill("0");
  21 |   await page.getByRole("textbox", { name: "Staff who will sign in" }).fill("8");
  22 | 
  23 |   const preview = page.getByTestId("sizing-preview");
  24 |   await page.getByText("On your premises").click();
  25 |   await expect(preview.getByText("Hardware to buy")).toBeVisible();
  26 |   await expect(preview.getByText(/we send the licence and installer/)).toBeVisible();
  27 |   await page.getByText("Your own cloud server").click();
  28 |   await expect(preview.getByText(/Server cost about ₹[\d,]+ a month/)).toBeVisible();
  29 |   await expect(preview.getByText(/Small · 2 vCPU, 4 GB RAM/)).toBeVisible();
  30 |   await page.getByText("Our cloud", { exact: true }).click();
  31 |   await expect(preview.getByText("Infrastructure is included on our cloud.")).toBeVisible();
  32 |   await page.getByRole("button", { name: "Continue" }).click();
  33 | 
  34 |   const form = page.getByRole("form", { name: "Your hospital" });
  35 |   await form.getByRole("textbox", { name: "Hospital name" }).fill(`Sunrise ${tag} Clinic`);
  36 |   // The code is suggested from the name, ready for staff to type.
  37 |   await expect(form.getByRole("textbox", { name: "Hospital code" })).toHaveValue(
  38 |     `SUNRISE${tag}`.slice(0, 12),
  39 |   );
  40 |   await form.getByRole("textbox", { name: "Hospital code" }).fill(`SUN${tag}`);
  41 |   await form.getByRole("textbox", { name: "Your full name" }).fill("Dr Meena Raj");
  42 |   await form.getByRole("textbox", { name: "Work email" }).fill(`meena@sunrise-${tag.toLowerCase()}.example`);
  43 |   await form.getByRole("textbox", { name: "Username" }).fill(`meena_${tag.toLowerCase()}`);
  44 |   await form.locator("input[type=password]").fill("Sunrise#2026x");
  45 |   await form.getByRole("button", { name: "Start my free trial" }).click();
  46 |   await expect(page).toHaveURL(/\/dashboard$/, { timeout: 20_000 });
  47 | 
  48 |   // A colleague on another device starts from the code.
  49 |   const colleague = await page.context().browser()?.newContext();
  50 |   const other = await colleague?.newPage();
  51 |   if (!other) throw new Error("no second browser context");
  52 |   await other.goto("/login");
  53 |   await other.getByRole("textbox", { name: /Hospital code/i }).fill(`SUN${tag}`);
  54 |   await other.getByRole("button", { name: /Continue/i }).click();
  55 |   await expect(other.getByTestId("login-hospital-name")).toHaveText(`Sunrise ${tag} Clinic`);
  56 |   await colleague?.close();
  57 | });
  58 | 
```