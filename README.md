<p align="center">
  <a href="https://migrant620.github.io/luma/"><img src="docs/demo.gif" width="280" alt="Walking through the Luma welcome wall, event feed, Discover list, event detail and the create flow"></a>
</p>

<h1 align="center">Luma Clone</h1>

<p align="center">
  <a href="https://migrant620.github.io/luma/"><img src="https://img.shields.io/badge/%E2%96%B6%20Live%20demo-migrant620.github.io%2Fluma-F65A90?style=for-the-badge" alt="Live demo"></a>
</p>

<p align="center">
  A Luma clone in React Native + Expo: a high-fidelity, interactive recreation of the Luma Android app — real components, real navigation and local state, running in your browser.<br>
  <a href="DESIGN.md">DESIGN.md</a> · <a href="#design-notes">Design notes</a> · <a href="#explore-the-prototype">Explore</a> · <a href="#run-locally">Run locally</a> · <a href="#scope-and-limitations">Scope</a> · <a href="https://github.com/migrant620/awesome-app-design-md">More apps →</a>
</p>

---

Created to explore how Luma turns a long list of events into a warm, inviting discovery surface — the frosted welcome wall, the soft brand gradient, the card-driven feed and the calm dark detail page. For the full experience of finding and hosting events, explore [Luma](https://lu.ma).

Everything runs locally in your browser; it does not connect to a Luma account or load any live data.

## Design notes

What makes Luma's interface work, and what this recreation had to get right.

**A welcome wall made of events.** The first screen is a soft pastel gradient (pink → peach → mint → sky) fading to white, over a scatter of frosted-glass cards. When the sign-in sheet rises, a collage of event cards resolves above it. A single round gradient button — pink to orange — carries the whole first action.

**One warm gradient, used only for delight.** The brand gradient runs magenta `#DA60BF` → pink `#F65A90` → orange `#F3AB5A`. It is reserved for the welcome hero ("start here"), the round get-started button and the wordmark sparkle — never for ordinary chrome, which stays neutral white and grey.

**A feed that reads like a calendar.** "Picked for You" is grouped by date, with a quiet grey slash separating the date from the weekday. Each event is a square cover, a host marker, a two-line title and clock / pin metadata — status badges ("Near Capacity", "Waitlist Open") appear only when they matter.

**Detail goes dark.** Tapping an event drops the page into a deep indigo surface (`#0A0922`). The cover sits in a large rounded card, the title and location switch to white, and circular translucent controls (back, share) float over the artwork. The light app and the dark detail page give each other contrast.

**Creation is a stack of soft white cards.** Create Event is a light-grey canvas of rounded white fields — a dashed photo upload well, a timeline that connects the start and end times with a dotted line, pill-shaped date/time chips, and a quiet approval toggle. Nothing is boxed with hard borders.

**Friendly type throughout.** Every label uses Plus Jakarta Sans, a rounded geometric face — large extra-bold screen titles, medium section headings and greys that carry hierarchy through weight rather than colour.

## Design system at a glance

<p align="center"><img src="docs/design-system.png" width="720" alt="Luma UI colour palette, typography and component specimens"></p>

The full token set — colours, type scale, spacing, radii and component notes — is in [DESIGN.md](DESIGN.md); the values live in [`src/tokens.ts`](src/tokens.ts).

## Explore the prototype

| Area | Things to try |
|---|---|
| Welcome | Tap the round gradient button to raise the sign-in sheet and reveal the event artwork behind the frosted cards. |
| Home | Browse the date-grouped "Picked for You" feed and tap an event to open its detail page. |
| Discover | Switch to Discover for the Popular Events list with Near Capacity / Waitlist Open badges, and browse by category. |
| Detail | Reopen events to retain their separate scroll positions. Share creates a link to the current sample event; opening it shows that event directly. Registration and More sheets support Escape and focus return. |
| Create | Edit the local draft, choose a cover, change dates and toggle Require Approval. The form and cover gallery retain separate scroll positions when reopened. Changing gallery filters resets its scroll position. |
| Profile | Use email onboarding to edit the session name and choose a local avatar; open the profile menu with the keyboard or pointer. |
| Notifications / Chat | Visit the empty-state illustrations for the inbox tabs. |

### A first walkthrough

1. On the welcome wall, tap the round pink→orange button.
2. Choose **Continue with Phone** to enter the home feed.
3. Scroll through "Picked for You", then open **Discover** to see popular events and categories.
4. Tap any event to open the dark detail page, then use the back arrow.
5. Tap **Create Event**, edit the name and start/end values, choose a cover, and toggle **Require Approval**. Return to Home and reopen Create Event to see the retained draft.
6. Reload, choose **Continue with Email**, and finish the local onboarding panels to try the profile name and avatar controls.

The main navigation supports arrow keys, Home and End. Enter advances a valid phone entry and moves from profile Name to Bio. ArrowDown or ArrowUp opens the profile menu. Gallery keys leave IME composition and Ctrl, Meta and Alt combinations intact. Email entry survives Back and reopening.

Data is static and local to the page; reloading resets session values. A valid sample-event link opens its event directly.

## Run locally

Use Node.js 22 with npm.

```bash
npm ci --ignore-scripts
npm run web
```

Open the local URL printed by Expo. Dependency installation requires an internet connection. No Luma account or API key is required.

### Build for the web

```bash
npm run typecheck
npm run build:web
```

The static output is written to `dist/`. Serve that directory over HTTP or HTTPS; opening `index.html` directly as a local file is not supported.

## Demo build

The published demo at <https://migrant620.github.io/luma/> is built from this repository. It was last rebuilt and redeployed on 2026-11-06 (GitHub Pages commit `5db0b750`).

## Scope and limitations

- **Included screens.** Welcome and sign-in, local email onboarding, Home, Discover, dark event details, the create-event form and a local profile. Notifications and Chat are empty states.
- **Sample content.** Events, hosts, people and venues are fictional. The cover gallery filters its bundled images locally; there is no live event search, map navigation or host service.
- **Session state.** Event fields, date/time values, cover selection, approval toggle, gallery query/category and draft-prompt dismissal survive navigation within the page. Profile name, local avatar, email entry and the separate detail, form and gallery scroll positions also remain in the session. Reloading resets these values.
- **Browser controls.** The four date/time pills open standard browser date/time editors. Edit photo uses the browser file chooser and keeps the selected image local; nothing is uploaded.
- **Sample event sharing.** Share uses the browser share control when available, then clipboard copy or a manual-copy browser prompt. The link contains only the registered sample-event ID; it excludes form, profile and contact entries. Sharing depends on browser capabilities and permissions.
- **Local demonstrations.** Sign-in and onboarding do not authenticate. Registration, contact, report, passkey and notification controls do not contact a backend. Paid ticketing, guest management, a calendar and event publishing are outside the prototype.
- **Artwork and type.** Covers, host marks, avatars and template cards are original prototype illustrations. The Web interface bundles Plus Jakarta Sans under the SIL Open Font License; third-party license texts remain included.
- **Mobile layout on the web.** The interface uses a centred phone-width column on wider screens. Browser-owned pickers follow the host browser and operating system.
- **Validation scope.** The selected Web flows have been checked in Chromium at 393 dp width, with selected form and gallery flows at 320 dp. Operating-system share delivery has not been validated. This does not establish complete feature coverage, Safari/Firefox compatibility, native Android/iOS acceptance or full visual equivalence.

## Commission a prototype

Have an app whose screens you want to put in front of your team, a client or investors? I recreate chosen app interfaces and flows as high-fidelity, interactive prototypes and hand over the source code. [Open an issue](https://github.com/migrant620/luma-clone/issues/new?title=Prototype%20enquiry) with the app, the flow you need and your timeline.

## License

The prototype's original code and materials are released under the [MIT License](LICENSE). Third-party components, fonts and icons retain their own licenses.

Product names and trademarks belong to their owners; the license covers this prototype's code and original materials, not those marks.

## Attribution

This is an independent prototype by M620, not an official Luma product and not affiliated with or endorsed by Luma. The Luma name identifies the interface being demonstrated; all event content is invented.

Bundled fonts retain their own licenses: Plus Jakarta Sans under the SIL Open Font License 1.1. See [third-party notices](https://migrant620.github.io/luma/third-party-notices.txt) and the license texts in `assets/fonts/`.
