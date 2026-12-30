# TS Holidays & Days Off Manager

Single-page Hong Kong Statutory Holiday & 2-Year Contract Leave tracker for **Eva**, **Glenda**, and **Jean**.

## Access PINs
- **Helper Unlock**: `4321` — mark statutory holidays (Taken / Save for Later / Move to Date) and day-off redemptions (Use Saved Holiday / Contract Leave). Cannot edit `+` / `−` adjustments or contract quotas.
- **Admin Unlock**: `1234` — full access, including `+` / `−` brought-forward adjustments, 2-year contract leave quotas, and Christmas Day vs. Winter Solstice selection.

*(You can change `ADMIN_PIN` and `HELPER_PIN` directly inside `index.html`.)*

## Optional Multi-Device Cloud Sync (Firebase)
Out of the box, the app runs in **Local Mode** (browser `localStorage`). To sync live across phones and computers:
1. Go to [Firebase Console](https://console.firebase.google.com/) and create a free project (e.g., `ts-holidays`).
2. Add a **Web App** (`</>`) to copy your `firebaseConfig` snippet.
3. Enable **Realtime Database** (choose `asia-southeast1` / Singapore).
4. Replace the placeholder `firebaseConfig` values in `index.html` with your own config and re-upload `index.html` to GitHub.
