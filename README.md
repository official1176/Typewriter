# Nyaya Scribe

A responsive, animated browser prototype for a court dictation and document review workflow, based on the supplied product blueprint.

The project is a static HTML/CSS/JavaScript app with no third-party runtime dependencies. A small Node.js server is included for local preview and microphone access on localhost.

## Features

- Responsive navigation and page sections for desktop, tablet and mobile
- Hindi, English and mixed-language sample editing
- Local browser autosave for draft text and case details
- Court document template labels and session options
- Local microphone recording and local audio-file playback
- Demo review states: submit, approve, return for edits and lock a version
- SHA-256 draft fingerprint
- Word-compatible DOC, plain-text TXT and browser print / save-as-PDF exports
- Contact form validation
- Reduced-motion support for users who prefer less animation

## Run locally

Requirements: Node.js 18 or newer.

    npm start

Open http://127.0.0.1:4173. The server binds only to the local computer. Set the PORT environment variable to use a different port.

You can also open index.html directly for most of the interface. Browser microphone capture generally requires a secure browser context, such as localhost or HTTPS.

## Publish on GitHub

Create an empty repository on GitHub, then run these commands from this project folder:

    git init -b main
    git add .
    git commit -m "Initial Nyaya Scribe prototype"
    git remote add origin https://github.com/YOUR-ACCOUNT/YOUR-REPOSITORY.git
    git push -u origin main

For GitHub Pages, set the repository Pages source to the main branch and / (root). The app needs no build step. Microphone access on a hosted site requires HTTPS and the user's browser permission.

No license has been selected for this project. Add a license that matches how you want others to use the code before inviting reuse.

## Prototype boundary

This is a front-end workflow demonstration, not a production court system. It does not include offline speech recognition, account login, authenticated court roles, server synchronization, encryption at rest, an append-only audit service, a real digital signature, official court templates or a contact submission endpoint. The audio controls record or play audio locally but do not transcribe it. The approval buttons are demo states, and the SHA-256 value is only a content fingerprint.

Do not enter real case records or record real hearings in this prototype. A production system needs a court-approved on-device speech engine, court-controlled storage and retention, access controls, tested security, approved templates, and written deployment approval.
