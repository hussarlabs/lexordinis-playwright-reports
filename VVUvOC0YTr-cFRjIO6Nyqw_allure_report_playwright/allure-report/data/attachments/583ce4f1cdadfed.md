# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/ui/features/ui/billing/statements/manage-draft-statement.feature.spec.js >> Manage draft billing statements in the UI >> Creating, correcting, refreshing and discarding a draft statement
- Location: .features-gen/ui/features/ui/billing/statements/manage-draft-statement.feature.spec.js:6:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('dialog', { name: 'Nowa pozycja dodatkowa' }).getByLabel('Kwota netto (PLN)', { exact: true })

```

# Page snapshot

```yaml
- generic:
  - generic [aria-hidden]:
    - generic:
      - link:
        - /url: "#main-content"
        - text: Przejdź do treści
      - banner:
        - link:
          - /url: /
          - generic: LexOrdinis
        - generic:
          - button:
            - generic: Wpis czasu
          - button:
            - generic: Wyszukaj w kancelarii
            - generic: ⌘/Ctrl K
          - button
          - button
          - button
        - generic:
          - link:
            - /url: /profil
            - generic: QA LOCAL Admin 1
          - generic:
            - generic:
              - button: Wyloguj się
      - generic:
        - complementary:
          - navigation:
            - generic:
              - paragraph: Kancelaria
              - button [expanded]
            - generic:
              - generic:
                - generic:
                  - paragraph: Praca kancelarii
                  - generic:
                    - link:
                      - /url: /
                      - generic: Pulpit
                    - link:
                      - /url: /sprawy
                      - generic: Sprawy
                    - link:
                      - /url: /klienci
                      - generic: Klienci
                    - link:
                      - /url: /dokumenty
                      - generic: Dokumenty
                    - link:
                      - /url: /kalendarz
                      - generic: Kalendarz
                    - link:
                      - /url: /czas-pracy
                      - generic: Czas pracy
                    - link:
                      - /url: /czas-zespolu
                      - generic: Czas zespołu
                    - link:
                      - /url: /rozliczenia
                      - generic: Rozliczenia
                - generic:
                  - paragraph: Pozostałe
                  - generic:
                    - link:
                      - /url: /profil
                      - generic: Moje konto
                    - link:
                      - /url: /pomoc
                      - generic: Pomoc
                      - generic: (otwiera się w nowej karcie)
                - generic:
                  - paragraph: Administracja
                  - link:
                    - /url: /administracja
                    - generic: Ustawienia kancelarii
        - main:
          - generic:
            - generic:
              - group:
                - generic:
                  - link:
                    - /url: /rozliczenia
                    - generic: "Wróć do: Rozliczenia"
                  - generic [aria-hidden]: /
                  - navigation:
                    - list:
                      - listitem: Zestawienie · QA-BDD-bdd-d8b10a40-ui-billing-client-d3fec380 · grudzień 2026
                - generic:
                  - generic:
                    - heading [level=1]: Zestawienie · QA-BDD-bdd-d8b10a40-ui-billing-client-d3fec380 · grudzień 2026
                  - generic:
                    - link:
                      - /url: /rozliczenia/klient/01a25800-63bd-7b90-bbc5-49f68471aaa3
                      - text: Ustalenia klienta
                    - button
              - generic:
                - generic:
                  - paragraph: "Szablon: Klasyczny (domyślny)"
                - generic:
                  - generic:
                    - button: Dodaj pozycję
                    - button: Odśwież projekt
                    - button: Odrzuć projekt
                    - button: Podgląd PDF
                    - button: Wystaw zestawienie
                - generic:
                  - generic:
                    - paragraph: Można wystawić, ale brakuje danych
                    - list:
                      - listitem:
                        - generic: Brak NIP klienta.
                        - link:
                          - /url: /klienci/01a25800-63bd-7b90-bbc5-49f68471aaa3/edycja
                          - text: Uzupełnij kartę klienta
                - list:
                  - listitem: 1 pozycja
                  - listitem: 0 wpisów z wcześniejszego miesiąca
                  - listitem: 0 zmienionych pozycji do sprawdzenia
                  - listitem: "Zaokrąglanie: co 15 min"
                - region:
                  - heading [level=2]: Wersje zestawienia
                  - list:
                    - listitem:
                      - generic: v1
                      - generic: Projekt
                      - generic: Wersja bieżąca
                - article:
                  - region:
                    - generic: Kancelaria QA LOCAL
                    - generic: Nagłówek PDF po wystawieniu
                  - generic:
                    - heading [level=2]: QA-BDD-bdd-d8b10a40-ui-billing-client-d3fec380
                    - paragraph: grudzień 2026
                  - generic:
                    - generic:
                      - table:
                        - rowgroup:
                          - row:
                            - columnheader: Opis czynności
                            - columnheader: Czas zapisany
                            - columnheader: Czas do rozliczenia
                            - columnheader: Czas po zaokrągleniu
                            - columnheader: Stawka netto / godz.
                            - columnheader: Kwota netto
                            - columnheader: Działania
                        - rowgroup:
                          - row:
                            - rowheader:
                              - link:
                                - /url: /sprawy/01a25800-63c9-7f9a-b925-933ca11ee656
                                - text: 2026/064 · QA-BDD-bdd-d8b10a40-ui-billing-matter-825495cd
                          - row:
                            - cell:
                              - generic:
                                - paragraph: QA-BDD-bdd-d8b10a40-ui-billing-time-3cff789a
                                - paragraph: 09.12.2026 · QA LOCAL Admin 1
                            - cell: 1:00 h
                            - cell: 1:00 h
                            - cell: 1:00 h
                            - cell: 400,00 PLN
                            - cell: 400,00 PLN
                            - cell:
                              - button
                          - row:
                            - cell: Suma w sprawie 2026/064
                            - cell: 1:00 h
                            - cell
                            - cell: 400,00 PLN
                            - cell
                        - rowgroup:
                          - row:
                            - cell: Łącznie netto
                            - cell: 1:00 h
                            - cell
                            - cell: 400,00 PLN
                            - cell
  - dialog [ref=e2]:
    - generic [ref=e3]:
      - heading "Nowa pozycja dodatkowa" [level=2] [ref=e4]
      - paragraph [ref=e5]: Na przykład premia za sukces albo opłata. Pozycja trafia do wybranej sprawy lub do pozycji klienta bez sprawy.
    - generic [ref=e6]:
      - generic [ref=e7]:
        - generic [ref=e8]: Sprawa
        - combobox "Sprawa" [ref=e9]:
          - generic: Pozycja klienta bez sprawy
        - combobox [aria-hidden] [ref=e10]
      - generic [ref=e11]:
        - generic [ref=e12]: Kwota netto
        - textbox "Kwota netto" [ref=e13]
        - paragraph [ref=e14]: Na przykład 450,00. Najwyżej dwa miejsca po przecinku.
      - generic [ref=e15]:
        - generic [ref=e16]: Opis na zestawieniu
        - textbox "Opis na zestawieniu" [active] [ref=e17]: QA-BDD-bdd-d8b10a40-ui-billing-line-c573869b
      - generic [ref=e18]:
        - generic [ref=e19]: Opis angielski
        - textbox "Opis angielski" [ref=e20]
        - paragraph [ref=e21]: Wymagany przy zestawieniu w języku angielskim.
      - generic [ref=e22]:
        - generic [ref=e23]: Data pozycji
        - textbox "Data pozycji" [ref=e24]
        - paragraph [ref=e25]: Nieobowiązkowa. Bez daty pozycja liczy się do limitu wynagrodzenia na ostatni dzień miesiąca zestawienia.
      - generic [ref=e26]:
        - button "Zapisz" [ref=e27]
        - button "Anuluj" [ref=e28]
    - button "Zamknij" [ref=e29]
```

# Test source

```ts
  78  | 
  79  |         await dialog.getByLabel(billing.dialog.amountHourly, { exact: true }).fill(input.amountPln)
  80  |         await dialog
  81  |             .getByLabel(billing.dialog.effectiveFrom, { exact: true })
  82  |             .fill(input.effectiveFrom)
  83  | 
  84  |         const [response] = await Promise.all([
  85  |             this.page.waitForResponse((res) =>
  86  |                 isMatchingApiCall(res, `/api/v1/billing/clients/${clientId}/arrangements`, 'POST'),
  87  |             ),
  88  |             dialog.getByRole('button', { name: billing.dialog.save, exact: true }).click(),
  89  |         ])
  90  |         expect(
  91  |             response.status(),
  92  |             `expected POST /api/v1/billing/clients/${clientId}/arrangements to return 201`,
  93  |         ).toBe(201)
  94  | 
  95  |         await expect(dialog).toBeHidden()
  96  |         await expectStatusNotification(this.page, billing.dialog.savedClient)
  97  |     }
  98  | 
  99  |     async expectCurrentHourlyArrangementAndHistory(): Promise<void> {
  100 |         await expect(this.page.getByText(billing.section.current, { exact: true })).toBeVisible()
  101 |         await expect(this.page.getByText(billing.section.none, { exact: true })).toBeHidden()
  102 |         await expect(
  103 |             this.page.getByText(billing.method.Hourly, { exact: true }).first(),
  104 |         ).toBeVisible()
  105 | 
  106 |         const historyTable = this.page.getByRole('table', { name: billing.history.title })
  107 |         await expect(historyTable).toBeVisible()
  108 |         await expect(
  109 |             historyTable.getByRole('row').filter({ hasText: billing.method.Hourly }).first(),
  110 |         ).toBeVisible()
  111 |     }
  112 | 
  113 |     async expectClientInMonthTable(clientName: string, stateLabel: string): Promise<void> {
  114 |         const table = this.monthTable()
  115 |         await expect(table).toBeVisible()
  116 |         const row = table.getByRole('row').filter({ hasText: clientName })
  117 |         await expect(row).toBeVisible()
  118 |         await expect(row).toContainText(stateLabel)
  119 |     }
  120 | 
  121 |     async openClientStatementFromMonth(clientName: string): Promise<void> {
  122 |         await this.monthTable().getByRole('link', { name: clientName, exact: true }).click()
  123 |         await expect(this.page).toHaveURL(/\/rozliczenia\/[^/]+\/\d{4}-\d{2}$/u)
  124 |         await expect(
  125 |             this.page.getByRole('status', { name: billing.statementPage.loading }),
  126 |         ).toBeHidden()
  127 |     }
  128 | 
  129 |     async expectStatementHeadingNamesClient(clientName: string): Promise<void> {
  130 |         await expect(this.page.getByRole('heading', { level: 1 })).toContainText(clientName)
  131 |     }
  132 | 
  133 |     async openStatement(clientId: string, month: string): Promise<void> {
  134 |         await this.page.goto(`/rozliczenia/${clientId}/${month}`)
  135 |         await expect(this.page.getByRole('heading', { level: 1 })).toBeVisible()
  136 |         await expect(
  137 |             this.page.getByRole('status', { name: billing.statementPage.loading }),
  138 |         ).toBeHidden()
  139 |     }
  140 | 
  141 |     async createDraft(options?: {
  142 |         onCreated?: (created: SavedStatementRef) => void
  143 |     }): Promise<SavedStatementRef> {
  144 |         const [response] = await Promise.all([
  145 |             this.page.waitForResponse((res) =>
  146 |                 isMatchingApiCall(res, '/api/v1/billing/statements', 'POST'),
  147 |             ),
  148 |             this.page
  149 |                 .getByRole('button', { name: billing.statementPage.create, exact: true })
  150 |                 .click(),
  151 |         ])
  152 |         expect(response.status(), 'expected POST /api/v1/billing/statements to return 201').toBe(
  153 |             201,
  154 |         )
  155 |         const body = (await response.json()) as Partial<SavedStatementRef>
  156 |         if (typeof body.id !== 'string' || typeof body.rowVersion !== 'number') {
  157 |             throw new Error('POST /api/v1/billing/statements returned no id/rowVersion')
  158 |         }
  159 |         const saved: SavedStatementRef = { id: body.id, rowVersion: body.rowVersion }
  160 |         options?.onCreated?.(saved)
  161 | 
  162 |         await expectStatusNotification(this.page, billing.statementPage.notices.created)
  163 |         await expect(this.linesTable()).toBeVisible()
  164 |         return saved
  165 |     }
  166 | 
  167 |     async addAdditionalLine(
  168 |         statementId: string,
  169 |         input: { description: string; amountPln: string },
  170 |     ): Promise<void> {
  171 |         await this.page
  172 |             .getByRole('button', { name: billing.statementPage.addLine, exact: true })
  173 |             .click()
  174 |         const sheet = this.page.getByRole('dialog', { name: billing.line.addTitle })
  175 |         await expect(sheet).toBeVisible()
  176 | 
  177 |         await sheet.getByLabel(billing.line.description, { exact: true }).fill(input.description)
> 178 |         await sheet.getByLabel(billing.line.amount, { exact: true }).fill(input.amountPln)
      |                                                                      ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  179 | 
  180 |         const [response] = await Promise.all([
  181 |             this.page.waitForResponse((res) =>
  182 |                 isMatchingApiCall(res, `/api/v1/billing/statements/${statementId}/lines`, 'POST'),
  183 |             ),
  184 |             sheet.getByRole('button', { name: billing.line.save, exact: true }).click(),
  185 |         ])
  186 |         expect(
  187 |             [200, 201],
  188 |             `expected POST /api/v1/billing/statements/${statementId}/lines to return 200 or 201, got ${response.status()}`,
  189 |         ).toContain(response.status())
  190 | 
  191 |         await expect(sheet).toBeHidden()
  192 |         await expectStatusNotification(this.page, billing.statementPage.notices.added)
  193 |         await expect(this.linesTable().getByText(input.description, { exact: true })).toBeVisible()
  194 |     }
  195 | 
  196 |     async correctLineDescription(
  197 |         statementId: string,
  198 |         current: string,
  199 |         next: string,
  200 |     ): Promise<void> {
  201 |         const triggerLabel = interpolate(common.rowActions, { name: current })
  202 |         await this.linesTable().getByRole('button', { name: triggerLabel, exact: true }).click()
  203 |         await this.page.getByRole('menuitem', { name: billing.statement.edit, exact: true }).click()
  204 | 
  205 |         const sheet = this.page.getByRole('dialog', { name: billing.line.editTitle })
  206 |         await expect(sheet).toBeVisible()
  207 |         await sheet.getByLabel(billing.line.description, { exact: true }).fill(next)
  208 | 
  209 |         const linePattern = new RegExp(
  210 |             `^/api/v1/billing/statements/${escapeRegExp(statementId)}/lines/[^/]+$`,
  211 |             'u',
  212 |         )
  213 |         const [response] = await Promise.all([
  214 |             this.page.waitForResponse((res) => isMatchingApiCall(res, linePattern, 'PUT')),
  215 |             sheet.getByRole('button', { name: billing.line.save, exact: true }).click(),
  216 |         ])
  217 |         expect(
  218 |             response.status(),
  219 |             `expected PUT /api/v1/billing/statements/${statementId}/lines/* to return 200`,
  220 |         ).toBe(200)
  221 | 
  222 |         await expect(sheet).toBeHidden()
  223 |         await expectStatusNotification(this.page, billing.statementPage.notices.corrected)
  224 |         await expect(this.linesTable().getByText(next, { exact: true })).toBeVisible()
  225 |     }
  226 | 
  227 |     async refreshDraft(statementId: string): Promise<void> {
  228 |         await this.page
  229 |             .getByRole('button', { name: billing.statementPage.refresh, exact: true })
  230 |             .click()
  231 |         const dialog = this.page.getByRole('alertdialog', {
  232 |             name: billing.statementPage.refreshTitle,
  233 |         })
  234 |         await expect(dialog).toBeVisible()
  235 | 
  236 |         const [response] = await Promise.all([
  237 |             this.page.waitForResponse((res) =>
  238 |                 isMatchingApiCall(res, `/api/v1/billing/statements/${statementId}/refresh`, 'POST'),
  239 |             ),
  240 |             dialog
  241 |                 .getByRole('button', { name: billing.statementPage.refresh, exact: true })
  242 |                 .click(),
  243 |         ])
  244 |         expect(
  245 |             response.status(),
  246 |             `expected POST /api/v1/billing/statements/${statementId}/refresh to return 200`,
  247 |         ).toBe(200)
  248 | 
  249 |         await expect(dialog).toBeHidden()
  250 |         await expectStatusNotification(this.page, billing.statementPage.notices.refreshed)
  251 |     }
  252 | 
  253 |     async discardDraft(statementId: string): Promise<void> {
  254 |         await this.page
  255 |             .getByRole('button', { name: billing.statementPage.discard, exact: true })
  256 |             .click()
  257 |         const dialog = this.page.getByRole('alertdialog', {
  258 |             name: billing.statementPage.discardTitle,
  259 |         })
  260 |         await expect(dialog).toBeVisible()
  261 | 
  262 |         const [response] = await Promise.all([
  263 |             this.page.waitForResponse((res) =>
  264 |                 isMatchingApiCall(res, `/api/v1/billing/statements/${statementId}/discard`, 'POST'),
  265 |             ),
  266 |             dialog
  267 |                 .getByRole('button', { name: billing.statementPage.discard, exact: true })
  268 |                 .click(),
  269 |         ])
  270 |         expect(
  271 |             response.status(),
  272 |             `expected POST /api/v1/billing/statements/${statementId}/discard to return 204`,
  273 |         ).toBe(204)
  274 | 
  275 |         await expect(dialog).toBeHidden()
  276 |         await expectStatusNotification(this.page, billing.statementPage.notices.discarded)
  277 |     }
  278 | 
```