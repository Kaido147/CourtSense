---
name: CourtSense Premium System
colors:
  surface: '#fcf9f2'
  surface-dim: '#dcdad3'
  surface-bright: '#fcf9f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ec'
  surface-container: '#f0eee7'
  surface-container-high: '#ebe8e1'
  surface-container-highest: '#e5e2db'
  on-surface: '#1c1c18'
  on-surface-variant: '#42474e'
  inverse-surface: '#31312c'
  inverse-on-surface: '#f3f0ea'
  outline: '#73777e'
  outline-variant: '#c2c7ce'
  surface-tint: '#3e6183'
  primary: '#00243e'
  on-primary: '#ffffff'
  primary-container: '#123a5a'
  on-primary-container: '#81a4c9'
  inverse-primary: '#a7caf1'
  secondary: '#0051d5'
  on-secondary: '#ffffff'
  secondary-container: '#316bf3'
  on-secondary-container: '#fefcff'
  tertiary: '#002722'
  on-tertiary: '#ffffff'
  tertiary-container: '#003f38'
  on-tertiary-container: '#03b4a2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cfe5ff'
  primary-fixed-dim: '#a7caf1'
  on-primary-fixed: '#001d34'
  on-primary-fixed-variant: '#25496a'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b4c5ff'
  on-secondary-fixed: '#00174b'
  on-secondary-fixed-variant: '#003ea8'
  tertiary-fixed: '#71f8e4'
  tertiary-fixed-dim: '#4fdbc8'
  on-tertiary-fixed: '#00201c'
  on-tertiary-fixed-variant: '#005048'
  background: '#fcf9f2'
  on-background: '#1c1c18'
  surface-variant: '#e5e2db'
  deep-civic-blue: '#123A5A'
  trust-blue: '#2563EB'
  teal-guidance: '#14B8A6'
  soft-sky: '#E0F2FE'
  ivory-bg: '#FAF7F0'
  warm-amber: '#F59E0B'
  safety-red: '#DC2626'
  success-green: '#16A34A'
  gradient-route: 'linear-gradient(135deg, #2563EB 0%, #14B8A6 100%)'
  gradient-bg: 'linear-gradient(180deg, #FAF7F0 0%, #E0F2FE 100%)'
  gradient-glow: radial-gradient(circle, rgba(245, 158, 11, 0.15) 0%, rgba(245, 158,
    11, 0) 70%)
typography:
  hero-headline:
    fontFamily: manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  section-title:
    fontFamily: manrope
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-main:
    fontFamily: publicSans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: publicSans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.01em
  badge-text:
    fontFamily: publicSans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  container-max: 1200px
  gutter: 24px
---

# CourtSense DESIGN.md

## Product Identity

CourtSense is an AI-powered Action Route assistant for Filipinos facing stressful legal, accident, labor, barangay, debt, workplace, or safety situations.

CourtSense is not an AI lawyer and not a government reporting portal. It is a legal and incident navigation assistant that turns a messy real-life story into a clear action route and an agency-ready packet.

Core promise:

From messy story to the right next step.

Tagline:

Get your action route.

Product metaphor:

Google Maps for legal and reporting situations.

The experience should feel like the user is being guided from confusion to clarity.

---

## Design Personality

CourtSense should feel:

- calm
- trustworthy
- modern
- intelligent
- civic-minded
- human
- protective
- prepared
- premium
- reassuring

It should not feel:

- boring
- bureaucratic
- intimidating
- like a law firm
- like a government form
- like a generic chatbot
- like a basic reporting app

---

## Visual Direction

Use a premium AI civic-tech visual language.

Core visual motifs:

- route lines
- glowing path nodes
- map-inspired connections
- destination pins
- floating agency chips
- soft glassmorphism cards
- warm gradients
- readiness meters
- packet/document previews
- safety and trust indicators

The app should visually communicate:

“You are here. Here is your safest next step. Here is what to bring.”

---

## Color System

Primary colors:

- Deep civic blue: #123A5A
- Trust blue: #2563EB
- Teal guidance: #14B8A6
- Soft sky: #E0F2FE
- Ivory background: #FAF7F0
- Warm amber: #F59E0B
- Safety red: #DC2626
- Success green: #16A34A

Suggested gradients:

- Blue to teal for route and AI elements
- Ivory to soft sky for backgrounds
- Amber glow for urgency or important next steps

Avoid harsh neon colors. The UI should feel premium, not playful or childish.

---

## Typography

Use a modern, highly readable sans-serif typeface.

Typography should feel clean, civic, and friendly.

Hierarchy:

- Hero headline: large, bold, emotionally clear
- Section titles: confident and direct
- Body text: simple, plain language
- Labels: concise and accessible
- Badges: short, high-contrast, easy to scan

Avoid legal jargon.

---

## Layout Principles

Design around the Action Route.

The app should not be a stack of normal cards. It should feel like a guided path.

Use:

- split hero layouts
- route map previews
- two-column dashboards on desktop
- vertical step-by-step route on mobile
- sticky bottom actions on mobile
- progressive disclosure
- strong visual hierarchy
- lots of breathing room
- large touch targets

---

## Core UI Components

### ActionRouteMap

A visual connected route showing:

Messy Story → Safety Check → Situation Match → Best Next Stop → Bring This With You → CourtSense Packet

Each node should have:

- icon
- label
- status
- short explanation

### BestNextStopCard

Shows the recommended first action or agency.

Example:

Best Next Stop:
Medical facility + Police / Traffic Enforcement

Why:
Injury was mentioned and an official incident report may be needed.

### SmartIncidentPin

A location helper card.

Options:

- I know the location
- I am still near the location — use my current location
- I do not remember exactly

Important helper text:

Use current location only if you are still at or near where the incident happened.

### MissingInfoRadar

A visual scanning/radar card that detects missing information.

Examples:

- exact time
- exact location
- witness names
- police report status
- medical certificate

### ReportReadinessScore

A circular or horizontal readiness meter.

Example:

58% ready

Already have:

- plate number
- photos
- injury details

Still missing:

- medical certificate
- police report
- witness names

### BringThisWithYouPack

A practical evidence kit.

Groups:

- Incident proof
- Medical proof
- Report proof
- People/witnesses
- Work documents
- Debt documents

### AgencyReadyPacket

A final packet preview tailored to the next agency.

Types:

- Police-ready packet
- Barangay-ready packet
- DOLE-ready packet
- PAO-ready packet
- Small Claims-ready packet
- Medical/Emergency-ready packet

### PrivacyModeToggle

Masks sensitive details before printing or sharing.

Mask:

- full names
- exact addresses
- phone numbers
- ID numbers
- names of minors
- sensitive personal details

### PacketPreview

A document preview that can be reviewed, edited, printed, or downloaded.

---

## Motion and Transitions

Transitions are central to the experience.

Use subtle, premium motion:

- route line drawing animation
- route nodes activating one by one
- cards sliding up softly
- agency chips floating into place
- readiness score counting up
- missing info radar pulse
- checklist checkmark animation
- privacy mask fade-in
- packet preview unfolding like a document
- loading route transforming into results route
- mobile bottom sheet transitions

Motion should feel calming and purposeful, not distracting.

---

## Screen Guidelines

### Landing Page

Hero headline:

From messy story to the right next step.

Subheadline:

CourtSense maps where to report, what to bring, what to ask, and what to do next — before going to PAO, DOLE, barangay, police, or court.

Primary CTA:

Start My Action Route

Secondary CTA:

View Sample Packet

Hero visual:

Interactive-looking Action Route Preview with:

- user story
- detected situation
- best next stop
- readiness score
- route nodes
- floating agency chips

### Intake Page

Title:

Tell CourtSense what happened.

Subtitle:

Write it naturally. English, Filipino, Taglish, or dialect-style input is okay.

Main textarea placeholder:

Halimbawa: Naaksidente ako sa motor kagabi. Binangga ako ng kotse, may sugat ako, pero nakuha ko yung plate number…

Include:

- smart scenario chips
- guided follow-up questions
- Smart Incident Pin
- evidence chips
- Privacy Mode
- live route builder preview

CTA:

Build My Action Route

### Loading Page

Title:

Building your action route…

Show route-building steps:

- Understanding your story
- Checking urgent safety signals
- Matching your situation
- Finding your best next stop
- Building your evidence pack
- Preparing your CourtSense Packet

No basic spinner. Use animated route/path visual.

### Results Page

Title:

Your Action Route is Ready

Top summary:

- detected situation
- urgency
- best next stop
- readiness score
- privacy mode

Main components:

- Action Route Map
- Best Next Stop
- Smart Incident Pin
- Missing Info Radar
- Report Readiness Score
- Bring This With You Pack
- What to Ask When You Arrive
- What Not To Do
- Possible Challenges
- Sources Used
- Generate CourtSense Packet

### Packet Review Page

Title:

Your CourtSense Packet

Subtitle:

Review, edit, and print this before going to the recommended office.

Show:

- packet type badge
- editable sections
- privacy masking
- document preview
- print/download/copy buttons

### Printable Brief

Clean one-page document.

Sections:

- Situation Summary
- Best Next Stop
- Action Route
- Bring This With You
- Questions to Ask
- Missing Information
- Notes
- Disclaimer

---

## Content Rules

Never call CourtSense an AI lawyer.

Never say:

- you will win
- guaranteed
- you definitely have a case
- you are entitled to money
- 100% chance

Use careful phrasing:

- You may have possible options depending on the facts and evidence.
- A lawyer, PAO, or proper agency can assess this further.
- This can help you prepare before reporting.

Always show:

This is legal information only and not a substitute for advice from a lawyer.

---

## Accessibility

Design must be usable by ordinary Filipino users.

Requirements:

- high contrast
- readable text
- large buttons
- mobile-first
- simple language
- visible emergency guidance
- no hidden critical actions
- clear disclaimer
- easy print/download actions

---

## Final Design Goal

CourtSense should make judges immediately think:

“This is not another reporting app. It turns a stressful story into a clear route and a ready-to-bring packet.”

The UI should feel memorable, useful, trustworthy, and visually distinct.