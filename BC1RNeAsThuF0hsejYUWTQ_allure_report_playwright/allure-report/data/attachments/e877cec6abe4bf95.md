# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/ui/features/ui/calendar-integrations/connections/connected-outlook.feature.spec.js >> Connected fake Outlook calendar >> Connected Outlook exposes external meetings and their details
- Location: .features-gen/ui/features/ui/calendar-integrations/connections/connected-outlook.feature.spec.js:22:3

# Error details

```
Error: The fake Outlook provider delivered no sample meetings. Set CalendarIntegrations__FakeProviderSampleEvents=true and restart the API; the data-dependent Outlook scenarios require the two deterministic sample events. The connected lifecycle without data must use the separate "connected two-way Outlook calendar" step.
```

# Page snapshot

```yaml
- generic [ref=f1e3]:
  - link "Przejdź do treści" [ref=f1e4] [cursor=pointer]:
    - /url: "#main-content"
  - banner [ref=f1e5]:
    - link "LexOrdinis" [ref=f1e6] [cursor=pointer]:
      - /url: /
    - generic [ref=f1e8]:
      - button "Wpis czasu" [ref=f1e9]
      - button "Wyszukaj w kancelarii ⌘/Ctrl K" [ref=f1e11]:
        - generic [ref=f1e12]: Wyszukaj w kancelarii
        - generic [ref=f1e13]: ⌘/Ctrl K
      - button "Pomoc" [ref=f1e14]
      - link "Zgłoś problem" [ref=f1e15] [cursor=pointer]:
        - /url: /pomoc/zgloszenia/nowe
      - link "Co nowego" [ref=f1e16] [cursor=pointer]:
        - /url: /co-nowego
      - button "Przełącz na ciemny motyw" [ref=f1e17]
      - button "Skróty klawiszowe" [ref=f1e18]
    - generic [ref=f1e19]:
      - link "QA LOCAL Lawyer 1" [ref=f1e20] [cursor=pointer]:
        - /url: /profil
      - button "Wyloguj się" [ref=f1e24]
  - generic [ref=f1e25]:
    - complementary [ref=f1e26]:
      - navigation "Nawigacja główna" [ref=f1e27]:
        - generic [ref=f1e28]:
          - paragraph [ref=f1e29]: Kancelaria
          - button "Zwiń pasek boczny" [expanded] [ref=f1e30]
        - generic [ref=f1e32]:
          - generic [ref=f1e33]:
            - paragraph [ref=f1e34]: Praca kancelarii
            - generic [ref=f1e35]:
              - link "Pulpit" [ref=f1e36] [cursor=pointer]:
                - /url: /
              - link "Sprawy" [ref=f1e41] [cursor=pointer]:
                - /url: /sprawy
              - link "Klienci" [ref=f1e47] [cursor=pointer]:
                - /url: /klienci
              - link "Dokumenty" [ref=f1e54] [cursor=pointer]:
                - /url: /dokumenty
              - link "Kalendarz" [ref=f1e58] [cursor=pointer]:
                - /url: /kalendarz
              - link "Czas pracy" [ref=f1e62] [cursor=pointer]:
                - /url: /czas-pracy
          - generic [ref=f1e67]:
            - paragraph [ref=f1e68]: Pozostałe
            - generic [ref=f1e69]:
              - link "Moje konto" [ref=f1e70] [cursor=pointer]:
                - /url: /profil
              - link "Pomoc (otwiera się w nowej karcie)" [ref=f1e75] [cursor=pointer]:
                - /url: /pomoc
                - generic [ref=f1e79]: Pomoc
                - generic [ref=f1e84]: (otwiera się w nowej karcie)
    - main [ref=f1e85]:
      - generic [ref=f1e87]:
        - navigation "Sekcje mojego konta" [ref=f1e90]:
          - generic [ref=f1e91]:
            - paragraph [ref=f1e92]: Moje konto
            - list "Moje konto" [ref=f1e93]:
              - listitem [ref=f1e94]:
                - link "Mój profil" [ref=f1e95] [cursor=pointer]:
                  - /url: /profil
              - listitem [ref=f1e99]:
                - link "Moje logowanie" [ref=f1e100] [cursor=pointer]:
                  - /url: /profil/logowanie
          - generic [ref=f1e104]:
            - paragraph [ref=f1e105]: Preferencje
            - list "Preferencje" [ref=f1e106]:
              - listitem [ref=f1e107]:
                - link "Ustawienia interfejsu" [ref=f1e108] [cursor=pointer]:
                  - /url: /ustawienia
              - listitem [ref=f1e110]:
                - link "Integracje kalendarza" [ref=f1e111] [cursor=pointer]:
                  - /url: /ustawienia/integracje-kalendarza
        - generic [ref=f1e118]:
          - group [ref=f1e120]:
            - navigation "Ścieżka nawigacji" [ref=f1e122]:
              - list [ref=f1e123]:
                - listitem [ref=f1e124]:
                  - link "Pulpit" [ref=f1e125] [cursor=pointer]:
                    - /url: /
                - listitem [ref=f1e126]: Integracje kalendarza
            - heading "Integracje kalendarza" [level=1] [ref=f1e131]
          - paragraph [ref=f1e132]: "Połącz własny kalendarz Outlook, aby wpisywać czas ze spotkań i widzieć terminy z LexOrdinis w swoim kalendarzu. Połączenie jest osobiste: nikt inny z kancelarii nie zobaczy Twoich wydarzeń."
          - region [ref=f1e134]:
            - heading "Microsoft Outlook (Microsoft 365)" [level=2] [ref=f1e135]
            - generic [ref=f1e137]:
              - paragraph [ref=f1e138]: Połączono
              - generic [ref=f1e139]:
                - generic [ref=f1e140]:
                  - generic [ref=f1e141]:
                    - term [ref=f1e142]: Sposób synchronizacji
                    - definition [ref=f1e143]: Dwukierunkowa synchronizacja
                  - generic [ref=f1e144]:
                    - term [ref=f1e145]: Konto
                    - definition [ref=f1e146]: k***@example.invalid
                  - generic [ref=f1e147]:
                    - term [ref=f1e148]: Ostatnia synchronizacja
                    - definition [ref=f1e149]: 11.12.2026, 00:45
                - generic [ref=f1e150]:
                  - generic [ref=f1e151]:
                    - checkbox "Automatycznie przypisuj spotkania do spraw po numerze sprawy" [checked] [ref=f1e152]
                    - text: Automatycznie przypisuj spotkania do spraw po numerze sprawy
                  - paragraph [ref=f1e153]: Gdy temat, miejsce lub opis spotkania zawiera jednoznaczny numer otwartej sprawy (np. 2026/017 albo [2026/017]), LexOrdinis utworzy spotkanie na karcie tej sprawy, widoczne dla członków kancelarii z dostępem do sprawy. Spotkania prywatne i całodniowe nie są przypisywane automatycznie.
                - generic [ref=f1e155]:
                  - checkbox "Dołączaj tytuły pozycji do wydarzeń w moim kalendarzu" [ref=f1e156]
                  - text: Dołączaj tytuły pozycji do wydarzeń w moim kalendarzu
                - generic [ref=f1e158]:
                  - checkbox "Dołączaj opisy pozycji do wydarzeń w moim kalendarzu" [ref=f1e159]
                  - text: Dołączaj opisy pozycji do wydarzeń w moim kalendarzu
                - generic [ref=f1e160]:
                  - button "Synchronizuj teraz" [active] [ref=f1e161]
                  - button "Odłącz" [ref=f1e162]
```

# Test source

```ts
  100 |         (await seedMarkerMatter({ apiClient, apiSessions, cleanup }, client.id, options))
  101 |     state.matter = matter
  102 |     return { client, matter }
  103 | }
  104 | 
  105 | async function seedItem(
  106 |     apiClient: ApiClient,
  107 |     apiSessions: ApiSessions,
  108 |     cleanup: CleanupRegistry,
  109 |     state: ScenarioState,
  110 |     key: string,
  111 |     options: Parameters<typeof seedMarkerCalendarMeeting>[2] = {},
  112 | ): Promise<CalendarItemScenarioState> {
  113 |     const { matter } = await ensureClientAndMatter(apiClient, apiSessions, cleanup, state)
  114 |     const item = await seedMarkerCalendarMeeting(
  115 |         { apiClient, apiSessions, cleanup },
  116 |         matter.id,
  117 |         options,
  118 |     )
  119 |     storeItem(state, key, item)
  120 |     return item
  121 | }
  122 | 
  123 | async function setStatus(
  124 |     apiClient: ApiClient,
  125 |     item: CalendarItemScenarioState,
  126 |     status: 'Planned' | 'Done' | 'Cancelled',
  127 | ): Promise<void> {
  128 |     const response = await updateCalendarItemStatus(apiClient, item.id, status, item.version)
  129 |     expect(response.status, `expected PATCH item status ${status} to return 200`).toBe(200)
  130 |     if (response.body !== undefined) item.version = response.body.version
  131 | }
  132 | 
  133 | async function disconnectIfConnected(
  134 |     apiClient: ApiClient,
  135 | ): Promise<void> {
  136 |     const overview = await listCalendarIntegrations(apiClient)
  137 |     if (overview.status !== 200) return
  138 |     const microsoft = overview.body?.providers.find(
  139 |         (provider) => provider.provider === 'Microsoft365',
  140 |     )
  141 |     if (microsoft !== undefined && microsoft.status !== 'Disconnected') {
  142 |         await disconnectCalendarIntegration(apiClient, 'Microsoft365')
  143 |     }
  144 | }
  145 | 
  146 | async function microsoftLastSyncedAt(apiClient: ApiClient): Promise<string | null> {
  147 |     const overview = await listCalendarIntegrations(apiClient)
  148 |     return overview.body?.providers.find((provider) => provider.provider === 'Microsoft365')
  149 |         ?.lastSyncedAt ?? null
  150 | }
  151 | 
  152 | async function connectAndSync(
  153 |     apiClient: ApiClient,
  154 |     calendarIntegrationsPage: CalendarIntegrationsPage,
  155 |     cleanup: CleanupRegistry,
  156 | ): Promise<void> {
  157 |     await disconnectIfConnected(apiClient)
  158 |     await calendarIntegrationsPage.open()
  159 |     await calendarIntegrationsPage.expectProviderDisconnected('Microsoft365')
  160 |     cleanup.add('disconnect fake Outlook connection', async () => {
  161 |         await disconnectIfConnected(apiClient)
  162 |     })
  163 |     await calendarIntegrationsPage.connect('Microsoft365', 'TwoWay')
  164 |     const before = await microsoftLastSyncedAt(apiClient)
  165 |     await calendarIntegrationsPage.syncNow('Microsoft365')
  166 |     await expect
  167 |         .poll(() => microsoftLastSyncedAt(apiClient), {
  168 |             timeout: 30_000,
  169 |             intervals: [500, 1_000, 1_500],
  170 |         })
  171 |         .not.toBe(before)
  172 | }
  173 | 
  174 | async function connectWithSamples(
  175 |     apiClient: ApiClient,
  176 |     calendarIntegrationsPage: CalendarIntegrationsPage,
  177 |     cleanup: CleanupRegistry,
  178 |     state: ScenarioState,
  179 | ): Promise<ExternalCalendarEventDto[]> {
  180 |     await connectAndSync(apiClient, calendarIntegrationsPage, cleanup)
  181 |     const today = todayIsoDate()
  182 |     let events: ExternalCalendarEventDto[] = []
  183 |     await expect
  184 |         .poll(
  185 |             async () => {
  186 |                 const response = await listExternalCalendarEvents(apiClient, {
  187 |                     From: today,
  188 |                     To: today,
  189 |                 })
  190 |                 events = response.body?.items ?? []
  191 |                 return events.length
  192 |             },
  193 |             { timeout: 15_000, intervals: [500, 1_000, 1_500] },
  194 |         )
  195 |         .toBeGreaterThan(0)
  196 |         .catch(() => undefined)
  197 |     const final = await listExternalCalendarEvents(apiClient, { From: today, To: today })
  198 |     events = final.body?.items ?? []
  199 |     if (events.length === 0) {
> 200 |         throw new Error(
      |               ^ Error: The fake Outlook provider delivered no sample meetings. Set CalendarIntegrations__FakeProviderSampleEvents=true and restart the API; the data-dependent Outlook scenarios require the two deterministic sample events. The connected lifecycle without data must use the separate "connected two-way Outlook calendar" step.
  201 |             'The fake Outlook provider delivered no sample meetings. Set CalendarIntegrations__FakeProviderSampleEvents=true and restart the API; the data-dependent Outlook scenarios require the two deterministic sample events. The connected lifecycle without data must use the separate "connected two-way Outlook calendar" step.',
  202 |         )
  203 |     }
  204 |     expect(events.length, 'expected the fake provider to deliver the two sample meetings').toBeGreaterThanOrEqual(2)
  205 |     expect(events.map((event) => event.subject)).toEqual(
  206 |         expect.arrayContaining([
  207 |             'Spotkanie z klientem — 2026/0001',
  208 |             'Konsultacja procesowa',
  209 |         ]),
  210 |     )
  211 |     storeValue(state, 'externalEvents', events)
  212 |     return events
  213 | }
  214 | 
  215 | Given(
  216 |     'a seeded marker calendar meeting with a location and description',
  217 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  218 |         await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'main', {
  219 |             startTime: '10:00',
  220 |             durationMinutes: 60,
  221 |             location: 'Sala A',
  222 |             description: uniqueMarker('ui-calendar-description'),
  223 |         })
  224 |     },
  225 | )
  226 | 
  227 | Given(
  228 |     'a seeded marker calendar meeting in a future month',
  229 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  230 |         const futureMonth = shiftMonthIso(currentMonthIso(), 6)
  231 |         const day = dayInMonth(futureMonth, 20)
  232 |         storeValue(scenarioState, 'futureMonth', futureMonth)
  233 |         storeValue(scenarioState, 'futureDay', day)
  234 |         await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'main', {
  235 |             startDate: day,
  236 |             startTime: '10:00',
  237 |             durationMinutes: 60,
  238 |         })
  239 |     },
  240 | )
  241 | 
  242 | Given(
  243 |     'a planned meeting in a future month',
  244 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  245 |         const futureMonth = shiftMonthIso(currentMonthIso(), 6)
  246 |         storeValue(scenarioState, 'futureMonth', futureMonth)
  247 |         await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'planned', {
  248 |             startDate: dayInMonth(futureMonth, 10),
  249 |             startTime: '09:00',
  250 |             durationMinutes: 60,
  251 |         })
  252 |     },
  253 | )
  254 | 
  255 | Given(
  256 |     'a done meeting in the same future month',
  257 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  258 |         const futureMonth = readValue<string>(scenarioState, 'futureMonth')
  259 |         const item = await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'done', {
  260 |             startDate: dayInMonth(futureMonth, 11),
  261 |             startTime: '09:00',
  262 |             durationMinutes: 60,
  263 |         })
  264 |         await setStatus(apiClient, item, 'Done')
  265 |     },
  266 | )
  267 | 
  268 | Given(
  269 |     'a cancelled meeting in the same future month',
  270 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  271 |         const futureMonth = readValue<string>(scenarioState, 'futureMonth')
  272 |         const item = await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'cancelled', {
  273 |             startDate: dayInMonth(futureMonth, 12),
  274 |             startTime: '09:00',
  275 |             durationMinutes: 60,
  276 |         })
  277 |         await setStatus(apiClient, item, 'Cancelled')
  278 |     },
  279 | )
  280 | 
  281 | Given(
  282 |     'an overdue meeting in a past month',
  283 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  284 |         const pastMonth = shiftMonthIso(currentMonthIso(), -6)
  285 |         storeValue(scenarioState, 'pastMonth', pastMonth)
  286 |         await seedItem(apiClient, apiSessions, cleanup, scenarioState, 'overdue', {
  287 |             startDate: dayInMonth(pastMonth, 10),
  288 |             startTime: '10:00',
  289 |             durationMinutes: 60,
  290 |         })
  291 |     },
  292 | )
  293 | 
  294 | Given(
  295 |     'four meetings on one day in a future month',
  296 |     async ({ apiClient, apiSessions, cleanup, scenarioState }) => {
  297 |         const futureMonth = shiftMonthIso(currentMonthIso(), 6)
  298 |         const day = dayInMonth(futureMonth, 15)
  299 |         storeValue(scenarioState, 'futureMonth', futureMonth)
  300 |         storeValue(scenarioState, 'overflowDay', day)
```