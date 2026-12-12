# StudyTrack — Student Assignment Tracker

## Overview
StudyTrack helps students organize assignments by course, deadline, priority and completion status. All accounts have identical privileges and each account has its own private records.

## Technologies and source files
- `index.html`: responsive HTML, CSS, vanilla JavaScript; Firebase modular Web SDK 11.10.0 (Authentication and Cloud Firestore).
- `firestore.rules`: owner-only permissions and server-side field validation. Publish these in the Firebase console; hosting this file does not deploy rules.
- `PROJECT_DOCUMENTATION.md`: setup, architecture and test checklist.

## Features
Email/password sign-in and sign-out; live retrieval and display via onSnapshot; add, edit, delete (with confirmation), mark complete/pending; search titles, classes and notes; filter by class and status; sort by due date; total/pending/completed counters; overdue indicators; required-field validation. Firestore saves records across refreshes. User-entered content is rendered with textContent, not interpreted as HTML.

## Data model and authorization
Firebase project: `studytrack-f077a`. Each record lives at `users/{uid}/assignments/{assignmentId}`. A parent user document is not required. Firestore generates assignment IDs. Fields: `title` (string, max 100), `class` (string, max 60), `dueDate` (YYYY-MM-DD string), `priority` (low/medium/high), `status` (pending/completed), `notes` (string, max 500). All fields are required in storage; notes may be empty. Client checks a valid date; the rules check the date string format. Authentication supplies the UID; the rules permit CRUD only when the path UID matches the authenticated UID. All other paths are denied. Account switching clears the previous list and unsubscribes from its listener. No practice-mode fallback or public database access. The old top-level assignments collection is not migrated and is no longer readable by the app; keep or remove old sample documents through the console as appropriate.

## Setup and deployment
1. Open the StudyTrack Firebase console (not the separate StudentDatabase lab). Enable Authentication → Sign-in method → Email/Password.
2. Add two sample accounts in Authentication → Users. Use fictional addresses and unique test-only passwords; share those credentials privately with the instructor, not in source files.
3. Confirm Firestore exists. Replace the old rules with `firestore.rules` and publish.
4. Upload this folder to your GitHub repository as `StudyTrack` (or your preferred folder), using GitHub Pages from the configured publishing branch and directory. Open the resulting HTTPS `StudyTrack/` URL. If authentication configuration requires it, add the Pages hostname (without path) to Authentication → Settings → Authorized domains.
5. Test both accounts and complete the checklist below. Submit the actual published link and both account credentials in the private assignment comment.

## Test checklist — pending live verification
- [ ] Sign in with test account A, sign out, sign in with test account B.
- [ ] A: create a fictional assignment and confirm it appears in the list and Firestore.
- [ ] A: refresh the published page and confirm the assignment persists.
- [ ] A: edit title, class, deadline, priority and notes; refresh to verify persistence.
- [ ] A: mark completed and pending; verify dashboard totals.
- [ ] A: search by title/class/notes; filter by class and status.
- [ ] A: delete a test assignment, refresh and verify it stays deleted.
- [ ] A: create a second sample record; sign out and sign in as B. Confirm A's record is not visible.
- [ ] B: create a separate sample record; switch back to A and verify only A's record is visible.
- [ ] Use the Firestore Rules Playground with the two test UIDs and sample record paths to verify own read/write is allowed, cross-account read/write is denied, and unauthenticated access is denied.
- [ ] Verify missing fields and invalid values are rejected.

## Testing limitations
JavaScript syntax was checked offline. Live Firebase authentication, published rules, hosted URL and record persistence must be verified after deployment. This project contains only fictional test data; do not enter personal or sensitive information. The instructor's full documentation rubric was not supplied.
