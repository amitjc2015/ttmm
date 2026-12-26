# TTMM: feature development request

**Goal.** Let friends and family record shared costs for a short time and see one thing clearly: the total each person owes or gets back.

**Scope rule.** No accounts, no payments, no bank links, no server. If a feature needs personal or financial data, it is out.

## Privacy requirements (apply to every feature)

| # | Requirement | How v1 meets it |
|---|---|---|
| P1 | Collect nicknames only. No email, phone, address or photo | No such fields exist |
| P2 | Catch sensitive data typed by mistake | Text that looks like an email, or has 9 or more digits in a row, is refused |
| P3 | Group data never leaves the device unless the person sends it | No analytics or outside files; the page's security policy blocks network requests from its code |
| P4 | Details are temporary | Entries are erased 15, 30, 60 or 90 days after the last change. Totals stay |
| P5 | The person who creates the group decides what others see | Each link shows either totals and expenses, or totals only |
| P6 | Shared copies can be protected | Optional passphrase encryption (AES-GCM) on links and backups |

Data on the device itself is not encrypted. Anyone who can open the browser on that phone can read it.

## Features built in v1

"Market" shows where the feature sits in existing apps. "Tier" is the suggestion if you charge later. Nothing is locked today.

| Feature | Market | Tier | Done when |
|---|---|---|---|
| Unlimited groups and expenses | Splitwise free stops at about 4 expenses a day [1][2] | Free | No cap on daily entries |
| Equal, exact, percent and share splits | Splitwise free [2] | Free | Shares always add up to the total, to the cent |
| Equal split plus extras | Common in splitters | Free | One person can carry an added amount |
| Item-by-item split with tax and tip | Sources differ on whether Splitwise charges [2][3] | Pro | Tax and tip follow what each person had |
| Several people paying one bill | Common in splitters | Free | Payer amounts must equal the bill |
| Fewer payments (simplify debts) | Splitwise [2] | Free | Balances are the same with it on or off |
| Record a payment by hand | Splitwise [2] | Free | Balance updates, no money moves |
| Whose turn to pay next | Splitwise [4] | Free | Names the person furthest behind |
| Refunds and money coming in | Common in splitters | Free | Reverses the split |
| Repeating expenses | Settle Up paid [5]; Splitwise [2] | Pro | Missed dates are added on next open |
| Many currencies, rate typed by hand | Splitwise Pro converts automatically [3] | Pro | Rate is stored with the expense |
| Calculator in amount boxes | Tricount [6] | Free | `20+28.50` works |
| Search and filters | Splitwise Pro [3] | Pro | Text, category and person |
| Spending insights | Splitwise Pro [3]; Settle Up paid [5] | Pro | By category, paid and share |
| Saved default split | Splitwise Pro [3] | Pro | New expenses start with it |
| Spreadsheet export | Settle Up paid [5] | Pro | Opens in Excel, Sheets, Numbers |
| Offline use | Tricount [6] | Free | Opens with no connection after the first visit |
| View-only link to a group | New here: no server or account | Free | Opens the group read-only on any device. The group is carried in the part of the link after `#`, which browsers do not send to the server [9] |
| Backup, restore and combine copies | New here: replaces cloud sync | Free | Combining never counts an entry twice |
| Reduce a group to totals | New here | Free | Entries go, every balance is unchanged |
| Color themes: Modern, Cool, Professional, Elegant | Common in splitters | Free | Choice is remembered on that device |
| Undo delete, activity list | Common in splitters | Free | Delete can be undone for 8 seconds |

## How sharing works

1. The creator's browser holds the group. Only that copy can be changed.
2. **Share** makes a link that carries a copy of the group as it is at that moment.
3. Others open it and see balances, who pays whom, expenses and insights. Nothing is saved to their device's group list.
4. After changes, the creator sends a new link. Old links keep showing the old copy.

Limits: a link cannot be taken back. Expenses stop showing after the group's keep period, but stay inside the link, so use a passphrase or "Totals only" when that matters. Very large groups make long links that some apps may cut.

## Later requests

| Request | Size | Condition |
|---|---|---|
| Import a Splitwise or Tricount export | M | Drop real names, ask for nicknames |
| Receipt reading on the device | L | Photo is never uploaded or saved; card digits are removed |
| Gujarati, Hindi and other languages | M | Move screen text to one file |
| Live shared groups | L | Needs a server. Only with end-to-end encryption and expiry |

## Left out on purpose

- Paying through the app, wallet links and cards
- Bank or card transaction import
- Stored receipt photos, contacts, email or text reminders, ads

## Freemium note

GitHub Pages only serves files, so any "Pro" lock inside this page could be removed by editing the page. Keep v1 fully free. Charge only once there is something a server provides, such as encrypted live groups.

## How long data really lasts

- **Chrome, Edge, Firefox, Android:** stays until the person clears site data. Private windows lose it on close.
- **Safari, iPhone, iPad:** Safari can erase site data after 7 days of use without a visit to the site [7]. Pages added to the Home Screen are exempt [8]. To rely on 15 days there, add it to the Home Screen before entering data, since that version keeps separate data.
- **GitHub Pages:** all project sites under one `username.github.io` share browser storage. Do not host untrusted code on the same account, or use a custom domain.

## Sources

1. Splitwise on the App Store: https://apps.apple.com/us/app/splitwise/id458023433
2. Money Crashers review: https://www.moneycrashers.com/splitwise-review/
3. Android Central, Pro feature list: https://www.androidcentral.com/apps-software/the-app-splitwise-is-the-best-hack-to-split-group-trip-expenses-in-2026
4. Splitwise store description: https://similarweb.com/app/google/com.Splitwise.SplitwiseMobile/vs/com.tribab.tricount.android
5. IONOS comparison (Settle Up): https://www.ionos.com/digitalguide/online-marketing/web-analytics/best-bill-splitting-apps/
6. IONOS comparison (Tricount): https://www.ionos.co.uk/digitalguide/online-marketing/web-analytics/best-bill-splitting-apps/
7. WebKit storage policy: https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/
8. WebKit bug tracker, Home Screen exemption: https://bugs.webkit.org/show_bug.cgi?id=209501
9. MDN, URL fragments are not sent to the server: https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment

"Common in splitters" rows are general knowledge, not checked against a source.
