# CITY THEFT 🌴🚔

Ein GTA-inspiriertes 3D-Open-World-Spiel im Browser (Three.js) – gesetzt in **Palm City**, einer Miami-artigen Stadt am Meer mit Hochhäusern, Strand, Flughafen und realistischen Straßen.

## Spielen
Einfach `index.html` in einem modernen Browser öffnen – alles (inkl. Three.js) steckt in dieser einen Datei, kein Internet nötig. Am besten Chrome/Edge/Firefox Desktop.

## Steuerung
| Taste | Funktion |
|---|---|
| **WASD** | Gehen, Auto/Boot/Flugzeug fahren |
| **F** | Schlagen / Ein- & Aussteigen |
| **Linksklick** | Schießen (Waffe gezogen) |
| **Rechtsklick** | Zielen (Zoom) |
| **Tab** | Inventar: Waffe in Hand oder auf den Rücken |
| **T** | Waffe raus holen / verstecken |
| **M** | Karte (alle Juweliere, Banken, Tankstellen, Kleiderläden, Friseure, Waffenladen, Werkstatt, Flughafen …) |
| **E** | Ausrauben (halten), Kamera-Videos löschen (halten), Gepäckraum am Auto, Penthouse |

- **Start-Ausrüstung:** Du beginnst mit einer **PM-9** (24 Schuss) und deinen Fäusten – mehr nicht.
- **Ausrauben:** Nähe eines Ladens zeigt **Schwierigkeit (⭐–⭐⭐⭐)** und die **ungefähre Beute**: Tankstelle/Kleiderladen/Frisör/Werkstatt = leicht, Juwelier/Waffenladen = mittel, Bank = schwer (aber am meisten Geld).
| **R** | Laden-Menü: Waffenladen, Kleiderladen, Autowerkstatt |
| **H** | Handy mit Bank-App & Taxi-App |
| **Shift** | Sprinten |
| **Maus** | Umsehen |

## Systeme
- **🏝️ Insel-Stadt:** Palm City ist eine **Insel** – rundum echtes Wasser! Du kannst schwimmen (außerhalb der Insel, langsamer), mit dem **Boot** um die ganze Insel fahren und am Steg anlegen. Die Karte (M) zeigt die Insel-Form.
- **Sterne (max. 5):** Jede beobachtete Straftat erhöht den Fahndungslevel. 5 Sterne gibt es erst nach ca. **15 Morden** – schnell erreichbar sind maximal 3.
- **Rote Sterne (Spuren, die die Polizei kennt):**
  - 🔫 **Waffen-Stern** – du wurdest mit gezogener Waffe gesehen → mit **T** verstecken
  - 📷 **Kamera-Stern** – Kamera-Videos nicht gelöscht → Klamotten wechseln
  - 👕 **Outfit-Stern** – Zeugen kennen dein Aussehen → Kleidung wechseln
  - 🚗 **Auto-Stern** – dein Fahrzeug ist bekannt → lackieren oder verkaufen (Werkstatt)
- **Kamera-Videos:** Nach jedem Überfall läuft ein Timer. Erreiche die Kamera im Laden und drücke **E**, um die Videos zu löschen – sonst wird dein Aussehen hochgeladen und die Polizei kommt.
- **Überfälle (realistisch):**
  - **Kasse überfallen:** Zieh die Waffe (**T**) und halte sie auf den **Kassierer** – nach kurzem gibt er das Kassengeld raus ($400–1500, je nach Laden).
  - **Restaurant:** Neue Läden (🍪 R auf der Karte) mit Kasse ($500–800).
  - **Juwelier:** Schlag die **Vitrinen mit F** auf (1–2× schlagen) → 💎 Schmuck. Hinten steht ein **Tresor**: **E** halten = knacken, **J** = sprengen (laut!). Schmuck ist Geld wert, aber du musst ihn erst **beim Dealer verkaufen**.
  - **Bank:** Hinten liegt der **Tresor** – **E** halten = knacken (dauert) oder **J** = sprengen (Alarm-Gefahr). Ocean Bank: **$50.000–100.000**, Downtown Bank: **$15.000–20.000**.
  - **Waffenladen & Werkstatt:** Nicht ausraubbar – nur zum Kaufen.
- **💵 Dealer (D auf der Karte):** Verkauft deinen 💎 Schmuck – pro Stück $300–900. Bei Busted wird der Schmuck beschlagnahmt!
- **🏎️ Dein Auto:** Ein goldener Sportwagen steht immer am Penthouse. Nach Wasted/Busted kommt er dorthin zurück (oder wird neu angeschafft, falls du ihn verkauft hast).
- **⛽ Tankstellen:** Jetzt 4 Stück auf der Karte (T).
- **🏙️ Gebäude-Vielfalt:** Runde Türme, Glas-Hochhäuser, Treppen-Türme, L-Formen, **Podest-Türme** (breiter Sockel + schmaler Turm), **Zwillingstürme mit Skybridge**, Gesimsbänder, Balkone mit Geländer, Wassertanks, Landeplätze (H) auf den höchsten Türmen. Manche Läden haben ein **wirklich begehbares 2. Stockwerk** (Außentreppe hochlaufen!): kleine **BANK über dem Frisör** (Tresor drinnen, **$6.000–12.000**, knacken mit E oder sprengen mit J), Büro über Miami Threads, Apartment über dem Sunset Grill. Die Polizei kann dir oben nicht folgen – aber sie kann schießen!
- **🚦 Straßendetails:** Straßenlaternen, Ampeln an Kreuzungen, Zebrastreifen.
- **🏖️ Strand & Marina:** Sonnenschirme, Handtücher am Strand, Yachten am Steg.
- **Polizei (Eskalation):** Sie verfolgt dich zuerst – geschossen wird erst, wenn du selbst zielt, schießt oder einem Polizisten wehtust. **Ab 2 Sternen schießen sie, sobald du eine Waffe gezogen hast, und ab 3 Sternen sogar aus der Distanz, egal ob du bewaffnet bist.** Ansonsten wird **getasert** (du bist kurz gelähmt und wirst verhaftet). Busted bei Berührung mit 1 Stern. Wasted → Penthouse, Busted → Polizeiwache (je mit Geldverlust).
- **🙈 Entkommen:** Versteck dich! Wenn dich **30 Sekunden lang kein Polizist sieht**, geben sie auf und alle Sterne verschwinden (Countdown wird im HUD angezeigt). Jedes neue Verbrechen setzt den Timer zurück.
- **Einkaufen:** Vor Waffenladen/Kleiderladen/Werkstatt/Dealer zeigt das HUD einen **R-Hinweis** – du kannst das Menü auch direkt aus dem Auto mit **R** öffnen (Werkstatt-Verkauf sogar im Sitz).
- **Waffen-Regeln:** Max. **2 Waffen am Körper** – eine in der Hand, eine unauffällig **auf dem Rücken** (gilt nicht als gezogen). Alles andere gehört in den **Kofferraum** oder in den **Waffenschrank im Penthouse**. Das **Tab-Inventar** zeigt alles: Waffen in Hand/Rücken **und** den Waffenschrank – Schrank-Waffen holst du am Penthouse mit **E** ab.
- **🔫 Waffen im Waffenladen (R):** Baseballschläger $150 · Messer $250 · PM-9-Munition +45 $50 · Gewehr $800 · MP5 $1.100 · Schrotflinte $1.400 · Desert Eagle $1.800 · Scharfschützengewehr $2.500 (Sniper zoomt stark!) · **Minigun $7.500**. **Jede Waffe schießt jetzt** – und bei gedrückter Maustaste feuern MP5, Gewehr & Minigun automatisch weiter (Dauerfeuer)!
- **💵 Einfacher Geld verdienen:** Kassen-Beute deutlich erhöht (Tankstelle/Kleiderladen ~$1.000–1.600, Frisör ~$900–1.400, Restaurant ~$1.100–1.800, Juwelier-Kasse ~$1.000–1.800, Bank-Kasse ~$1.500–2.500), Schmuck bringt beim Dealer jetzt $600–1.600 pro Stück, Läden können nach **45 Sekunden** wieder überfallen werden, Munition kostet nur noch $50, Startgeld $500.
- **Gepäckraum (E am Auto, max. 6 Plätze):** Waffen und Klamotten einlagern. **Outfit-Wechsel = Tarnung:** Die Polizei kennt nur das Outfit, das du beim Verbrechen getragen hast – wechsle die Klamotten und du bist anonym (roter Outfit-/Kamera-Stern weg).
- **🏠 Penthouse:** Dein Zuhause und Spawn-Punkt (nach Wasted). Am Eingang: **Kleiderschrank** (alle gekauften Outfits) und **Waffenschrank** (unbegrenzter Lagerraum, den die Polizei nicht kennt).
- **NPCs:** Passanten gehen erst ruhig weg und rennen erst los, wenn du sie nicht mehr siehst.
- **Autowerkstatt:** Autos lackieren (löscht Auto-Stern) und verkaufen.
- **Flughafen:** Flugzeug mit **F** betreten, **W** Vollgas → abheben, **A/D** lenken, **S** sinken.
- **Wasser:** animierter Shader-Wellen-Ozean mit Sonnenglanz; Boot am Steg.

Viel Spaß in Palm City! 😎
