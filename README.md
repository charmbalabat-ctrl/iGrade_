# iGrade — Temporary Frontend-Only Demo

This temporary submission build runs as a static Vite frontend. It does not call the Express API and does not require a backend server.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Demo sign-in
Use password `igrade123` with one of these accounts:

| Role | Email |
|---|---|
| Teacher | teacher1@msun.ids |
| Teacher | teacher2@msun.ids |
| Teacher | teacher3@msun.ids |
| Academic Head | head1@msun.ids |
| Academic Head | head2@msun.ids |
| Academic Head | head3@msun.ids |
| Administrator | admin1@msun.ids |
| Administrator | admin2@msun.ids |
| Administrator | admin3@msun.ids |

## Important limitations
- This is a temporary frontend demonstration, not production authentication.
- Demo credentials are checked in browser JavaScript and must not be used for real accounts.
- Data is stored in the current browser's localStorage and is not shared between devices or users.
- Refreshing the page requires signing in again.
- The original Express API project is intentionally preserved separately; backend features can be restored after submission.
