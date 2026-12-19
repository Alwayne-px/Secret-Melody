# Secret Melody — Full Frontend Prototype

## Run it
1. Extract the ZIP.
2. Open the `SecretMelody_FullPrototype` folder in VS Code.
3. Open `index.html` in a browser, or use the Live Server extension.

## Pages
- `index.html` — public homepage and dedication feed
- `explore.html` — searchable/filterable public feed
- `create.html` — dedication creator
- `message.html` — dedication viewing page
- `register.html` / `login.html` — account UI demonstrations
- `dashboard.html` — locally created dedications
- `admin.html` — local report moderation demonstration

## Implemented frontend demo behavior
- Search and mood filters
- Create a dedication and save it in browser LocalStorage
- Public/private visibility field (private items are omitted from public feed)
- Generate a local message URL using an ID
- View dedication details and copy the current URL
- Submit a local report
- Demo admin page to dismiss reports or remove locally stored posts
- Responsive navigation and layouts

## Important limitations
This is a frontend-only prototype. LocalStorage is not secure and is not shared across devices or users. A private URL is NOT truly private: anyone who obtains the URL may be able to open it, and the data is stored in the browser. Do not use this demo for confidential letters, real passwords, or sensitive personal information.

Before public launch, add a backend and database with:
- Secure authentication and password hashing
- Server-side authorization for private messages
- Random, revocable share tokens and optional server-side password protection
- Server-side report storage and moderation permissions
- Rate limiting, validation, CSRF protection, and safe output handling
- Real user ownership and account deletion
- Approved music embeds and properly licensed lyrics

Sample homepage dedications are demonstration content. No actual music playback or lyrics are bundled.
