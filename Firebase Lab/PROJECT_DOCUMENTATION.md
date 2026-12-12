# StudyTrack — Student Assignment Tracker

StudyTrack helps students organize assignments by course, deadline, priority and completion status. All accounts have identical privileges and each account has its own private records.

## Technologies and source files
- `index.html`: responsive HTML, CSS, vanilla JavaScript Firebase modular Web SDK 11.10.0 (Authentication and Cloud Firestore).
- `firestore.rules`: owner-only permissions and server-side field validation. Publish these in the Firebase console; hosting this file does not deploy rules.
- `PROJECT_DOCUMENTATION.md`: setup, architecture and test checklist.

## Features
Email/password sign-in and sign-out and live retrieval and display via onSnapshot. You can add, edit, delete (with confirmation), mark complete/pending, search titles, classes and notes, filter by class and status, and sort by due date. It has total/pending/completed counters, overdue indicators, and required-field validation. Firestore saves records across refreshes. User-entered content is rendered with textContent, not interpreted as HTML.

## Data model and authorization
Firebase project: `studytrack-f077a`. Each record lives at `users/{uid}/assignments/{assignmentId}`. Firestore generates assignment IDs. Fields: `title` (string, max 100), `class` (string, max 60), `dueDate` (YYYY-MM-DD string), `priority` (low/medium/high), `status` (pending/completed), `notes` (string, max 500). Client checks a valid date, and rules check the date string format. Authentication supplies the UID and the rules permit CRUD only when the path UID matches the authenticated UID. All other paths are denied. Account switching clears the previous list and unsubscribes from its listener. The old top-level assignments collection is not migrated and is no longer readable by the app; keep or remove old sample documents through the console as appropriate.

## Test
To test it, sign in with email: user1@example.com password: password. Create an assignment for user1, then sign out and sign back in as email: user2@example.com password: password. 
