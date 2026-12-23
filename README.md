# Frigate + Hailo-8L + Home Assistant: registreringsskyltar till mobilen

Klara konfigurationer och en guide (på svenska) för att läsa registreringsskyltar lokalt med Frigate (Raspberry Pi 5 + Hailo-8L, Home Assistant OS) och få skylten som notis i Home Assistant-appen. Bildanalysen körs lokalt och inspelning är avstängd, men **push-notisen går via Googles/Apples pushtjänst** (se guiden för Local Push) och Imou-kameran är en molnkamera vars internetåtkomst bör blockeras i routern. Målversion: **Frigate 0.18** (kontrollerad mot v0.18.4; 0.17 fungerar, 0.16 inte utan ändring).

Inget här kan tillämpas från den här maskinen; du klistrar in filerna för hand.

## Filer

| Fil | Vad |
|---|---|
| [`docs/guide-sv.md`](docs/guide-sv.md) | Steg-för-steg-guide (svenska) med "Varför" per steg, kameraplacering och felsökning |
| [`frigate/config.yml`](frigate/config.yml) | Komplett Frigate-konfiguration (Hailo-8L, MQTT, en Imou-kamera, bil + person, LPR, snapshots) – ändra alla `TODO` |
| [`homeassistant/helpers.yaml`](homeassistant/helpers.yaml) | Två textfält (`input_text`) som används för att undvika dubbla notiser |
| [`homeassistant/paste/plate-notify.yaml`](homeassistant/paste/plate-notify.yaml), [`person-test.yaml`](homeassistant/paste/person-test.yaml) | Färdiga enskilda automatiseringar att klistra in i Home Assistants YAML-redigerare |
| [`homeassistant/automations.yaml`](homeassistant/automations.yaml) | Samma två som en lista (för den som redigerar `automations.yaml` för hand) |

## Ordning

1. Läs `docs/guide-sv.md` kapitel 0–1 (förutsättningar, vad som körs var: objektdetektering på Hailo, **skyltläsning på CPU**).
2. Installera MQTT-brokern (guide steg 2) och Frigate-tillägget (steg 3).
3. Klistra in `frigate/config.yml`, fyll i `TODO` (steg 4–5), kontrollera i debug-vyn (steg 6).
4. Koppla Frigate-integrationen via HACS (steg 7).
5. Skapa hjälparna (`homeassistant/helpers.yaml`) och klistra in filerna i `homeassistant/paste/` (steg 8).
6. Testa inomhus med personnotisen innan du provar bilar (steg 9).
7. Läs kapitel 10 (kameraplacering) innan du monterar kameran.

## Validering och vad som inte är verifierat

- YAML-filerna är syntaxkontrollerade med en YAML-parser, `paste/`-filerna är identiska med listan i `automations.yaml`, och Jinja-mallarna är syntaxkontrollerade. Dedupliceringslogiken (två bilar samtidigt, 30 bilar, samma skylt igen efter 60 s/460 s) är provkörd i en egen Jinja-simulering, **inte** i Home Assistant.
- LPR-nycklarna i `frigate/config.yml` är kontrollerade mot Frigates dokumentation och källkod (v0.18.4).
- **Ej testat** mot riktig hårdvara, Home Assistant eller en Imou DCA3. RTSP-menyer och sökväg för DCA3 är osäkra (se guiden, steg 5). PCIe-lösningen med `config.txt` (en användares rapport från Hailo-tråden) är inte testad. Det är oklart om LPR fungerar på en Pi 5 (Frigates dokumentation kräver AVX/AVX2, som är x86). Vad "DCA3" är för kamera är inte identifierat. Att trycka på notisen öppnar bilden är inte verifierat på en telefon. Ej heller är den vanliga Frigate-appen (utan Full Access) bekräftad för Hailo på riktig hårdvara.
