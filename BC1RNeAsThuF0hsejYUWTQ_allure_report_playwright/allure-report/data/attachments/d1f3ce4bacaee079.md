# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/ui/features/ui/dashboard/timeline/day-axis.feature.spec.js >> Pulpit day axis >> All-day items are summarised and empty days are explained
- Location: .features-gen/ui/features/ui/dashboard/timeline/day-axis.feature.spec.js:41:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('[data-day-timeline]').getByText('1 pozycja na cały dzień', { exact: true })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('[data-day-timeline]').getByText('1 pozycja na cały dzień', { exact: true }) with timeout 15000ms
  - waiting for locator('[data-day-timeline]').getByText('1 pozycja na cały dzień', { exact: true })

```

```yaml
- link "Przejdź do treści":
  - /url: "#main-content"
- banner:
  - link "LexOrdinis":
    - /url: /
  - button "Wpis czasu"
  - button "Wyszukaj w kancelarii ⌘/Ctrl K"
  - button "Pomoc"
  - link "Zgłoś problem":
    - /url: /pomoc/zgloszenia/nowe
  - link "Co nowego":
    - /url: /co-nowego
  - button "Przełącz na ciemny motyw"
  - button "Skróty klawiszowe"
  - link "QA LOCAL Lawyer 1":
    - /url: /profil
  - button "Wyloguj się"
- complementary:
  - navigation "Nawigacja główna":
    - paragraph: Kancelaria
    - button "Zwiń pasek boczny" [expanded]
    - paragraph: Praca kancelarii
    - link "Pulpit":
      - /url: /
    - link "Sprawy":
      - /url: /sprawy
    - link "Klienci":
      - /url: /klienci
    - link "Dokumenty":
      - /url: /dokumenty
    - link "Kalendarz":
      - /url: /kalendarz
    - link "Czas pracy":
      - /url: /czas-pracy
    - paragraph: Pozostałe
    - link "Moje konto":
      - /url: /profil
    - link "Pomoc (otwiera się w nowej karcie)":
      - /url: /pomoc
- main:
  - group:
    - heading "Mój pulpit" [level=1]
    - text: Piątek, 11 grudnia 2026
    - button "Więcej działań"
  - region "Oś dnia":
    - heading "Oś dnia" [level=2]
    - paragraph: Na dziś nie masz pozycji z godziną. · 1 pozycja na cały dzień
    - group "Dzień na osi":
      - button "Poprzedni dzień" [disabled]
      - text: Dziś
      - button "Następny dzień"
    - list "Dzisiejsze pozycje z godziną"
  - region "Moja agenda":
    - heading "Moja agenda" [level=2]
    - link "Otwórz kalendarz":
      - /url: /kalendarz
    - tablist "Grupy agendy":
      - tab "Dzisiaj 1 element" [selected]
      - tab "Najbliższe 7 dni 0 elementów"
    - tabpanel "Dzisiaj 1 element":
      - region "Dzisiaj":
        - article "QA-BDD-bdd-31e48fa0-ui-dashboard-all-day-3bdb8e42":
          - 'button "Oznacz jako wykonane: QA-BDD-bdd-31e48fa0-ui-dashboard-all-day-3bdb8e42"'
          - text: Cały dzień
          - heading "QA-BDD-bdd-31e48fa0-ui-dashboard-all-day-3bdb8e42" [level=4]
          - link "2026/118":
            - /url: /sprawy/01a2625b-647b-7b2e-bae2-3de85f204ed2
          - text: QA-BDD-bdd-31e48fa0-ui-matter-df9f35b1
          - 'button "Wpisz czas: QA-BDD-bdd-31e48fa0-ui-dashboard-all-day-3bdb8e42"'
          - 'button "Więcej działań: QA-BDD-bdd-31e48fa0-ui-dashboard-all-day-3bdb8e42"'
  - region "Ostatnio używane sprawy":
    - heading "Ostatnio używane sprawy" [level=2]
    - list:
      - listitem:
        - link "2026/013 Zawiadomienie o przestępstwie":
          - /url: /sprawy/147627ee-d78c-6cef-e799-2932d8d278d8
      - listitem:
        - link "2026/011 Umowa sprzedaży samochodu — wady":
          - /url: /sprawy/8cc9ce6a-45ea-026a-c2d8-f1ad85eb53e0
      - listitem:
        - link "2026/015 Konsultacja w sprawie darowizny":
          - /url: /sprawy/eb72835d-900a-0c0f-b18b-a8640dcef351
  - region "Mój czas dzisiaj":
    - heading "Mój czas dzisiaj" [level=2]
    - paragraph: 0:00 h
    - paragraph: Zapisany czas pracy, także niefakturowany.
    - link "Otwórz dzisiejszy dzień":
      - /url: /czas-pracy?widok=dzien&data=2026-12-11
```

# Test source

```ts
  26  | 
  27  | /** The member Pulpit (`/`): day axis, agenda, item card, today's time and the more-actions menu. */
  28  | export class CalendarDashboardPage {
  29  |     private readonly calendarPage: CalendarPage
  30  | 
  31  |     constructor(private readonly page: Page) {
  32  |         this.calendarPage = new CalendarPage(page)
  33  |     }
  34  | 
  35  |     async open(): Promise<void> {
  36  |         await this.page.goto('/')
  37  |         await expect(
  38  |             this.page.getByRole('heading', { level: 2, name: dashboard.agenda, exact: true }),
  39  |         ).toBeVisible()
  40  |     }
  41  | 
  42  |     /** The agenda heading, without navigating, so a mounted screen can be checked in place. */
  43  |     async expectAgendaVisible(): Promise<void> {
  44  |         await expect(
  45  |             this.page.getByRole('heading', { level: 2, name: dashboard.agenda, exact: true }),
  46  |         ).toBeVisible()
  47  |     }
  48  | 
  49  |     async expectOpenCalendarLink(): Promise<void> {
  50  |         const link = this.page.getByRole('link', { name: dashboard.openCalendar, exact: true })
  51  |         await expect(link).toBeVisible()
  52  |         await expect(link).toHaveAttribute('href', '/kalendarz')
  53  |     }
  54  | 
  55  |     async selectTodayTab(): Promise<void> {
  56  |         const tablist = this.page.getByRole('tablist', { name: dashboard.agendaGroups })
  57  |         const tab = tablist.getByRole('tab', {
  58  |             name: new RegExp(`^${escapeRegExp(dashboard.today)}\\b`, 'u'),
  59  |         })
  60  |         await expect(tab).toBeVisible()
  61  |         await tab.click()
  62  |         await expect(tab).toHaveAttribute('aria-selected', 'true')
  63  |     }
  64  | 
  65  |     async selectUpcomingTab(days: 7 | 14 | 30): Promise<void> {
  66  |         const tabLabel = interpolate(dashboard.upcoming_many, { count: days })
  67  |         const tablist = this.page.getByRole('tablist', { name: dashboard.agendaGroups })
  68  |         const tab = tablist.getByRole('tab', {
  69  |             name: new RegExp(`^${escapeRegExp(tabLabel)}\\b`, 'u'),
  70  |         })
  71  |         await expect(tab).toBeVisible()
  72  |         await tab.click()
  73  |         await expect(tab).toHaveAttribute('aria-selected', 'true')
  74  |     }
  75  | 
  76  |     async selectUpcomingRange(days: 7 | 14 | 30): Promise<void> {
  77  |         const optionLabel = interpolate(dashboard.rangeOption_many, { count: days })
  78  |         const group = this.page.getByRole('group', { name: dashboard.range })
  79  |         const button = group.getByRole('button', { name: optionLabel, exact: true })
  80  |         await expect(button).toBeVisible()
  81  |         await button.click()
  82  |         await expect(button).toHaveAttribute('aria-pressed', 'true')
  83  |     }
  84  | 
  85  |     async expectAgendaItemVisible(title: string): Promise<void> {
  86  |         await expect(this.agendaRow(title)).toBeVisible()
  87  |     }
  88  | 
  89  |     // ── Day axis ─────────────────────────────────────────────────────────────────────────────
  90  | 
  91  |     timeline(): Locator {
  92  |         return this.page.locator('[data-day-timeline]')
  93  |     }
  94  | 
  95  |     timelineMarkers(): Locator {
  96  |         return this.timeline().locator('[data-timeline-block]')
  97  |     }
  98  | 
  99  |     marker(id: string): Locator {
  100 |         return this.timeline().locator(`[data-timeline-block="${id}"]`)
  101 |     }
  102 | 
  103 |     async expectTimelineMarker(input: {
  104 |         id: string
  105 |         time: string
  106 |         title: string
  107 |         type: string
  108 |     }): Promise<void> {
  109 |         const marker = this.marker(input.id)
  110 |         await expect(marker).toBeVisible()
  111 |         await expect(marker).toHaveAttribute(
  112 |             'aria-label',
  113 |             interpolate(dashboard.timeline.marker, input),
  114 |         )
  115 |     }
  116 | 
  117 |     async expectTimelineHour(label: string): Promise<void> {
  118 |         await expect(this.timeline().getByText(label, { exact: true }).first()).toBeVisible()
  119 |     }
  120 | 
  121 |     async expectTimelineAllDay(count: number): Promise<void> {
  122 |         await expect(
  123 |             this.timeline().getByText(plural(dashboard.timeline, 'allDay', count), {
  124 |                 exact: true,
  125 |             }),
> 126 |         ).toBeVisible()
      |           ^ Error: expect(locator).toBeVisible() failed
  127 |     }
  128 | 
  129 |     async expectTimelineEmptyToday(): Promise<void> {
  130 |         await expect(
  131 |             this.timeline().getByText(dashboard.timeline.empty, { exact: true }),
  132 |         ).toBeVisible()
  133 |     }
  134 | 
  135 |     async expectTimelineEmptyDay(): Promise<void> {
  136 |         await expect(
  137 |             this.timeline().getByText(dashboard.timeline.emptyDay, { exact: true }),
  138 |         ).toBeVisible()
  139 |     }
  140 | 
  141 |     async nextDay(): Promise<void> {
  142 |         await this.page
  143 |             .getByRole('button', { name: dashboard.timeline.nextDay, exact: true })
  144 |             .click()
  145 |     }
  146 | 
  147 |     async previousDay(): Promise<void> {
  148 |         await this.page
  149 |             .getByRole('button', { name: dashboard.timeline.previousDay, exact: true })
  150 |             .click()
  151 |     }
  152 | 
  153 |     async backToToday(): Promise<void> {
  154 |         await this.page
  155 |             .getByRole('button', { name: dashboard.timeline.backToday, exact: true })
  156 |             .click()
  157 |     }
  158 | 
  159 |     async expectDayLabel(label: string): Promise<void> {
  160 |         await expect(this.page.locator('[data-timeline-day]')).toHaveText(label)
  161 |     }
  162 | 
  163 |     async expectPreviousDayDisabled(): Promise<void> {
  164 |         await expect(
  165 |             this.page.getByRole('button', {
  166 |                 name: dashboard.timeline.previousDay,
  167 |                 exact: true,
  168 |             }),
  169 |         ).toBeDisabled()
  170 |     }
  171 | 
  172 |     async expectNextDayDisabled(): Promise<void> {
  173 |         await expect(
  174 |             this.page.getByRole('button', { name: dashboard.timeline.nextDay, exact: true }),
  175 |         ).toBeDisabled()
  176 |     }
  177 | 
  178 |     async expectBackTodayVisible(): Promise<void> {
  179 |         await expect(
  180 |             this.page.getByRole('button', { name: dashboard.timeline.backToday, exact: true }),
  181 |         ).toBeVisible()
  182 |     }
  183 | 
  184 |     // ── Item card ────────────────────────────────────────────────────────────────────────────
  185 | 
  186 |     itemCard(title: string): Locator {
  187 |         return this.page
  188 |             .locator('[data-radix-popper-content-wrapper]')
  189 |             .filter({ hasText: title })
  190 |             .first()
  191 |     }
  192 | 
  193 |     async openMarker(id: string): Promise<void> {
  194 |         await this.marker(id).click()
  195 |     }
  196 | 
  197 |     async expectItemCard(input: {
  198 |         title: string
  199 |         time: string
  200 |         type: string
  201 |         matterNumber: string
  202 |         matterTitle: string
  203 |         matterHref?: string
  204 |         location?: string
  205 |     }): Promise<void> {
  206 |         const card = this.itemCard(input.title)
  207 |         await expect(card).toBeVisible()
  208 |         await expect(card).toContainText(`${input.time} · ${input.type}`)
  209 |         await expect(card.getByRole('heading', { level: 3, name: input.title, exact: true })).toBeVisible()
  210 |         const matterLink = card.getByRole('link', { name: input.matterNumber, exact: true })
  211 |         await expect(matterLink).toBeVisible()
  212 |         if (input.matterHref !== undefined) {
  213 |             await expect(matterLink).toHaveAttribute('href', input.matterHref)
  214 |         }
  215 |         await expect(card).toContainText(input.matterTitle)
  216 |         if (input.location !== undefined) {
  217 |             await expect(card.getByText(input.location, { exact: true })).toBeVisible()
  218 |         }
  219 |         await expect(
  220 |             card.getByRole('button', { name: calendar.logTime, exact: true }),
  221 |         ).toBeVisible()
  222 |         await expect(
  223 |             card.getByRole('button', { name: dashboard.timeline.done, exact: true }),
  224 |         ).toBeVisible()
  225 |         await expect(
  226 |             card.getByRole('button', { name: dashboard.timeline.showInAgenda, exact: true }),
```