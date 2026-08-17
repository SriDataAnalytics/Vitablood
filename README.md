# VitaBlood — Blood Bank App (Java + XML, Android)

A native Android app connecting blood donors with people who need blood, built with Java and XML layouts. Data is stored locally with SQLite, so it persists across app restarts.

## Screens (10, starting from Login)
1. **Login** — local email/password sign-in (SQLite `users` table, no server)
2. **Sign Up** — create a local account
3. **Home Dashboard** — greeting, live donor/request counts, navigation cards, profile icon
4. **Register as Donor** — name, age (18–65 validated), blood group, phone, city
5. **Find Donors** — browse/filter donors by blood group, tap a row for details
6. **Donor Detail** — full donor info, call button, remove donor
7. **Request Blood** — patient name, blood group, units, urgency, hospital, contact
8. **View All Requests** — list of all requests, tap a row for details
9. **Request Detail** — full request info, call, mark as Fulfilled/Pending, delete
10. **Profile** — logged-in user info, local data stats, log out

## How to open
1. Open Android Studio → **Open** → select the `BloodBank` folder.
2. Let Gradle sync (it will download the Gradle 8.4 wrapper automatically).
3. Run on an emulator or device (minSdk 21 / Android 5.0+).
4. On first launch, log in with the pre-loaded demo account (or sign up your own):
   - **Email:** `demo@vitablood.com`
   - **Password:** `demo123`

## Demo Data
The app comes pre-loaded with sample data on first install, so it's ready for a demo or presentation without any manual setup:
- **10 sample donors** across all 8 blood groups, spread across different cities
- **6 sample blood requests** with a mix of urgency levels (Normal / Urgent / Critical) and statuses (Pending / Fulfilled)
- 1 demo login account

This seed data is inserted once when the local database is first created (`DatabaseHelper.onCreate()`), and all of it lives on-device — you can freely add, edit, or delete records during your demo and they'll persist normally.

## Structure
```
app/src/main/java/com/example/bloodbank/
  LoginActivity.java           – screen 1: local login
  SignupActivity.java          – screen 2: local account creation
  MainActivity.java            – screen 3: dashboard
  DonorRegisterActivity.java   – screen 4: donor sign-up form
  DonorListActivity.java       – screen 5: donor search/list
  DonorDetailActivity.java     – screen 6: donor detail + call/remove
  RequestActivity.java         – screen 7: blood request form
  RequestListActivity.java     – screen 8: request list
  RequestDetailActivity.java   – screen 9: request detail + call/fulfill/delete
  ProfileActivity.java         – screen 10: profile + logout
  DonorAdapter.java / RequestAdapter.java – RecyclerView adapters
  Donor.java / BloodRequest.java – data models
  DatabaseHelper.java          – SQLite database helper (users, donors, requests)
  SessionManager.java          – local login-session tracking (SharedPreferences)

app/src/main/res/
  layout/   – all XML screens
  values/   – colors, strings, styles, theme
  drawable/ – button/input/badge/card shapes, launcher icon
```

## Sample Data (for demos/presentations)
The app auto-loads on first run so it's never empty for a demo:
- **10 sample donors** across all 8 blood groups, spread across multiple cities
- **6 sample blood requests** with a mix of Normal/Urgent/Critical urgency and Pending/Fulfilled status
- **Demo login account:** `demo@vitablood.com` / `demo123` — use this to skip Sign Up and jump straight in

## Data & Storage
Everything — accounts, donors, and requests — is stored **entirely on the device** via SQLite (`bloodbank.db`) and SharedPreferences (login session only). There is no server, backend, or internet dependency anywhere in the app.

## Next steps you could add
- Edit donor & request entries (currently view/delete only)
- Admin login / role-based access
- Push notifications for urgent/critical requests
- Export donor list to CSV
