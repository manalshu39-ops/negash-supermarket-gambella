# Negash Supermarket — Gambella

## ማስጫን / Install
1. ሁሉንም ፋይሎች በአንድ ላይ ወደ GitHub repo ይጫኑ (Add file > Upload files). Upload all files into the same folder.
2. Settings > Pages > main / (root) > Save.
3. የPages አድራሻውን በChrome ይክፈቱ፤ የባለቤት መለያ ወዲያውኑ ይፍጠሩ። Open the Pages address and create the Owner account at once.
4. Chrome menu > "Install app" / "Add to Home screen".

## ብዙ መሣሪያ / Multi-device sync
1. Create a Google Sheet, then Extensions > Apps Script, and paste sync-server.gs.
2. Replace CHANGE-ME with a long random key. Do not commit your key to GitHub.
3. Deploy > New deployment > Web app. Execute as: Me. Access: Anyone.
4. Main device (Owner): Settings > Multi-device sync > URL + key > "Start sync from this device".
5. Other devices: open the app, enter URL + key under "Join existing shop", then sign in.

## አስፈላጊ / Limits
- Anyone with the sync key can read and change all data, including password hashes. Give it to as few people as possible, and only type it on shop devices.
- Offline tills can both sell the last item. Check System > Needs review.
- If two devices edit the same field, the last one to sync wins.
- Suited to a few devices, not 200 concurrent users.
- Receipts are not fiscal (tax) receipts.
