# SkVP – školský vzdelávací program

Program pre Windows na evidenciu, spracovanie a archiváciu školského vzdelávacieho programu (ŠkVP).
Prvý modul: **Učebné osnovy**.

## Čo program vie

- **Vzdelávacie oblasti a predmety** – štruktúra sa načíta z tabuľky Excel (názov oblasti v stĺpci A, predmety pod ním
  v stĺpci B). Predmety sa dajú pridávať, premenovať, odstraňovať (s možnosťou vrátiť späť) a presúvať vyššie či nižšie
  aj do inej oblasti (šípkami, klávesmi Alt+↑/↓ alebo ťahaním myšou).
- **Osnovy ako dokumenty Word** – osnova každého predmetu je dokument Word (.docx) uložený priamo v databáze.
  Zobrazuje sa na čítanie; upravuje sa vo Worde (ak je nainštalovaný) alebo vo vstavanom editore programu.
  Pred každou úpravou sa doterajšia verzia automaticky zarchivuje.
- **Súvislosti** – ľubovoľný predmet sa dá prepojiť s iným predmetom alebo oblasťou (nadväznosť, predpoklady,
  medzipredmetové vzťahy).
- **Tlač a zostavy** – spojenie osnov všetkých, jednej alebo vybraných oblastí do jedného dokumentu s úvodnou stranou
  (škola, logo), obsahom a oddeľujúcimi stranami. Tlač, PDF a Word – bez potreby Wordu.
- **Testovacia sada učebných osnov** – ukážkové osnovy všetkých 43 predmetov učebného plánu gymnázia (predmety ŠVP podľa
  vzdelávacích štandardov inovovaného ŠVP pre gymnáziá, školské predmety ako návrh). Ponúkne sa v inštalátore a pri prvom
  spustení; dá sa kedykoľvek vymazať (len osnovy alebo všetko) – pred vymazaním sa vytvorí záloha. Zdrojové texty sady sú
  v `nastroje/testovacia_sada` (`python3 nastroje/testovacia_sada/zostav.py` vytvorí `Zdroje/testovacia_sada.json`).
- **Zálohy** – automaticky raz za deň, číslované za sebou (Dokumenty\SkVP\Zálohy).
- **Aktualizácie** – program sám ponúkne novú verziu z GitHubu.

## Technológie

C# / .NET 10, WPF (vzhľad Fluent – Windows 11), SQLite. Knižnice s otvorenou licenciou bez poplatkov:
ClosedXML, DocumentFormat.OpenXml, PDFsharp-MigraDoc, CommunityToolkit.Mvvm, Microsoft.Data.Sqlite (všetky MIT).

## Licencia

Program je licencovaný podľa **licencie Apache 2.0** – pozri [LICENSE](LICENSE). Môže ho ktokoľvek bezplatne používať,
upravovať a šíriť (aj ako súčasť iného programu), ak zachová upozornenie o autorských právach a licencii a pri
upravených súboroch uvedie, že boli zmenené. Licencia dáva aj patentové právo na použitie a vylučuje záruku.

Knižnice tretích strán a obsah, ktorý nie je súčasťou licencie programu (citáty, texty ŠVP), sú uvedené v [NOTICE](NOTICE).

## Zostavenie

Každý push zostaví program v GitHub Actions, spustí samotest (`SkVP.exe --samotest`) a vytvorí inštalátor.
Vývojové vetvy `vyvoj/**` ukladajú snímky obrazovky a vzorové PDF do vetvy `vystupy`; verzia sa zverejní
len z vetvy `main`.
