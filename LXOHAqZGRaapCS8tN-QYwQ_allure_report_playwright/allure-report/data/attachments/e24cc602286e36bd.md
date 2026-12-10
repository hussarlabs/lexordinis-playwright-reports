# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: .features-gen/ui/features/ui/calendar-integrations/external-changes/review-outlook-changes-ui.feature.spec.js >> Reviewing changes made in Outlook from the calendar >> Putting the review off defers the change and marks the meeting
- Location: .features-gen/ui/features/ui/calendar-integrations/external-changes/review-outlook-changes-ui.feature.spec.js:32:3

# Error details

```
Error: expected the Fake Outlook control to accept the event (204), got 404 (none); the stack needs LEX-606 and CalendarIntegrations__UseFakeProvider in Development

expect(received).toBe(expected) // Object.is equality

Expected: 204
Received: 404
```

# Test source

```ts
  1   | import { expect } from '@playwright/test'
  2   | import type { ApiClient } from '../api/ApiClient.js'
  3   | import {
  4   |     getCalendarItem,
  5   |     listCalendarItems,
  6   |     registerCalendarItemDeleteCleanup,
  7   |     type CalendarItemDto,
  8   | } from '../api/calendar.api.js'
  9   | import {
  10  |     connectCalendarIntegration,
  11  |     disconnectCalendarIntegration,
  12  |     listExternalCalendarChanges,
  13  |     syncCalendarIntegration,
  14  |     type ExternalChangeDto,
  15  | } from '../api/calendar-integrations.api.js'
  16  | import { createClient, registerClientArchiveCleanup } from '../api/clients.api.js'
  17  | import { createMatter, registerMatterDeleteOrCloseCleanup } from '../api/matters.api.js'
  18  | import type { CleanupRegistry } from './cleanup.js'
  19  | import { shiftIsoDate, todayIsoDate, uniqueMarker } from './data.js'
  20  | 
  21  | // The Fake Outlook calendar of one member, driven through the Development-only control of LEX-606
  22  | // (`PUT`/`DELETE /api/v1/calendar/integrations/{provider}/fake-events/{id}`): connect, script an event whose subject names a
  23  | // matter (the sync links it to a firm Meeting, LEX-520), then change, cancel or delete it at the source so the change waits for
  24  | // the owner's review (014 D46). The control is not in the OpenAPI contract; a stack without LEX-606 answers 404 and the
  25  | // scenario fails with that status rather than skipping.
  26  | 
  27  | const PROVIDER = 'Microsoft365'
  28  | const EVENT_ID = 'qa-review-1'
  29  | const SYNC_TIMEOUT_MS = 30_000
  30  | 
  31  | export type LinkedOutlookMeeting = {
  32  |     matterId: string
  33  |     matterNumber: string
  34  |     subject: string
  35  |     /** Warsaw calendar date of the meeting (tomorrow). */
  36  |     date: string
  37  |     /** Warsaw start time of the meeting as scripted at link time. */
  38  |     startTime: string
  39  |     itemId: string
  40  | }
  41  | 
  42  | const warsawOffset = new Intl.DateTimeFormat('en-US', {
  43  |     timeZone: 'Europe/Warsaw',
  44  |     timeZoneName: 'longOffset',
  45  | })
  46  | 
  47  | /** The instant of a Warsaw wall-clock time, as an ISO string with the offset in force that day (CET or CEST). */
  48  | export function warsawInstant(date: string, time: string): string {
  49  |     const probe = new Date(`${date}T12:00:00Z`)
  50  |     const name =
  51  |         warsawOffset.formatToParts(probe).find((part) => part.type === 'timeZoneName')?.value ??
  52  |         'GMT+01:00'
  53  |     const offset = name === 'GMT' ? '+00:00' : name.replace('GMT', '')
  54  |     return `${date}T${time}:00${offset}`
  55  | }
  56  | 
  57  | /** The Warsaw `HH:mm` of an ISO instant. */
  58  | export function warsawTime(instant: string): string {
  59  |     return new Intl.DateTimeFormat('en-GB', {
  60  |         timeZone: 'Europe/Warsaw',
  61  |         hour: '2-digit',
  62  |         minute: '2-digit',
  63  |         hourCycle: 'h23',
  64  |     }).format(new Date(instant))
  65  | }
  66  | 
  67  | async function scriptEvent(
  68  |     client: ApiClient,
  69  |     body: { subject: string; start: string; minutes: number; cancelled?: boolean },
  70  | ): Promise<void> {
  71  |     const startAtUtc = new Date(body.start)
  72  |     const endAtUtc = new Date(startAtUtc.getTime() + body.minutes * 60_000)
  73  |     const response = await client.put<undefined>(
  74  |         `/api/v1/calendar/integrations/${PROVIDER}/fake-events/${EVENT_ID}`,
  75  |         {
  76  |             subject: body.subject,
  77  |             startAtUtc: startAtUtc.toISOString(),
  78  |             endAtUtc: endAtUtc.toISOString(),
  79  |             isAllDay: false,
  80  |             location: 'Sala konferencyjna',
  81  |             isPrivate: false,
  82  |             isCancelled: body.cancelled === true,
  83  |         },
  84  |     )
  85  |     expect(
  86  |         response.status,
  87  |         `expected the Fake Outlook control to accept the event (204), got ${response.status} (${response.problemCode ?? 'none'}); the stack needs LEX-606 and CalendarIntegrations__UseFakeProvider in Development`,
> 88  |     ).toBe(204)
      |       ^ Error: expected the Fake Outlook control to accept the event (204), got 404 (none); the stack needs LEX-606 and CalendarIntegrations__UseFakeProvider in Development
  89  | }
  90  | 
  91  | async function syncNow(client: ApiClient): Promise<void> {
  92  |     const response = await syncCalendarIntegration(client, PROVIDER)
  93  |     expect(response.status, `expected the Outlook sync to be accepted (${response.problemCode ?? 'none'})`).toBe(202)
  94  | }
  95  | 
  96  | /** Connects the member's Fake Outlook (read only, auto-link by matter number on) and disconnects it after the scenario. */
  97  | async function connectFakeOutlook(client: ApiClient, cleanup: CleanupRegistry): Promise<void> {
  98  |     const connect = await connectCalendarIntegration(client, PROVIDER, {
  99  |         syncMode: 'InboundOnly',
  100 |         includeTitles: false,
  101 |         autoLinkByMatterNumber: true,
  102 |     })
  103 |     expect(connect.status, `expected the Outlook connect to start (${connect.problemCode ?? 'none'})`).toBe(200)
  104 |     const consent = new URL(connect.body?.authorizationUrl ?? '')
  105 |     const callback = await client.get<undefined>(`${consent.pathname}${consent.search}`)
  106 |     expect(callback.status, 'expected the Fake consent callback to answer 302').toBe(302)
  107 |     cleanup.add('disconnect the Fake Outlook calendar', async () => {
  108 |         const response = await disconnectCalendarIntegration(client, PROVIDER)
  109 |         if (response.status !== 204 && response.status !== 404 && response.status !== 409) {
  110 |             throw new Error(`Failed to disconnect the Fake Outlook calendar (status ${response.status})`)
  111 |         }
  112 |     })
  113 | }
  114 | 
  115 | async function linkedMeeting(
  116 |     client: ApiClient,
  117 |     matterId: string,
  118 |     date: string,
  119 | ): Promise<CalendarItemDto | undefined> {
  120 |     const response = await listCalendarItems(client, {
  121 |         From: date,
  122 |         To: date,
  123 |         MatterId: matterId,
  124 |         Scope: 'mine',
  125 |     })
  126 |     return response.body?.items.find((item) => item.type === 'Meeting')
  127 | }
  128 | 
  129 | /**
  130 |  * Gives the member an open matter of their own, connects their Fake Outlook and scripts tomorrow's 10:00 meeting naming the
  131 |  * matter; waits until the sync linked it to a firm Meeting on the matter.
  132 |  */
  133 | export async function linkOutlookMeeting(
  134 |     client: ApiClient,
  135 |     adminClient: ApiClient,
  136 |     cleanup: CleanupRegistry,
  137 | ): Promise<LinkedOutlookMeeting> {
  138 |     const clientResponse = await createClient(client, {
  139 |         type: 'Company',
  140 |         name: uniqueMarker('outlook-review-client'),
  141 |         confirmSimilarName: true,
  142 |     })
  143 |     expect(clientResponse.status, `creating the review client (${clientResponse.problemCode ?? 'none'})`).toBe(201)
  144 |     if (clientResponse.body === undefined) throw new Error('The review client creation returned no body')
  145 |     const clientId = clientResponse.body.id
  146 |     const clientVersion = clientResponse.body.version
  147 |     registerClientArchiveCleanup(cleanup, adminClient, clientId, () => clientVersion)
  148 |     const matterResponse = await createMatter(client, {
  149 |         title: uniqueMarker('outlook-review-matter'),
  150 |         clientId,
  151 |     })
  152 |     expect(matterResponse.status, `creating the review matter (${matterResponse.problemCode ?? 'none'})`).toBe(201)
  153 |     const matter = matterResponse.body
  154 |     if (matter === undefined) throw new Error('The review matter creation returned no body')
  155 |     registerMatterDeleteOrCloseCleanup(cleanup, adminClient, matter.id, () => matter.version)
  156 | 
  157 |     await connectFakeOutlook(client, cleanup)
  158 |     const date = shiftIsoDate(todayIsoDate(), 1)
  159 |     const subject = `Narada ${matter.number}`
  160 |     await scriptEvent(client, { subject, start: warsawInstant(date, '10:00'), minutes: 45 })
  161 |     await syncNow(client)
  162 |     let item: CalendarItemDto | undefined
  163 |     await expect
  164 |         .poll(async () => (item = await linkedMeeting(client, matter.id, date))?.id ?? null, {
  165 |             timeout: SYNC_TIMEOUT_MS,
  166 |             message: 'expected the sync to link the Outlook meeting to a firm Meeting on the matter',
  167 |         })
  168 |         .not.toBeNull()
  169 |     if (item === undefined) throw new Error('No linked firm Meeting')
  170 |     // Version 0 is stale on purpose: the cleanup re-reads the item before it deletes it.
  171 |     registerCalendarItemDeleteCleanup(cleanup, client, item.id, () => 0)
  172 |     return {
  173 |         matterId: matter.id,
  174 |         matterNumber: matter.number,
  175 |         subject,
  176 |         date,
  177 |         startTime: '10:00',
  178 |         itemId: item.id,
  179 |     }
  180 | }
  181 | 
  182 | /** Waits until the member's change list holds exactly the expected number of changes in the state. */
  183 | export async function waitForChanges(
  184 |     client: ApiClient,
  185 |     state: string,
  186 |     count: number,
  187 | ): Promise<ExternalChangeDto[]> {
  188 |     let items: ExternalChangeDto[] = []
```