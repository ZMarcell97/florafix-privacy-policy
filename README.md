# Privacy Policy for FloraFix
**Last updated:** December 04, 2026

**Data Controller:** Marcell Zanathy  
**Contact:** florafix.support@gmail.com

FloraFix ("we", "our", or "us") is committed to protecting your privacy. This Privacy Policy explains how your personal data is collected, stored, and processed when you use the FloraFix mobile application in accordance with the EU General Data Protection Regulation (GDPR).

### 1. Information We Collect and Legal Basis
To provide cloud synchronization, species identification, and personalized plant care features, we process the following data:

* **Account Data (GDPR Art. 6(1)(b) – Performance of a Contract):** When you sign in (via email, Google Sign-In, or anonymous session), we process your email address (if provided) and a unique Firebase User ID (`user_ref`) to authenticate your account and isolate your saved data.
* **Saved Plant & Care Data (GDPR Art. 6(1)(b)):** When you save a plant or Tour Mode species identification to your FloraDex, we store the compressed plant image, plant name, identification or diagnostic notes, and—for care entries—watering schedule parameters (`watering_interval_days`, `next_watering_date`, and local notification IDs) in our cloud database.
* **Images for Analysis (GDPR Art. 6(1)(a) – Consent):** Photos captured via your camera or selected from your gallery for plant disease diagnosis or Tour Mode species identification.

### 2. Device Permissions (Camera, Gallery, Notifications)
* **Camera and Photo Library:** Used solely when you actively capture or select an image for plant analysis or saving to your FloraDex.
* **Notifications (`POST_NOTIFICATIONS`):** Used strictly to deliver local watering reminders configured by you on your device. Notification triggers are scheduled and processed locally on your device and are not used for marketing, advertising, or tracking.

### 3. Cloud Storage and Third-Party Processors
We do not sell your personal data or share it with advertisers. To operate the app, we rely on the following trusted service providers acting as data processors:

* **Google Firebase (Google Ireland Limited / Google LLC):** Used for user authentication (Firebase Authentication) and secure cloud storage of your user profile and saved FloraDex entries (Cloud Firestore / Firebase Storage).
* **Google Gemini API (Google LLC):** Selected plant images, environmental context (indoor/outdoor), and optional user notes are transmitted securely over HTTPS to the Google Gemini API (under Paid Services data processing terms) solely to generate real-time species identification (Tour Mode) and plant health diagnostic results. For further details, please review the Google Privacy Policy.
* **Wikipedia / Wikimedia Commons:** To display reference thumbnails for identified species, the app queries the public Wikipedia/Wikimedia Commons API using only the scientific (Latin) species name. No personal data or user identifiers are sent; however, the client's IP address is visible to Wikimedia servers as part of a standard HTTPS request. Reference images are licensed under Creative Commons (CC BY / CC BY-SA) or Public Domain, with clickable source and license attribution provided in the app.
* **Anonymous AI Quality Reports (GDPR Art. 6(1)(f) – Legitimate Interest):** If you submit an in-app report regarding an inaccurate AI result, only the plant species name, error category, and timestamp are stored in Firebase Firestore (without personal identifiers) for up to 90 days to improve diagnostic safety.
* Following the expiration of the 90-day retention period, data deletion is carried out through periodic, scheduled database maintenance.

**International Data Transfers:** Where personal data is processed by Google LLC in the United States, transfers are safeguarded under the EU–U.S. Data Privacy Framework (DPF) and Standard Contractual Clauses approved by the European Commission.

### 4. Data Retention
Your account information and saved FloraDex records are retained only for as long as your account remains active. Temporary images submitted for analysis that are not saved to your FloraDex are processed in real time and are not permanently retained on our servers.

### 5. Children's Privacy
FloraFix is intended for users aged 18 and older. We do not knowingly collect personal data from children under 18. If you believe a minor has provided personal data, please contact us for immediate deletion.

### 6. User Rights and Account Deletion
Under the GDPR, you have the right to request access to, rectification of, or erasure of your personal data, as well as the right to data portability, restriction of processing, the right to object to processing based on legitimate interests, and the right to withdraw your consent at any time (without affecting the lawfulness of processing based on consent before its withdrawal).

* **Individual Entry & Reminder Deletion:** You can disable any watering reminder or delete individual saved plants directly inside the FloraDex screen at any time, which also removes the associated scheduled local notification from your device.
* **In-App Account Deletion (Immediate):** You can permanently delete your account and all associated cloud data (saved plants, images, watering schedules, and user profile) at any time directly inside the app by tapping `"Fiók törlése"` (Delete Account) at the bottom of the main screen.
* **Deletion via Web / Email:** If you have already uninstalled the app, you may request complete deletion of your account and all associated data by emailing florafix.support@gmail.com from your registered email address (or providing your user details). Requests are processed within 72 hours.
* **Supervisory Authority:** You have the right to lodge a complaint with your local data protection authority, in Hungary the National Authority for Data Protection and Freedom of Information (NAIH) (www.naih.hu).

### 7. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any changes will be posted directly on this page with an updated revision date.

**AI Disclaimer:** Plant identification and diagnostic results are generated by artificial intelligence for informational purposes only and do not constitute professional botanical, agricultural, or veterinary advice.

---

### 8. Terms of Use & Limitation of Liability
FloraFix is provided strictly for hobby and educational plant care purposes to users aged 18 and older. You must not use the application to determine whether any plant is safe for human or animal consumption, medicinal use, or dietary purposes. While we strive for accuracy, AI-generated identifications and toxicity indicators may be incorrect or incomplete. To the fullest extent permitted by applicable law, the developer excludes liability for any indirect or consequential damages arising from reliance on the app's output (without limiting liability where exclusion is prohibited by statutory law, such as intentional harm or injury to life, body, or health).

---

# Adatvédelmi Nyilatkozat a FloraFix Alkalmazáshoz
**Utolsó frissítés:** 2026. december 04.

**Adatkezelő:** Zanathy Marcell  
**Kapcsolat:** florafix.support@gmail.com

A FloraFix („mi”) elkötelezett a felhasználók magánéletének védelme mellett. Jelen Adatvédelmi Nyilatkozat az Európai Unió Általános Adatvédelmi Rendeletével (GDPR) összhangban ismerteti, hogyan kezeljük az adataidat a FloraFix mobilalkalmazás használata során.

### 1. Kezelt adatok köre és az adatkezelés jogalapja
A felhőalapú mentés, a fajhatározás és a személyre szabott növényápolási funkciók biztosításához az alábbi adatokat kezeljük:

* **Fiókadatok (GDPR 6. cikk (1) bekezdés b) pont – Szerződés teljesítése):** Bejelentkezéskor (e-mail címmel, Google-fiókkal vagy vendég/anonim munkamenettel) az e-mail címedet (amennyiben megadtad) és az egyedi Firebase felhasználói azonosítódat (`user_ref`) kezeljük a fiókod azonosításához és saját adataid elkülönítéséhez.
* **Mentett növények és gondozási adatok (GDPR 6. cikk (1) b) pont):** Amikor elmentesz egy növényt vagy Túra módos fajhatározási találatot a FloraDex gyűjteményedbe, a tömörített növényfotót, a növény nevét, az azonosítási vagy diagnosztikai megjegyzéseket, valamint – gondozási bejegyzések esetén – a locsolási emlékeztető beállításait (`watering_interval_days`, `next_watering_date`, helyi értesítés azonosítója) felhőalapú adatbázisban tároljuk.
* **Elemzésre küldött képek (GDPR 6. cikk (1) a) pont – Hozzájárulás):** A kamerával készített vagy a galériából kiválasztott fotók a növényegészségügyi diagnosztika vagy a Túra módos fajhatározás elvégzéséhez.

### 2. Készülékengedélyek (Kamera, Galéria, Értesítések)
* **Kamera és Fotókönyvtár:** Kizárólag akkor használjuk, amikor te magad készítesz vagy választasz ki egy képet az elemzéshez vagy a FloraDexbe történő mentéshez.
* **Értesítések (`POST_NOTIFICATIONS`):** Kizárólag a készülékeden általad beállított helyi locsolási emlékeztetők megjelenítésére szolgál. Az értesítések ütemezése helyben, az eszközödön fut, marketing-, hirdetési vagy követési célra nem használjuk.

### 3. Felhőalapú tárolás és adatfeldolgozók
Személyes adataidat nem értékesítjük, és nem adjuk át hirdetőknek. Az alkalmazás működtetéséhez az alábbi adatfeldolgozókat vesszük igénybe:

* **Google Firebase (Google Ireland Limited / Google LLC):** A felhasználói hitelesítéshez (Firebase Authentication), valamint a profilod és a mentett FloraDex növényeid biztonságos felhőalapú tárolásához (Cloud Firestore / Firebase Storage).
* **Google Gemini API (Google LLC):** A kiválasztott növényfotókat, a környezeti kontextust (beltéri/kültéri elhelyezés) és az opcionális szöveges megjegyzéseket titkosított (HTTPS) kapcsolaton keresztül továbbítjuk a Google Gemini API felé (Paid Services adatfeldolgozói feltételek mellett), kizárólag a valós idejű fajhatározási (Túra mód) és diagnosztikai eredmény előállítása céljából. További részletek a Google Adatvédelmi Irányelveiben találhatók.
* **Wikipédia / Wikimedia Commons:** Az azonosított fajok referenciaképeinek megjelenítéséhez az alkalmazás a nyilvános Wikipedia/Wikimedia Commons API-t kérdezi le, kizárólag a növény tudományos (latin) fajnevének megadásával. Személyes adat vagy felhasználói azonosító nem kerül továbbításra, de a szokásos HTTPS-kérés részeként a kliens IP-címe látható a Wikimedia szerverei számára. A képek Creative Commons (CC BY / CC BY-SA) vagy közkincs licenc alatt állnak, kattintható forrás- és licencmegjelöléssel.
* **Anonim AI-hibajelentések (GDPR 6. cikk (1) f) pont – Jogos érdek):** Amennyiben az alkalmazáson belül jelzel egy hibás AI-elemzést, kizárólag a fajnév, a hiba típusa és az időbélyeg kerül mentésre a Firebase Firestore adatbázisba (személyes azonosítók nélkül), legfeljebb 90 napig a rendszer biztonságának javítása érdekében.
* A 90 napot meghaladó tárolási időtartam lejártát követően az adatok törlése rendszeres, ütemezett adatbázis-karbantartás keretében történik.

**Nemzetközi adattovábbítás:** Amennyiben a Google LLC az Egyesült Államokban végez adatfeldolgozást, az adattovábbítás jogszerűségét az EU–USA Adatvédelmi Keretrendszer (Data Privacy Framework) és az Európai Bizottság által jóváhagyott általános szerződési feltételek biztosítják.

### 4. Adatmegőrzési idő
A fiókadataidat és a mentett FloraDex bejegyzéseidet kizárólag addig őrizzük meg, amíg a felhasználói fiókod aktív. A FloraDexbe el nem mentett elemzési képek feldolgozása valós időben történik, azokat szervereinken nem tároljuk tartósan.

### 5. Gyermekek adatvédelme
A FloraFix 18 éven felüli felhasználók számára készült. Tudatosan nem gyűjtünk személyes adatokat 18 éven aluli gyermekektől. Amennyiben tudomásunkra jut, hogy 18 éven aluli személy adott meg adatokat, azokat haladéktalanul töröljük.

### 6. Az érintettek jogai és a fiók törlése
A GDPR alapján jogosult vagy tájékoztatást kérni a kezelt adataidról, kérheted azok helyesbítését, törlését, az adatkezelés korlátozását, élhetsz az adathordozhatóság és a jogos érdeken alapuló adatkezelés elleni tiltakozás jogával, valamint hozzájárulásodat bármikor visszavonhatod (amely nem érinti a visszavonás előtti adatkezelés jogszerűségét).

* **Egyedi bejegyzések és emlékeztetők törlése:** A FloraDex felületén bármikor kikapcsolhatod egy növény locsolási emlékeztetőjét, vagy törölheted az egyes mentett növényeket, amivel a kapcsolódó helyi értesítés is törlődik a készülékedről.
* **Fiók törlése az alkalmazáson belül (azonnali):** Fiókodat és minden hozzá tartozó felhőalapú adatot (mentett növények, képek, locsolási ütemezések, felhasználói profil) bármikor véglegesen törölhetsz az alkalmazás főoldalának alján található „Fiók törlése” gombbal.
* **Törlés weben / e-mailben:** Ha már eltávolítottad az alkalmazást a telefonodról, fiókod és minden adatod teljes körű törlését kérheted a florafix.support@gmail.com címre küldött e-mailben. A kérelmeket legfeljebb 72 órán belül teljesítjük.
* **Jogorvoslat:** Adatkezeléssel kapcsolatos panaszoddal a Nemzeti Adatvédelmi és Információszabadság Hatósághoz (NAIH) fordulhatsz (1055 Budapest, Falk Miksa utca 9–11., www.naih.hu).

### 7. Az Adatvédelmi Nyilatkozat módosítása
Fenntartjuk a jogot jelen tájékoztató frissítésére az alkalmazás fejlesztéseinek vagy a jogszabályi változásoknak megfelelően. A módosításokat ezen az oldalon tesszük közzé.

**AI felelősségkorlátozás:** A növényazonosítási és diagnosztikai eredmények mesterséges intelligencia által generált, kizárólag tájékoztató jellegű információk, és nem minősülnek szakmai botanikai, növényvédelmi vagy állatorvosi tanácsadásnak.

---

### 8. Felhasználási Feltételek és Felelősségkorlátozás
A FloraFix kizárólag hobbi és tájékoztató jellegű növényápolási célokra, 18 éven felüli felhasználók számára készült. Tilos az alkalmazást arra használni, hogy megállapítsd egy növény emberi vagy állati fogyasztásra, étkezési vagy gyógyászati célra való alkalmasságát. Bár törekszünk a pontosságra, az AI által készített fajazonosítás és toxicitási jelzés téves vagy hiányos lehet. A hatályos jogszabályok által megengedett legteljesebb mértékben a fejlesztő kizárja a felelősségét az alkalmazás eredményeire alapozott döntésekből eredő károkért (a felelősségkorlátozás nem érinti a Ptk. 6:152. § szerinti, törvényileg ki nem zárható felelősségi eseteket).
