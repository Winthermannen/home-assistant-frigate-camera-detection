# Guide: Frigate + Hailo-8L + Home Assistant – registreringsskyltar till mobilen

Den här guiden tar dig steg för steg från "Home Assistant och Frigate körs men pratar inte med varandra" till "när en bil kör in får jag en notis med registreringsnumret och en bild".

> **Vad är lokalt – och vad är det inte?** Bildanalysen (att hitta bilen och läsa skylten) sker helt på din egen utrustning, och inspelning är avstängd. Men: **push-notisen** till mobilen går via Googles (Android) eller Apples (iOS) pushtjänst, och därmed passerar notisens rubrik och text – alltså även registreringsnumret – dessa tjänster (Home Assistants sida säger att innehållet inte lagras hos dem, men de är ändå mellanhänder). Vill du undvika det finns [Local Push](https://companion.home-assistant.io/docs/notifications/notification-local/) i Companion-appen; den fungerar bara när telefonen är uppkopplad mot Home Assistants interna adress (hemma-wifi), och kan inte nå dig utanför hemmet. Dessutom är **Imou-kameran en molnkamera**; se steg 5 för hur du stänger dess internetåtkomst. Vid första starten laddas modeller ner en gång (steg 4), och Frigate kontrollerar som standard GitHub efter nya versioner (avstängt i vår konfiguration: `telemetry.version_check: false`).

Varje steg har en kort **Varför**-ruta, så att du lär dig vad som är bra praxis och inte bara vad du ska klicka på.

> **Version:** konfigurationen är skriven för **Frigate 0.18** (kontrollerad mot den officiella dokumentationen och källkoden för v0.18.4, december 2026). Den fungerar också i **0.17**. **0.16 godkänner den inte** (nyckeln `lpr.replace_rules` finns inte där): på 0.16, ta bort `replace_rules`-blocket och sätt `version: 0.16-0`. Hailo-delen följer Hailos community-guide ([länk](https://community.hailo.ai/t/hailo-homeassistant-frigate/18285)).

> **Menynamn:** Home Assistant bytte från och med 2026.2 namn på *Tillägg* till **Appar** (och "Tilläggsbutik" till Appbutiken). Guiden använder de nya namnen med det gamla i parentes vid första omnämnandet; har du en äldre installation gäller de gamla namnen. Hittar du inte ett menyval: använd sökrutan i Inställningar.

## Nytt i den här versionen (uppdatering efter första testet)

*Datum: 2026-12-22.* Första testet av guiden i en riktig installation (Frigate 0.18.4, Home Assistant-appen) gav två fel i loggen. Det här har ändrats och varför:

- **NYTT – steg 5, punkt 3 och 6:** kamerans RTSP-inloggning är **`admin` + enhetens lösenord/säkerhetskod**, inte e-postadressen och lösenordet till Imou-molnkontot. Listan över tecken som måste kodas innehåller nu även **`?`** (och `/`, `%`, `&`, `+`, `=`, mellanslag). Där finns ett räkneexempel, ett kommando för att koda lösenordet, ett VLC-test och en varning om att byta lösenord om det klistrats in någonstans delat.
- **NYTT – felsökning:** två nya poster med de exakta loggraderna som rubrik, så att de går att söka på: `Port missing in uri` och `Unable to connect to MQTT server: MQTT Not authorized`. Dessutom en kort post om varningen `Did not detect hwaccel`.
- **NYTT – steg 2, punkt 3:** tydligare om att användarnamnet är **inloggningsnamnet** (inte visningsnamnet), att "Tillåt personen att logga in" måste vara ikryssat och att lösenordet ska stå inom citattecken i `config.yml`.
- **NYTT – `frigate/config.yml`:** kommentarerna vid `mqtt:` och kamerans `path:` har samma varningar och exempel.

**Varför:** i testet var RTSP-användarnamnet en e-postadress (innehåller `@`) och lösenordet innehöll `?`. I en adress avslutar `@` användaruppgifterna och `?` inleder frågedelen, så ffmpeg tolkade adressen fel och svarade `Port missing in uri` var tionde sekund. Frigate startade och godkände konfigurationen, så felet syntes bara i loggen. MQTT-felet betyder att Mosquitto avvisade `mqtt.user`/`mqtt.password`.

**Ej testat än:** i loggen syntes inga Hailo-fel, men kameran gav ingen bild, så **Hailo-detektorn och skyltläsningen (LPR) är fortfarande otestade** i praktiken. Varningen `Did not detect hwaccel` är ofarlig tills vidare (se felsökningen).

---

## Innehåll

0. [Hur delarna hänger ihop](#0-hur-delarna-hänger-ihop)
1. [Förutsättningar](#1-förutsättningar)
2. [MQTT-broker](#2-mqtt-broker)
3. [Frigate-appen (tillägget)](#3-frigate-appen-tillägget)
4. [Klistra in konfigurationen](#4-klistra-in-konfigurationen)
5. [Hitta RTSP-adressen på en Imou-kamera](#5-hitta-rtsp-adressen-på-en-imou-kamera-och-slå-på-rtsp)
6. [Kontrollera i Frigates debug-vy](#6-kontrollera-i-frigates-debug-vy)
7. [Koppla Frigate till Home Assistant (HACS)](#7-koppla-frigate-till-home-assistant-hacs)
8. [Installera automationerna](#8-installera-automationerna)
9. [Testa inomhus först](#9-testa-inomhus-först)
10. [Kamerans placering för skyltläsning](#10-kamerans-placering-för-skyltläsning)
11. [Felsökning](#11-felsökning)

---

## 0. Hur delarna hänger ihop

```
Imou-kamera --RTSP--> Frigate (add-on)
                        |-- objektdetektering (bil, person) .......... på Hailo-8L
                        |-- skyltigenkänning (LPR) ................... på Raspberry Pi:ns CPU
                        '-- skickar resultat via MQTT ---> Mosquitto ---> Home Assistant
                                                                              |
                                                       automation ---> notis till mobilappen
```

**Viktigt att veta om var saker körs:**

| Uppgift | Körs på | Kommentar |
|---|---|---|
| Hitta bil/person i bilden | **Hailo-8L** | Snabbt (några ms per bild), avlastar processorn. |
| Hitta skylten och läsa texten (LPR) | **CPU** (Raspberry Pi 5) | Frigate låter LPR köra på CPU eller GPU. Hailo är varken, så LPR **kan inte** köras på Hailo. |

**Vad betyder det på en Raspberry Pi?** LPR-modellerna (en YOLOv9-skyltdetektor och PaddleOCR) är små och körs bara när Frigate följer en bil, så en lugn uppfart ger låg belastning. Men en Pi 5 har bara fyra kärnor: om du höjer detektions-fps eller upplösning, eller har många kamera­er, kan CPU:n bli flaskhalsen. Frigates dokumentation kräver minst 4 GB RAM **och en processor med AVX + AVX2** – det är x86-instruktioner som en Pi 5 (ARM) inte har. Frigate levererar en arm64-avbild och vi räknar med att det fungerar ändå, men **jag har inte hittat något dokumenterat fall av LPR på Pi 5, så det är obevisat.** Gör därför kontrollen i steg 4 (leta efter `Illegal instruction` i loggen) innan du monterar något utomhus. Följ sedan `Settings → System metrics → Enrichments` i Frigate: "Plate Recognition Speed" bör vara under cirka 100 ms.

**Varför det här upplägget:** Hailo gör det tunga jobbet (hitta objekt i varje bild, fem gånger i sekunden). LPR behöver bara köras för bilar, så CPU räcker.

---

## 1. Förutsättningar

Du behöver:

- Raspberry Pi 5 med **Raspberry Pi AI HAT+** (Hailo-8L) och **Home Assistant OS** (version 2025.5.3 eller nyare, enligt Hailos guide). Frigate-appen installerar Hailo-drivrutinens användarlager (HailoRT); själva drivrutinen ingår i HAOS.
- Pi:n bör ha **minst 4 GB RAM** och en bra strömförsörjning (den officiella 27 W-adaptern). Boota helst från SSD/NVMe i stället för SD-kort, eftersom Frigate skriver mycket. (Om Hailo sitter bakom en PCIe-switch, se felsökningen.)
- En **Imou-kamera 3 MP** på samma nätverk som Pi:n, helst med **fast IP-adress** (reservera adressen i routern). **Gör detta först, innan du bygger något annat:**
  1. Läs den **exakta modellbeteckningen på kamerans etikett** – jag har inte kunnat identifiera någon Imou-modell som heter "DCA3", så beteckningen kan vara fel eller en förkortning.
  2. Kontrollera att kameran är **nätansluten (230 V/PoE), inte batteridriven**: vissa batterimodeller håller inte en RTSP-ström igång.
  3. Kontrollera att modellen stöder **RTSP/ONVIF** och att strömmen **spelas upp i VLC** (se steg 5). Spelas den inte upp i VLC fungerar inget annat i guiden; byt i så fall kamera innan du går vidare.
  4. Om kameran låter dig välja: ställ in **H.264** och en måttlig bildfrekvens (t.ex. 10–15 fps). Frigate rekommenderar H.264, och Pi:n avkodar hela 3 MP-strömmen i mjukvara.
- En mobil med **Home Assistant Companion-appen** inloggad mot din Home Assistant.
- Grundläggande vana vid Home Assistant: lägga till appar (tillägg) och integrationer.
- Internet vid första uppstarten (laddar ner Hailo-modellen och LPR-modellerna från GitHub/Hailo). Därefter behöver bildanalysen inget internet. Notiser till mobilen går dock via Google/Apple, se rutan överst.

**Varför:** Hailo-chipet sitter på PCIe-bussen. Strömbrist eller en dålig förlängare är en vanlig orsak till konstiga fel som ser ut som mjukvaruproblem.

---

## 2. MQTT-broker

MQTT är "brevlådan" där Frigate lägger sina meddelanden ("en bil med skylt ABC123 sågs") och där Home Assistant hämtar dem.

1. **Inställningar → Appar → Appbutiken** (äldre: Tillägg → Tilläggsbutik) → sök efter **Mosquitto broker** → **Installera**.
2. På appens sida: slå på **Vakthund** (äldre: Watchdog; startar om appen om den kraschar) och **Starta**. Slå också på "Starta vid uppstart".
3. Skapa en användare som Frigate ska använda: **Inställningar → Personer → Användare** (visa avancerade inställningar i din profil om fliken saknas) → **Lägg till användare**. Namn t.ex. `frigate`, välj ett långt lösenord, markera **"Endast lokalt"** (äldre text: "Kan bara logga in lokalt"). Skriv ner lösenordet, det ska in i `config.yml` i steg 4.
   **NYTT:** användarnamnet är det **inloggningsnamn** du skriver i rutan "Användarnamn" (t.ex. `frigate`), inte det visningsnamn som står på personen. Se till att **"Tillåt personen att logga in"** är ikryssat, annars skapas ingen användare och MQTT svarar "Not authorized". Använd inte en e-postadress som användarnamn. Skriv lösenordet inom dubbla citattecken i `config.yml` (`password: "mitt-lösen"`), särskilt om det innehåller specialtecken.
4. **Inställningar → Enheter och tjänster**: MQTT dyker oftast upp som "Upptäckt". Klicka **Konfigurera** och godkänn standardvalet ("Använd den officiella Mosquitto-brokern"). Hittas den inte: **Lägg till integration → MQTT**.

**Varför:** En egen användare för Frigate gör att du kan byta lösenord eller spärra den utan att röra ditt personliga konto. Att inte öppna brokern mot internet är avsiktligt: allt ska vara lokalt.

---

## 3. Frigate-appen (tillägget)

1. **Inställningar → Appar → Appbutiken →** ⋮ (uppe till höger) **→ Kodförråd** (äldre: Tillägg → Tilläggsbutik → Databaser). Klistra in `https://github.com/blakeblackshear/frigate-hass-addons` och **Lägg till**.
2. Ladda om sidan. Om Frigate inte syns: **Verktyg** (äldre: Utvecklarverktyg) **→ Starta om → Kontrollera konfigurationen** och därefter **Starta om** Home Assistant.
3. Installera den vanliga appen **Frigate** (inte "Full Access"). Enligt appens egen konfiguration (`frigate/config.yaml` i frigate-hass-addons, 0.18.4) mappar den redan in `/dev/hailo0` och `/dev/hailo1` utan att kräva Full Access. Hailos egen guide använder dock Full Access; byt till **Frigate (Full Access)** bara om `/dev/hailo0` saknas i den vanliga appen (se felsökningen). Jag har inte kunnat testa detta på hårdvara.
4. På appens Info-flik: slå på **Vakthund**. Låt **Skyddsläge** (äldre: Protection mode) vara **på** för den vanliga appen; stäng bara av det om du måste byta till Full Access. **Starta ännu inte.**

**Varför:** Frigate ligger inte i standardbutiken, därför läggs kodförrådet till manuellt. Skyddsläget isolerar appar från hårdvara; ju färre rättigheter en app har, desto mindre skada kan den göra, så ta bara bort skyddet om det visar sig nödvändigt.

---

## 4. Klistra in konfigurationen

1. Starta appen och öppna **Frigate** (sidopanelen eller "Öppna webbgränssnitt"). Första gången kan Frigate visa en generell exempelkonfiguration.
2. Gå till **Settings → Configuration editor**.
3. Ersätt allt med innehållet i [`frigate/config.yml`](../frigate/config.yml) från det här arkivet.
4. Sök efter `TODO` och ändra:
   - `mqtt.user` / `mqtt.password` – användaren från steg 2.
   - kamerans `path:` – RTSP-adressen, se steg 5 (du kan vänta med detta och titta bara på MQTT-delen först).
   - `known_plates` – dina riktiga skyltar, **utan mellanslag** (t.ex. `ABC123`). Det är platshållare nu.
   - `format:` – regexen passar svenska skyltar (tre bokstäver + två siffror + en siffra eller bokstav). Bor du annorstädes, ta bort raden.
5. Klicka **Save & Restart**.
   **Kontroll direkt efter första starten (viktig):** titta i loggen. Står där `Illegal instruction` eller kraschar LPR direkt när en bil syns, fungerar inte skyltläsning på din Pi (se kapitel 0). Står där ett valideringsfel läggs Frigate i *säkert läge* utan kameror och MQTT; läs felet och rätta konfigurationen.
6. Första uppstarten kan ta flera minuter: Frigate hämtar Hailo-modellen (YOLOv6n) och LPR-modellerna. Titta i **Logs** i Frigate eller appens Logg-flik.

**Varför de viktigaste raderna ser ut som de gör:**

- `detectors: hailo8l` med `type: hailo8l` – typen heter alltid `hailo8l`, även för Hailo-8.
- `model: 640x640, yolo-generic` – matchar Hailos standardmodell YOLOv6n. Hailos guide använder 640, och det är modellens egen storlek. (Frigates exempel visar 320; ändra inte till det, bilderna skulle då skalas ned och detekteringen blir sämre.)
- `detect: 1280x720, fps 5` – det är den här bilden som LPR läser skyltar ur. Se kapitel 10 om skyltarna blir för små.
- `objects.track: car, person` – `car` för skyltar, `person` så att du kan testa inomhus. Lägg **inte** till `license_plate` här: den fria COCO-modellen har ingen sådan klass, Frigate använder en egen skyltdetektor.
- `lpr.device: CPU` – se kapitel 0.
- `replace_rules` tar bort mellanslag och bindestreck ur det OCR-läsningen ger ("ABC 123" → "ABC123") innan formatkontroll och matchning, så skriv skyltarna i `known_plates` utan mellanslag.
- `record.enabled: false` – ingen inspelning. `snapshots.enabled: true` – bilden i notisen kommer från en snapshot.
- `match_distance: 1` – en felläst bokstav tolereras när en skylt jämförs mot dina kända.

**Vad du inte kan verifiera härifrån:** konfigurationen är YAML-validerad och alla LPR-nycklar är kontrollerade mot Frigate v0.18.4:s källkod, men den är inte körd mot riktig hårdvara. Räkna med att behöva justera detta i praktiken.

---

## 5. Hitta RTSP-adressen på en Imou-kamera och slå på RTSP

**Varför:** Frigate hämtar videon via RTSP, ett standardprotokoll för nätverkskameror. Imou-kameror är gjorda för molnappen och har ofta RTSP avstängt från start.

> **Osäkerhet:** jag har inte kunnat verifiera exakta menyer och sökvägar för just modellen DCA3. Imou-kameror använder normalt samma sökvägsformat som Dahua (se nedan), men menynamnen skiljer mellan appversioner. Hitta du inte alternativet: kolla kamerans manual eller Imous support.

1. Parkoppla kameran i appen **Imou Life** och ge den en fast IP i routern (DHCP-reservation). Notera IP-adressen (finns också under enhetens inställningar → Enhetsinformation).
2. Slå på RTSP/ONVIF i appen. Det brukar finnas under enhetens **Inställningar** (kugghjulet) – leta efter något som heter *ONVIF*, *RTSP*, *Lokal åtkomst* eller *Avancerade inställningar*. Slå på det. Ibland kräver appen att du sätter ett **särskilt lösenord** för RTSP/ONVIF.
3. **NYTT:** kamerans RTSP-inloggning är användarnamnet **`admin`** och **enhetens lösenord/"säkerhetskod"** (ofta ett kort lösenord på klistermärket under kameran, eller det du valde vid parkopplingen) eller det RTSP-lösenord du satte i steg 2. Använd **inte** e-postadressen och lösenordet till ditt Imou-molnkonto: e-postadressen innehåller `@` och bryter adressen (se felsökningen, `Port missing in uri`).
4. Adressen har formen:

   ```
   rtsp://admin:LÖSENORD@KAMERANS_IP:554/cam/realmonitor?channel=1&subtype=0
   ```

   `subtype=0` är huvudströmmen (hög upplösning, 3 MP) och `subtype=1` är subströmmen (låg upplösning).
5. **Testa adressen innan du klistrar in den i Frigate.** Öppna den i VLC (Media → Öppna nätverksström) på en dator på samma nätverk. Syns bilden fungerar adressen.
6. Klistra in den i `config.yml` under `path:`. **NYTT:** innehåller användarnamn eller lösenord specialtecken måste varje sådant tecken **URL-kodas**, annars tolkas adressen fel. Vanligaste: `?` → `%3F`, `@` → `%40`, `#` → `%23`, `:` → `%3A`, `/` → `%2F`, `%` → `%25`, `&` → `%26`, `+` → `%2B`, `=` → `%3D`, mellanslag → `%20`. Det enklaste är ett lösenord med bara bokstäver och siffror.

   **Räkneexempel (påhittade värden):** användare `admin`, lösenord `Ab?c@1` blir `Ab%3Fc%401`, alltså

   ```
   rtsp://admin:Ab%3Fc%401@192.0.2.10:554/cam/realmonitor?channel=1&subtype=0
   ```

   Låt kommandot koda åt dig (kör det i en terminal på din egen dator; byt `LÖSENORD`). Använd **inte** en webbläsarkonsol eller en onlinetjänst för riktiga lösenord:

   ```
   python3 -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1],safe=''))" 'LÖSENORD'
   ```

   Kodas bara lösenordet ska `?channel=1&subtype=0` i slutet **inte** kodas; det är adressens riktiga frågedel.

   **Testa den kodade adressen i VLC (punkt 5) innan du sparar i Frigate.** Byt lösenordet i kameran om det någon gång har klistrats in i en chatt, ett forum eller en logg som delats.

   **Säkrare: lägg inte lösenordet i klartext i `config.yml`.** Frigate kan ersätta `{FRIGATE_RTSP_PASSWORD}` med en miljövariabel som börjar på `FRIGATE_` (verifierat i Frigates dokumentation för 0.16; jag kunde inte öppna 0.18-sidan). Värdet i miljövariabeln ska fortfarande vara URL-kodat. **Ej verifierat:** hur man sätter miljövariabler i Home Assistant-appen, och om Frigate 0.18 har en separat hemlighetsfil; jag hittade inget om det, så gissa inte utan läs appens dokumentation.

**Varför huvudströmmen:** skyltläsning behöver pixlar. Subströmmen är oftast för liten för att skylten ska bli läsbar (kapitel 10). Kostnaden är mer CPU för avkodning; en kamera klarar Pi 5 bra.

**Stäng kamerans internetåtkomst.** Imou-kameror är molnkameror och pratar med Imous servrar. När RTSP fungerar: blockera kamerans IP från internet i routern (brandvägg/"barnlås"-regel för enheten), och testa att Frigate fortfarande får bild. Då stannar bilden i ditt lokala nät. (Appen Imou Life slutar då fungera utanför hemmet, och vissa kameror beter sig oväntat utan molnet; testa.)

Tips: många Imou-kameror tillåter bara ett fåtal samtidiga RTSP-anslutningar. Öppna därför inte VLC samtidigt som du felsöker Frigate om du får avbrott.

---

## 6. Kontrollera i Frigates debug-vy

1. I Frigate: välj kameran (`camera1`) i **Live**. Syns bilden är RTSP-delen klar.
2. Öppna kamerans inställningar i live-vyn och välj **Debug** (eller **Settings → Debug**). Slå på **Bounding boxes** (och gärna **Timestamp** och **Zones**).
3. Gå framför kameran. Du ska se en ruta runt dig med texten `person` och en procentsiffra. Det betyder att Hailo-detektorn fungerar.
4. Kontrollera **Settings → System metrics**:
   - **Detectors**: `hailo8l` visar inferenshastighet (ms) och CPU/minne. Några ms till runt 20 ms är normalt.
   - **Cameras**: `Detection FPS` nära 5. Visar den 0 får kameran ingen bild eller så detekteras ingenting.
   - **Enrichments**: här syns LPR-tiden när en bil har sett.

**Varför:** Debug-vyn visar exakt vad Frigate "tänker". Felsök alltid här först: om rutorna inte syns hjälper det inte att leta i Home Assistant.

---

## 7. Koppla Frigate till Home Assistant (HACS)

Integrationen ger bland annat bildadressen som notisen använder (`/api/frigate/notifications/<id>/snapshot.jpg`), så att Frigate inte behöver nås utifrån.

1. Installera **HACS** om du inte har det (se hacs.xyz; det kräver ett GitHub-konto).
2. **HACS** → sök **Frigate** → **Ladda ner**. Starta om Home Assistant.
3. **Inställningar → Enheter och tjänster → Lägg till integration → Frigate**.
4. Ange URL:
   - Vanliga Frigate-appen: `http://ccab4aaf-frigate:5000`
   - Frigate (Full Access), om du valt den: `http://ccab4aaf-frigate-fa:5000`

   (Adresserna är de som Frigates dokumentation anger för appen.)
5. Efter lyckad koppling skapas en enhet per kamera med bland annat `camera.camera1`, rörelse- och objektsensorer.

**Varför:** MQTT-integrationen ger Home Assistant meddelandena, Frigate-integrationen ger kameror, sensorer och framför allt notisbilderna via Home Assistant, så att Frigate inte behöver nås utifrån. Observera att bilderna kan öppnas av **vem som helst som har länken** (inloggning krävs inte). Länken innehåller ett svårgissat händelse-id, men behandla den som känslig; Frigate-integrationen har ett alternativ för att låta notisbilder gå ut efter en tid (t.ex. 3600 sekunder). Båda integrationerna behövs.

---

## 8. Installera automationerna

1. **Hjälpare.** Skapa två textfält under **Inställningar → Enheter och tjänster → Hjälpare → Skapa hjälpare → Text**:
   - `Frigate last plate event` (blir `input_text.frigate_last_plate_event`)
   - `Frigate last plate` (blir `input_text.frigate_last_plate`)

   Sätt maxlängd till 255. (Alternativ i YAML finns i [`homeassistant/helpers.yaml`](../homeassistant/helpers.yaml).)
2. **Hitta din notistjänst.** **Verktyg → Åtgärder** (äldre: Utvecklarverktyg), sök på `notify.mobile_app_`. Din telefon heter något i stil med `notify.mobile_app_pixel_8`.
3. Öppna [`homeassistant/paste/plate-notify.yaml`](../homeassistant/paste/plate-notify.yaml) och [`homeassistant/paste/person-test.yaml`](../homeassistant/paste/person-test.yaml). Ersätt `notify.mobile_app_TODO_PHONE` i **båda** med din tjänst.
4. **Inställningar → Automatiseringar och scener → Skapa automatisering → Skapa ny automatisering → ⋮ → Redigera i YAML** (äldre: Automationer, Skapa automation). Ta bort allt som står där, klistra in **hela** innehållet i `plate-notify.yaml` och **Spara**. Gör om med `person-test.yaml` som en andra automatisering. Filerna i `paste/` är redan färdiga enskilda automatiseringar: du behöver inte ta bort eller flytta några tecken. (Samma två finns som lista i `homeassistant/automations.yaml` för den som redigerar den filen för hand.)
5. Kontrollera under **Inställningar → System → Lagningar** (äldre: Reparationer) och i loggen att inget fel kommer.

**Så undviks dubbla notiser (varför):** (Listor behövs eftersom två bilar kan läsas samtidigt; med bara ett värde per fält skulle de skriva över varandra och ge en notis per meddelande.) Frigate skickar ett LPR-meddelande **varje gång** den förbättrar läsningen, så en enda bil kan ge flera meddelanden med samma händelse-id. Automationen:

1. kommer ihåg de **8 senast** notifierade händelse-id:na i ett `input_text` (som en lista åtskild med `|`) och ignorerar upprepningar av samma id,
2. har en **cooldown** på 5 minuter för samma skylt (om bilen åker förbi igen), lagrad som `SKYLT@tid` i det andra fältet,
3. sätter notisens `tag` till händelse-id så att telefonen ersätter i stället för att stapla notiser.

Avvägning: du får den *första* tillräckligt säkra läsningen. Rättar Frigate ett tecken senare får du ingen ny notis. Vill du ha färre fellägen: höj `recognition_threshold` i Frigate.

**Personnotisen** (andra automationen) skickas när Frigate avslutar en `person`-händelse, alltså en gång per person, och används för inomhustestet. Stäng av eller ta bort den när testet är klart.

---

## 9. Testa inomhus först

Gör testet i den här ordningen så att du vet var ett fel sitter:

1. **Bild i Frigate** (steg 6) – person syns med ruta i debug-vyn.
2. **MQTT-flödet.** I Home Assistant: **Inställningar → Enheter och tjänster → MQTT → Konfigurera → Lyssna på ett ämne**: skriv `frigate/#` och **Börja lyssna**. Gå framför kameran: meddelanden på `frigate/events` ska komma. Fungerar det inte, är felet mellan Frigate och brokern (användare/lösenord, steg 2).
3. **Personnotisen.** Gå framför kameran, vänta ett par sekunder efter att du lämnat bilden (notisen skickas när händelsen *avslutats*). Du ska få en notis med bild. Får du ingen notis: kontrollera att `notify.`-namnet stämmer (Verktyg → Åtgärder → testskicka manuellt).
4. **Skyltläsning utan bil.** Håll upp en utskriven skylt (eller en skärm med en bild på en bil med skylt) framför kameran. Frigate behöver *se en bil* först, så en bild på en hel bil fungerar bäst. Lägg på `debug_save_plates: true` och logg-nivå `debug` för LPR (se kommentarerna i `config.yml`) och titta på vad Frigate läser. Skyltar på skärmar läses ofta dåligt (moiré, reflexer); en matt utskrift i rimlig storlek fungerar bättre. **Rör bilden långsamt** framför kameran: en bild som aldrig rör sig räknas efter ca 10 sekunder (50 bilder vid 5 fps) som stillastående, och då läser Frigate bara i ca 5 sekunder till. Håll den alltså stilla i 15 sekunder och försök igen om inget läses.
5. **Riktig bil.** När det fungerar: prova med en riktig bil på dagtid, sedan i skymning/mörker.
6. **Känd skylt.** Lägg din skylt i `known_plates` och kontrollera att notisen säger "Känd bil: ...".

**Varför:** att testa lager för lager (bild → MQTT → notis → skylt) gör att du vet exakt var ett fel sitter, och personer är lättare att testa inomhus än bilar och skyltar.

Kom ihåg att slå av `debug_save_plates` när du är klar (Frigate rensar inte bilderna själv; de ligger i `/media/frigate/clips/lpr`).

---

## 10. Kamerans placering för skyltläsning

Skyltläsning är mycket mer beroende av **bild** än av programvara. Frigates egen dokumentation säger det rakt ut: kan du själv inte läsa skylten i bilden kan Frigate det inte heller.

**Vinkel.**
- Sikta så rakt framifrån (eller bakifrån) som möjligt. Idealt är kameran inom cirka **15–30° horisontell vinkel** mot bilens färdriktning och inte högt monterad (undvik mer än ungefär 20–30° nedåtvinkel).
- Montera där bilen **kör mot eller från** kameran och går långsamt (infart, vid porten), inte tvärs över bilden. En bil som passerar i sidled ger oskarpa, sneda skyltar.
- Kameran måste också se *bilen* (Frigate hittar skylten först efter att en bil detekterats).

**Storlek på skylten i bilden.**
- Tumregel: skylten bör vara **minst ca 100–150 pixlar bred** i den bild Frigate analyserar (detect-strömmen), helst mer. Med `min_area: 1500` i konfigurationen försöker Frigate läsa skyltar från ungefär 84×18 px (en svensk skylt är ca 52×11 cm) och uppåt, men läsbarheten blir först bra när bredden närmar sig ~150 px. (Det är min tumregel, inte ett värde ur Frigates dokumentation.)
- Räkneexempel: en svensk skylt är ~52 cm bred. På 1280 px bildbredd ger ett synfält på ~5 m ungefär 130 px per skylt. Alltså: kameran får inte täcka för stor yta vid skylten.
- Om skyltarna är för små: flytta kameran närmare, smalna synfältet (zoom), och/eller höj `detect.width/height` i `config.yml` till kamerans fulla upplösning (3 MP är oftast 2304×1296; kontrollera i Frigate). Det ger fler pixlar men kostar CPU.

**3 MP-gränser.** 3 MP är **inte** en dedikerad skyltkamera. Med brett synfält blir skyltar bara några tiotals pixlar breda och går inte att läsa. Räkna med att den läser bra på kort håll (några meter, smalt synfält) men inte över en bred gård. För större avstånd behövs en kamera med optisk zoom och Frigates "dedikerade LPR-kamera"-läge (`type: lpr`), men det är en annan uppsättning och ingår inte här.

**Rörelseoskärpa och slutartid.** En bil som rör sig snabbt ger suddiga skyltar om slutartiden är lång. Kamerans automatiska exponering väljer ofta en lång slutartid i dåligt ljus. Om appen låter dig: ställ in **kort slutartid** (t.ex. 1/500 s eller kortare) och acceptera lite mer brus. Sänk hastigheten där bilen passerar, om du kan.

**Ljus och natt.**
- God belysning på skylten (utan att blända): en lampa vid infarten hjälper mycket. Skyltar är retroreflekterande.
- **Nattläge med IR:** skyltar reflekterar IR-ljus kraftigt och blir ofta *överexponerade* (vita fläckar där tecknen försvinner). Testa att stänga av eller sänka IR-styrkan och i stället lysa upp med vitt ljus, eller vinkla kameran så att IR inte studsar rakt tillbaka.
- Undvik motljus (lågt solljus rakt mot kameran) och starka strålkastare.
- Frigates dokumentation: nattprestanda beror på kameran; testa i mörker innan du litar på resultatet.

**Frame rate och Hailo.** Detektering körs i 5 fps. En bil som kör 30 km/h rör sig ~8 m/s, så den syns bara i några få bilder i ett smalt synfält. Det är ett skäl att placera kameran där bilen går långsamt eller stannar (t.ex. vid en port).

**Annat.**
- Dölj kamerans egen tid/datum-text i appen eller maska den i Frigate; annars kan den läsas som en skylt.
- Montera stabilt (vibrationer ger oskärpa) och regnskydd över linsen (vattendroppar förstör bilden).
- **Integritet och lag:** att filma enbart din egen bostad och tomt omfattas normalt av undantaget för privatpersoner. Fångar kameran även gata, grannens tomt eller allmän plats gäller dataskyddsreglerna (GDPR), och **registreringsnummer på bilar** är personuppgifter – IMY nämner det som exempel och skriver att sådan bevakning sällan är tillåten för privatpersoner ([IMY: regler för dig som kamerabevakar](https://www.imy.se/privatperson/kamerabevakning/regler-for-dig-som-kamerabevakar/)). Rikta därför kameran, eller maskera i Frigate, så att bara din egen tomt syns. Detta är ingen juridisk rådgivning.

---

## 11. Felsökning

**Hailo: "Can't find hailort driver class" / `HAILO_DRIVER_NOT_INSTALLED` i Frigates logg.**
Drivrutinen för Hailo finns i HAOS (kärnmodulen), HailoRT följer med Frigate. Kontrollera i HAOS terminal (kräver skärm + tangentbord på Pi:n, eller SSH-appen med avancerat läge). Börja med `dmesg` och `lsmod`; `lspci` finns inte alltid i SSH-appen:

```
dmesg | grep -i hailo       # drivrutinsloggen
lsmod | grep hailo_pci      # är drivrutinen laddad?
lspci | grep -i hailo       # finns enheten på PCIe-bussen? (kommandot kan saknas)
```

- Allt tomt: enheten syns inte. Kontrollera att HAT:en sitter ordentligt, att PCIe-kabeln är hel, att PCIe är aktiverat och att HAOS är en aktuell version (Hailos guide kräver Home Assistant 2025.5.3 eller nyare, och i community-tråden används HAOS 17).
- `/dev/hailo0` saknas inuti appen: byt från den vanliga Frigate-appen till **Frigate (Full Access)** och stäng av **Skyddsläge** (uppdatera integrations-URL:en i steg 7 till `-fa`-adressen). Det är så Hailos egen guide gör.

**Hailo-fel efter uppdatering – gör en strömcykel.** Efter att HAOS eller drivrutinen uppdaterats kan Hailo-chipet behöva ladda om sin firmware, och det sker först vid strömavbrott. **Starta inte bara om Home Assistant:** stäng av Pi:n, dra ur strömmen i ~10 sekunder och starta igen. Detta står även i Hailos guide.

**`Failed to enable MSI -28` / `probe with driver hailo failed with error -28` (PCIe-switch).** Gäller bara om Hailo sitter bakom en PCIe-switch (t.ex. vissa kombinationer av HAT och NVMe med ASM2806), inte en vanlig AI HAT+. Pi 5:s PCIe-styrenhet har då för få MSI-avbrott. En Hailo-ingenjör föreslog `pci=nomsi` i kärnans kommandorad, men **det hjälpte inte** för användaren i [Hailo-tråden](https://community.hailo.ai/t/hailo-homeassistant-frigate/18285) (felet blev i stället -22), så gör inte det. Det som enligt **den användarens rapport** (inlägg 13 i tråden) fungerade var att lägga till följande tre rader i `config.txt` på Pi:ns bootpartition:

```
dtparam=pciex1
dtparam=pciex1_gen=3
dtoverlay=pciex1-compat-pi5,no-mip,mmio-hi
```

Detta är en enskild användares erfarenhet, inte officiell Hailo- eller Home Assistant-dokumentation, och jag har inte kunnat testa det. Säkerhetskopiera filen först (ta ut SD-kortet/SSD:n och redigera `config.txt` på en dator) och ändra bara om du faktiskt ser felet.

**Detektionen blir konstig / fel modell.** Låt `model.width`/`model.height` stå på 640: Frigate skalar själv varje bild till modellens storlek, så en felaktig siffra ger inget tydligt fel utan bara sämre detektion. Är modellfilen trasig: stoppa appen, ta bort `.hef`-filen i `model_cache/` i appens konfigurationsmapp och starta om (den laddas ner igen).

**Ingen bild / RTSP-fel (`Connection refused`, `401 Unauthorized`, timeout).**
- Testa adressen i VLC (steg 5).
- 401: fel användare/lösenord (kamerans `admin` + enhetslösenord), eller specialtecken (t.ex. `?` och `@`) som inte är URL-kodade.
- Connection refused/timeout: RTSP är inte påslaget i appen, fel IP eller port 554 blockerad.
- Avbrott: för många samtidiga anslutningar mot kameran.

**`ffmpeg.camera1.detect ERROR : [tcp @ ...] Port missing in uri` följt av `rtsp://...: Invalid argument` (upprepas var tionde sekund). NYTT**
Orsak: adressen innehåller tecken som har särskild betydelse i en URL. `@` avslutar användaruppgifterna (ett e-postadress som användarnamn innehåller ett) och `?` inleder frågedelen, så ffmpeg hittar inget portnummer. Åtgärd:
1. Använd kamerans egen inloggning: användare `admin` och enhetens lösenord/säkerhetskod från Imou Life, **inte** molnkontots e-post och lösenord.
2. URL-koda varje specialtecken i användarnamn och lösenord (`?` → `%3F`, `@` → `%40`, `#` → `%23`, `:` → `%3A`, `/` → `%2F`, `%` → `%25`, `&` → `%26`, `+` → `%2B`, `=` → `%3D`, mellanslag → `%20`). Exempel och kommando i steg 5, punkt 6.
3. Testa adressen i VLC först.
4. Har lösenordet visats i en delad logg eller chatt: byt det i kameran.

**`frigate.comms.mqtt ERROR : Unable to connect to MQTT server: MQTT Not authorized`. NYTT**
Mosquitto har avvisat `mqtt.user`/`mqtt.password` i `config.yml`. Vanliga orsaker: fel användare eller lösenord; visningsnamnet används i stället för inloggningsnamnet; personen skapades utan "Tillåt personen att logga in" så ingen användare finns; en e-postadress används som användarnamn; ett lösenord med specialtecken står utan citattecken i YAML (skriv `password: "..."`); Mosquitto-appen är inte startad. Kontrollera i ordning:
1. Inställningar → Personer → Användare: finns användaren, och vilket är **inloggningsnamnet**?
2. Stämmer `mqtt.user` och `mqtt.password` exakt, med lösenordet inom dubbla citattecken?
3. Är Mosquitto broker-appen startad (Inställningar → Appar)?
4. Starta om Mosquitto-appen och därefter Frigate, särskilt om du nyss ändrat eller skapat användaren.

**`Did not detect hwaccel` (WARNING). NYTT**
Frigate hittade ingen hårdvaruavkodning för video och avkodar i mjukvara. Det är ofarligt för en kamera och behöver inte åtgärdas nu. Hailo-fel och LPR har inte kunnat bedömas ännu, eftersom kameran inte gav någon bild; de är otestade.

**Frigate fungerar men inga MQTT-meddelanden.** Kontrollera `mqtt:`-blocket (användare, lösenord, `host: core-mosquitto`). I loggen står `Unable to connect to MQTT` om det är fel. Använd "Lyssna på ett ämne" (`frigate/#`) i HA.

**Ingen skylt läses.**
1. Detekteras bilen i debug-vyn med `car`? Annars kör LPR aldrig. Sänk `objects.filters.car.min_area`/`threshold` eller flytta kameran.
2. Slå på `lpr.debug_save_plates: true` och se bilderna i `/media/frigate/clips/lpr` – kan *du* läsa dem?
3. Slå på LPR-debuglogg (kommentar i `config.yml`) och läs vad Frigate tycker.
4. Sänk `recognition_threshold` från 0,9 till t.ex. 0,8 om läsningen är rätt men låg säkerhet. Sänk `min_area` om skylten är liten. Prova `enhancement: 3` bara om du själv kan läsa skylten.
5. Tar plattformen lång tid (System metrics → Enrichments, "Plate Recognition Speed" över ~100 ms)? Sänk detect-upplösning eller fps.
6. `format`-regexen och `min_plate_length` kan filtrera bort riktiga läsningar (utländska skyltar, svenska personliga skyltar med 2–7 tecken) **utan att något meddelas**. Ta bort raderna tillfälligt.

**Notisen kommer inte / saknar bild.**
- Fungerar `notify.mobile_app_...` när du testar manuellt i Verktyg → Åtgärder?
- Bilden hämtas via Home Assistant (`/api/frigate/notifications/...`); kontrollera att Frigate-integrationen är ansluten (steg 7). För bild utanför hemmanätet måste mobilappen kunna nå din Home Assistant (Nabu Casa eller egen VPN); då Frigate förblir stängt utåt.
- Dubbla notiser: kontrollera att hjälparna finns och att automationens `mode`/villkor inte ändrats.

**Frigate lägger upp en stor CPU-last.** Sänk `detect.fps`, minska detect-upplösningen, eller stäng av LPR när du inte behöver den.

