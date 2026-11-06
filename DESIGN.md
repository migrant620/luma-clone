---
version: alpha
name: Luma Android Events
description: Frosted-glass event cards over a pastel welcome wall, rounded Plus Jakarta Sans headings, a card-driven date-grouped feed, a warm pink-to-orange brand gradient and a deep indigo detail page. Covers the first batch (welcome, sign-in sheet, home feed, Discover, event detail, create form).
colors:
  surface: "#FFFFFF"
  canvas: "#F5F6F8"
  tabBar: "#F4F5F6"
  card: "#FFFFFF"
  ink: "#1A1A1A"
  inkStrong: "#4C4B4C"
  muted: "#9B9BA0"
  placeholder: "#B0B0B5"
  divider: "#ECECEE"
  brandStart: "#DA60BF"
  brandPink: "#F65A90"
  brandEnd: "#F3AB5A"
  buttonStart: "#F65991"
  buttonEnd: "#F79E5C"
  promoPink: "#FFE0E8"
  promoYellow: "#FEECD7"
  promoMint: "#E3F0EA"
  promoBlue: "#CEF0F5"
  detailBg: "#0A0922"
  detailMuted: "#9CA3AF"
  nearCapacity: "#D97706"
  nearCapacityBg: "#FEF3C7"
  waitlistBlue: "#2563EB"
  waitlistBg: "#EFF6FF"
typography:
  largeTitle:
    fontFamily: Plus Jakarta Sans
    fontSize: 34
    fontWeight: 800
  sectionTitle:
    fontFamily: Plus Jakarta Sans
    fontSize: 26
    fontWeight: 700
  cardTitle:
    fontFamily: Plus Jakarta Sans
    fontSize: 20
    fontWeight: 700
    lineHeight: 27
  body:
    fontFamily: Plus Jakarta Sans
    fontSize: 16
    fontWeight: 400
  meta:
    fontFamily: Plus Jakarta Sans
    fontSize: 14
    fontWeight: 400
  small:
    fontFamily: Plus Jakarta Sans
    fontSize: 12
    fontWeight: 400
  button:
    fontFamily: Plus Jakarta Sans
    fontSize: 26
    fontWeight: 600
spacing:
  page: 16
  row: 12
  card: 16
  section: 24
rounded:
  pill: 999
  card: 16
  cover: 14
  field: 24
  sheet: 28
  detailCover: 24
---

## Overview

A mobile-width, English-language Web prototype with a light welcome wall, sign-in and onboarding panels, Home and Discover feeds, dark event details, a create-event draft and a local profile. Notifications and Chat show empty states. Event content is a fixed fictional sample set.

## Colors

Home, Discover and profile use white surfaces with dark text and muted grey metadata. The welcome wall blends pastel pink, peach, yellow, mint and blue into white. Magenta, pink and orange gradients accent the welcome action and wordmark. Event details use a dark indigo background with white text and translucent controls. The create form places white cards on a light grey canvas. Capacity and waitlist badges use amber and blue accents.

## Typography

The Web interface bundles Plus Jakarta Sans with a variable weight range of 200–800 and a system-font fallback. Titles, section headings and body copy use different sizes and weights; metadata uses smaller, muted text. The profile name uses a 24 dp, semibold style. Font license texts are included with the source.

## Layout

The interface uses a 393 dp phone-width layout inside a centred column. Home groups event rows by date, with square covers, host marks, titles, times and locations. Discover contains popular-event rows and category chips. Detail pages stack a cover, title, host, schedule, actions and location. The Create Event action sits above the bottom navigation.

## Elevation & Depth

Translucent cards and a pastel backdrop give the welcome wall depth. The sign-in panel has a rounded top edge. Create-event cards are flat white against grey; the floating create action has a soft shadow. Detail controls sit on translucent circular surfaces over the artwork.

## Shapes

Rounded covers and cards contrast with pill-shaped fields and date/time controls. The bottom navigation marks its active icon with a grey pill. Profile avatars are circular, and action sheets use rounded upper corners.

## Components and Interactions

The welcome panel offers a direct sample-entry path and an email onboarding sequence. Email and phone fields have local validation; email input survives Back and reopening. Enter advances valid phone input and moves from profile Name to Bio. Optional onboarding panels can be skipped. Saving the profile applies the trimmed name to the session profile and avatar labels. Edit photo opens the browser file chooser, decodes a local image and uses it across the header, profile and create form. Images remain local to the browser.

Home and Discover open fixed sample events. Event details include registration and more-action sheets; keyboard focus enters the sheet, stays within its controls and returns to the opener when Escape closes it. Event details retain a separate scroll position for each sample event. The main navigation buttons support arrow keys, Home and End and expose the pressed selection. The profile menu supports ArrowDown or ArrowUp from its opener, keyboard focus and Escape.

The create form holds the event name, cover, location text, description, approval toggle and start/end values in a local session draft. Its four date/time pills open standard browser date or time editors. Values are retained when leaving and reopening the form; the end cannot precede the start. Dismissing the draft prompt is retained for the session. The form and cover gallery retain separate scroll positions when reopened, including returning focus from the gallery. The cover gallery filters bundled covers by query and category and retains those selections when reopened. Changing query or category resets gallery scroll. Its navigation and Escape handling preserve IME composition and Ctrl, Meta and Alt combinations.

Share offers the browser share control, clipboard copy or a manual-copy browser prompt. Links contain only a registered fictional sample-event ID and open the corresponding sample detail, including after reload. Form values and profile or contact entries are excluded. Unknown IDs are not accepted.

## Responsive Behavior

The phone column is centred on wider browser windows with a maximum width of 480 dp. Feed, Discover, detail and create content scroll within the column. Browser date/time and file-chooser interfaces follow the browser and operating system.

## Scope and Limitations

- Events, hosts, venues and artwork are fixed sample content. There is no live Luma account connection, event search service, map navigation or server data.
- Profile values and event drafts are held in page-session state. Reloading resets them; there is no remote profile storage or event publishing.
- Registration, contact, report, passkey and notification controls demonstrate local interface states and transitions. They do not submit registrations, contact hosts, create credentials or send notifications.
- Ticketing displays a Free price row and an interactive approval toggle. Paid ticketing, guest management and a calendar are outside this prototype.
- Browser date/time editors, local image selection and browser sharing provide Web functionality. They do not reproduce a native App picker or establish native Android/iOS acceptance.
- Notifications and Chat remain empty states. Some small marks and icons are simplified, and the bundled typeface is an open-source substitute.
