# Sats Khazana: ads dekho, speed badhao, sats Speed wallet mein nikalo

Is folder mein do cheezein hain:

| Folder | Kya hai |
|---|---|
| `backend/` | Server (Node.js). Balance yahin rehta hai, AdMob se ad verify hota hai, withdrawal Speed API se jata hai. Aapke liye `/admin` page bhi hai. |
| `app/` | Android app (Flutter). Mine, Wallet, History teen screen. |

## Pehle ye 5 baatein padh lo

1. **Ye asli Bitcoin mining nahi hai.** Sats ad ki kamai ka hissa hain jo aap users ko dete ho. App ke andar aur Play Store listing mein "Bitcoin mining" mat likho, "rewards" ya "earn sats" likho. Google Play ka rule hai ki app jhooth bolkar mining ka daava na kare, aur phone par mining bilkul allowed nahi.
2. **Paisa ka hisaab:** Aap jitne sats do, usse zyada ad se kamao. Default numbers (`backend/.env.example`):
   - Ek ad = `BOOST_SATS_PER_HOUR` x `BOOST_MINUTES` / 60 = **1.5 sats** ka kharcha.
   - Bina ad ke base speed = 0.2 sats/hour, yaani din ke 24 ghante mein **4.8 sats** tak.
   - Ek user ka din ka maximum kharcha = 10 ads x 1.5 + 4.8 = **19.8 sats**.
   - Ek ad ki kamai (sats mein) = `(eCPM / 1000)` ko 1 sat ki dollar keemat se bhaag do. Example: eCPM $3 aur BTC $100,000 ho to 1 sat = $0.001, to ek ad ~3 sats kamata hai. **Ye sirf example hai.** Apna asli eCPM AdMob Reports mein dekho aur numbers us hisaab se badlo.
   - Agar base speed se bhi bachna hai to `BASE_SATS_PER_HOUR=0` kar do, tab sirf ad dekhne wale kamayenge.
3. **Cheating hoti hai.** Log kai account banate hain, emulator use karte hain, ya khud apne ads click karte hain. Isliye: server par har cheez ginti hoti hai (balance phone mein nahi hai), AdMob ka signed callback check hota hai, din ke 10 ads ki limit hai, naye account par 24 ghante withdrawal band hai, aur **har withdrawal aap `/admin` par approve karte ho** (`AUTO_PAYOUT=false`). Shuru mein ise aise hi rakho. Apne ads par khud click mat karna, AdMob account ban ho sakta hai.
4. **Server hamesha chalu aur data safe hona chahiye.** Free hosting jo band ho jati hai ya disk mita deti hai, wo yahan galat hai, kyunki balance `data.sqlite` file mein hai. Chhota paid server (VPS) ya aisa host lo jisme permanent disk ho, aur `data.sqlite` ka roz backup lo.
5. **Kanoon aur tax:** Crypto rewards ka tax aur rules desh ke hisaab se alag hain. Launch se pehle kisi CA ya vakeel se pooch lo. Privacy policy zaroori hai (ads aur device data ke liye).

## Step 1: Server apne computer par chalake dekho (5 minute)

Node.js 22.13 ya naya chahiye (nodejs.org se).

```bash
cd backend
npm test                      # 6 tests chalenge, sab pass hone chahiye
DEV_MODE=true SPEED_MOCK=true ADMIN_KEY=test123 ADMOB_SSV_VERIFY=false node server.js
```

Browser mein `http://localhost:8080/admin` kholo, key `test123` daalo. Yahan se withdrawals approve ya reject hote hain. `SPEED_MOCK=true` ka matlab payout nakli hai, asli sats nahi jate.

## Step 2: Server internet par rakho

Kisi bhi host par `backend/` folder chalao (Node 22, ya `Dockerfile` use karo). Ye environment variables set karo (poori list `.env.example` mein hai):

- `ADMIN_KEY` = lamba random password
- `SPEED_SECRET_KEY` = Speed ki secret key (Step 4)
- `TRUST_PROXY=true`
- `DB_PATH` = permanent disk par ek jagah, jaise `/data/data.sqlite`
- **`DEV_MODE`, `SPEED_MOCK` aur `ADMOB_SSV_VERIFY=false` production mein set mat karna.**

Server ka address HTTPS hona chahiye, jaise `https://api.aapkadomain.com`.

## Step 3: AdMob (asli ads)

1. admob.google.com par account banao, app add karo (Android), phir ek **Rewarded** ad unit banao.
2. Us ad unit ki **Advanced settings → Server-side verification** mein callback URL daalo: `https://api.aapkadomain.com/admob/ssv`
3. Server mein `ADMOB_AD_UNIT_IDS` mein apna ad unit id daalo (extra suraksha ke liye).
4. Jab tak AdMob account approve na ho, Google ke test ads (app mein pehle se laga hai) se kaam chalao.

Ye flow tab chalta hai: app ad dikhata hai, Google aapke server ko signed message bhejta hai, server signature check karke boost deta hai. App khud boost nahi de sakta.

## Step 4: Speed wallet payout

1. Speed account mein API/developer section se **secret key** lo aur `SPEED_SECRET_KEY` mein daalo.
2. **Speed account mein sats rakho**, kyunki users ko isi balance se payment jati hai.
3. Code Speed ki `POST /send` API use karta hai (Lightning address par SATS bhejna). Speed ke docs mein login ka exact tarika saaf nahi likha tha, maine HTTP Basic (key username, password khali) lagaya hai. Pehle chhoti rakam (jaise 300 sats) apne hi wallet par bhej kar check karo. Agar 401 aaye to `backend/server.js` mein `speedSend` ke andar `authorization` header Speed ke docs ke hisaab se badlo.
4. Agar payment ka natija saaf na mile to withdrawal **"review"** mein chala jata hai aur paisa wapas nahi hota. `/admin` mein "review" list kholo, Speed dashboard mein dekho ki payment gayi ya nahi, phir "it was paid" ya "not paid, refund" dabao.

## Step 5: Android app banao

Flutter install karo (docs.flutter.dev/get-started/install) aur Android Studio.

```bash
cd app
flutter create --org com.aapkanaam --project-name sats_khazana --platforms android .
python3 tools/setup_android.py --dev          # internet permission, AdMob test id, minSdk 23
flutter pub get
```

Emulator par test (server computer par Step 1 wala chal raha ho):

```bash
flutter run --dart-define=API_BASE=http://10.0.2.2:8080 --dart-define=DEV_GRANT=true
```

`DEV_GRANT=true` sirf testing ke liye hai (server `DEV_MODE=true` pe chalna chahiye). Asli phone par `10.0.2.2` ki jagah computer ka IP daalo.

Release ke liye:

```bash
python3 tools/setup_android.py --production --admob-app-id ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY
flutter build apk --release \
  --dart-define=API_BASE=https://api.aapkadomain.com \
  --dart-define=REWARDED_AD_UNIT=ca-app-pub-XXXXXXXXXXXXXXXX/ZZZZZZZZZZ
```

Play Store ke liye `flutter build appbundle` aur signing key chahiye (docs.flutter.dev/deployment/android). Ye 3 chizein asli ID se badalna mat bhoolna: AdMob **app id**, rewarded **ad unit id**, aur `API_BASE`.

## Launch se pehle ki checklist

- [ ] `npm test` pass
- [ ] Test ad dekha, boost mila, balance badha
- [ ] Withdraw request `/admin` mein dikhi, approve par apne wallet mein 300 sats pahunche
- [ ] Server ko band karke dobara chalaya, balance wahi raha
- [ ] Release app mein `DEV_GRANT` aur server par `DEV_MODE` band hain
- [ ] App aur store listing mein "mining" jaisa daava nahi hai, "sats ad revenue se milte hain" saaf likha hai
- [ ] Privacy policy ka link hai

## Kya test hua, kya nahi

- **Server:** `backend/server.test.js` ke 6 tests chalke dekhe gaye. Inme hai: server par balance badhna, AdMob signature sahi/galat hona, ek ad ka reward sirf ek baar milna, doosre ke ad session se chori na hona, din ki ad limit, aur withdrawal ka approve/reject/fail par paisa wapas aana.
- **Android app:** Is machine par Flutter aur internet nahi tha, isliye app **build ya run nahi ki gayi**. Code dhyan se likha hai, par pehli baar build par chhoti compile error aa sakti hai (Flutter versions mein naam badalte rehte hain). Aaye to error ka text bhej dena, turant theek kar dunga.
- **Asli AdMob aur asli Speed payment:** nakli key ke saath test hue, asli account ke saath nahi. Upar Step 3 aur 4 ki chhoti jaanch zaroor karna.

## Files ka naksha

```
backend/server.js        poora server (balance, ads, withdrawal, admin page)
backend/server.test.js   automatic tests
backend/.env.example     saari settings
app/lib/main.dart        app ka dhancha aur 3 tab
app/lib/app_state.dart   live balance, ad dikhana
app/lib/api.dart         server se baat
app/lib/screens/         Mine, Wallet, History
app/tools/setup_android.py   Android settings apne aap theek karta hai
```

## Bina Flutter install kiye APK banana (GitHub se)

1. github.com par free account banao aur ek **private** repository banao.
2. `sats-khazana` folder ki saari files (andar ka `.github` folder bhi) us repository mein upload karo.
3. Repository mein **Settings → Secrets and variables → Actions → New repository secret** kholo aur ye secrets banao: `API_BASE` (zaroori, aapke server ka `https://` address), `ADMOB_APP_ID` aur `REWARDED_AD_UNIT` (optional, khali chhodo to Google ke test ads chalenge).
4. **Actions** tab → **Build APK** → **Run workflow**.
5. 10 se 15 minute baad run khol kar neeche **Artifacts** se `sats-khazana-apk` download karo. Usme `app-arm64-v8a-release.apk` phone mein install karo.

Ye APK debug key se sign hoti hai. Dost ya testers ko bhejne ke liye theek hai. Play Store ke liye tutorial ka Part 7 dekho.
