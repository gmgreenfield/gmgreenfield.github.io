---
layout: post
title: "Connecting a Household Health Chart to Epic's Sandbox"
description: "Hooking a proof of concept up to Epic's test system with SMART on FHIR, the radio button that broke it, and the bugs the fake patient turned up."
date: 2026-12-07
tags: [fhir, epic, oauth, nextjs, claude-code]
---

I had a small proof of concept called Foyer: a household chart for the ten minutes before a clinic visit. It lists each person's allergies, medicines, conditions, labs and questions, and keeps everything in the browser. It was written to read a patient record from Mayo Clinic, which runs on Epic. I wanted to try that connection against test data first.

I did this with an AI coding assistant (Claude Code), which read the code, drove the browser and made the changes. Here is what it took, including the parts that failed.

## How the Connection Works

The app is a Next.js project with no backend of its own for health data. The browser talks to Epic directly using **SMART on FHIR**:

1. The app sends you to Epic's authorize page with its client ID, a redirect address, the permissions it wants and a PKCE challenge.
2. You sign in on Epic's MyChart page and approve. The app never sees your password.
3. Epic redirects back with a one-time code.
4. The browser exchanges the code and PKCE verifier for an access token.
5. The app reads FHIR R4 resources with that token.

A browser app can't keep a secret, so it registers as a public client and relies on PKCE.

## Point the App at the Sandbox

The Mayo addresses were hardcoded, so a test client ID had nowhere to go. We added one switch:

```ts
export const EPIC_SANDBOX = process.env.NEXT_PUBLIC_EPIC_SANDBOX === "1";
const EPIC_ROOT = EPIC_SANDBOX
  ? "https://fhir.epic.com/interconnect-fhir-oauth"
  : "https://tls.mcc.apix.mayo.edu/epic-fhir";
export const MAYO_FHIR_BASE = `${EPIC_ROOT}/api/FHIR/R4`;
export const MAYO_AUTHORIZE = `${EPIC_ROOT}/oauth2/authorize`;
export const MAYO_TOKEN = `${EPIC_ROOT}/oauth2/token`;
```

The check that refuses FHIR links pointing anywhere else follows the same root.

## Register the App on Epic

At [fhir.epic.com](https://fhir.epic.com), under **Build Apps → Create**:

- **Audience:** Patients
- **Endpoint URI** (the redirect address): `http://localhost:3000/connect/callback`
- **SMART on FHIR version:** R4
- **SMART scope version:** v2
- **Dynamic clients** and **confidential client:** both unchecked
- **Incoming APIs:** read and search for the resources the app uses

Then **Save & Ready for Sandbox** and copy the **non-production** client ID. The production button can wait forever for a proof of concept, and an app can't be edited after you press it.

## The Error That Told Us Nothing

The first sign-in ended on this:

> OAuth2 Error: Something went wrong trying to authorize the client.

The client ID and redirect address were right. The cause turned out to be a single radio button. The registration was set to **SMART v1**, while the app asks for v2-style scopes such as `patient/Observation.rs`. After switching to v2 and saving, the same request reached the MyChart login.

## Sign In as a Fictional Patient

Epic publishes test logins on its [Sandbox Test Data](https://fhir.epic.com/Documentation?docId=testpatients) page. Use a patient's MyChart login, not the clinician accounts at the top. After approving access, the test patient appeared in the household with conditions, a medicine, labs, visits and reports.

## What the Test Data Exposed

A review of the code had already turned up some worrying bugs, and real-shaped data added more:

- A refresh where one category failed to download replaced the saved list with an empty one. Allergies could vanish, and the visit summary would then say none were recorded.
- The crisis warning matched "suicid" followed by a word boundary, so it missed "suicidal" and "suicide".
- The emergency warning missed "can’t breathe" typed with a curly apostrophe.
- The kidney calculation could pick up a urine creatinine result.
- A placeholder reading "Not on File" showed up as an allergy.
- A prescription that ended in 2020 still looked current.
- The same condition appeared several times.

All of these were fixed and covered by tests. For the old prescription, the end date only turned up in the free-text instructions, after two structured fields had come up empty. We label it as past instead of hiding it, since an end date doesn't prove someone stopped taking it.

## Drilling Into Reports and Visits

A report in FHIR is often mostly pointers. A `DiagnosticReport` links to `Observation` results and to a document stored as a `Binary`. A visit is an `Encounter`, and its notes are `DocumentReference` resources that point back to it. To show them, the app now also requests `patient/DocumentReference.rs` and `patient/Binary.rs`, follows the links, and displays the documents as plain text rather than rendering their HTML.

Clicking a visit now shows the provider, location, diagnosis and progress note.

## What I'd Tell Someone Starting

- Check the SMART scope version first.
- Build against the sandbox before thinking about a real record.
- Treat "the request failed" and "there is nothing there" as different answers. In a health app, mixing them up is the dangerous bug.
- Read what the data actually contains. Placeholders, duplicates and stale prescriptions all look like facts on screen.

This stays a proof of concept. It has only been run against Epic's sandbox, never a real Mayo Clinic record, and it isn't a medical tool.
