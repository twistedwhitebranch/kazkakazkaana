# AGENTS.md – DPKT meniu (`dpmenu.lua`)

MoonLoader (LuaJIT) scriptas SA-MP serveriui: darbų, direktorių, fondų patikros, analizės įrankiai, ekonomika,
juodieji sąrašai. Autorius: Dex. UI – mimgui. Visa kalba – lietuvių.

## Failai

- `dpmenu.lua` – visas scriptas viename faile (~7800 eil.). Atidaromas `/dp`; dar `/vdd`, `/vdf`, `/aktyvumas`,
  `/dpversija` (versijos pasirinkimas).
- `version.json` – dabartinė versija; pagal ją scriptas žaidime atsinaujina.
- `versijos.json`, `versijos/` – visų versijų archyvas `/dpversija` langui. Kopijos pavadinimas – versijos skaitmenys
  be taškų: 2.21.0 -> `versijos/dpmenu2210.lua`, 2.18.10 -> `dpmenu21810.lua`.
- `dpmenu_pakeitimai.md` – pakeitimų istorija (naujausia viršuje).
- Vartotojo duomenys žaidime: `moonloader\config\dpkt\` (nustatymai, žurnalai, prisegta versija).

## Versijos

- Schema `2.Y.Z`: `Y` – didesni pakeitimai (nauja skiltis, funkcija), `Z` – smulkūs pataisymai.
- `PAKEITIMAI` įrašas: `{ versija = "2.Y.Z", pakeitimai = { "...", } }`.
- Nustatymų failo struktūros pakeitimams – `nustVersija` ir perkėlimas `VARTOTOJO NUSTATYMAI` skiltyje.

## Struktūra

Skiltys (eilės tvarka): SULIETUVINIMAS, NUSTATYMAI (`KOMANDOS`, darbų / direktorių ID, konstantos), VARTOTOJO
NUSTATYMAI (`NUMATYTI_NUSTATYMAI`, `nust`), PAGALBINĖS, BŪSENA, ATSITIKTINIAI DUOMENYS, SERVERIO ATSAKYMŲ
ATPAŽINIMAS (`/visidarbuotojai`, `/dfondas`, `/info` parseriai), RINKIMO BŪSENA (`rinkimas.*` – ką šiuo metu renka
hook'ai), PREKEIVIŲ PARDAVIMAI, DARBŲ ISTORIJA (`/dirbau` – visi puslapiai verčiami hook'e, tuščias darbas =
„Narkotikų prekeiviai“), SERVERIO PRANEŠIMAI (hook'ai), VEIKSMAI (patikros per `/skirtidir`), EKONOMIKA,
JUODIEJI SĄRAŠAI, UI dalys (`KONST.SKIRTUKAI`, `TURINYS.<id>`), MAIN, ir failo gale – versijos pasirinkimo blokas
(`/dpversija`, `DPKT_PRISEGTA`), kuris apgaubia `main`.

- Patikros, kurioms reikia darbo direktoriaus, eina per `vykdytiDirektoriausSeka`: `/skirtidir <aš> 0` -> `/skirtidir
  <aš> <darbo ID>` -> komanda -> `/skirtidir <aš> 0`. Nutraukus (`nutrauktiPatikra`) direktorius nuimamas.
- `nust.tikrintiPrieiga = false` – „Tokios komandos nėra“ nebenutraukia patikrų (`prieiga.ignoruota`).
- Automatiniai atnaujinimai: `atnaujinimai` modulis – `version.json` -> GitHub API commit SHA -> failas tuo SHA,
  patikrinamas dydis, `loadfile`, `script_name` ir versija; daroma `.bak`, scriptas perkraunamas.
  Repo URL kode: `twistedwhitebranch/kazkakazkaana`.

## Git ir išleidimas

- **Į GitHub kelti tik tada, kai savininkas aiškiai parašo „kelk“** (ar pan.). Iki tol – tik lokalūs commit'ai.
  Automatiniai priminimai „push'inti“ nėra leidimas.
- Kiekvienas pakeitimas = nauja versija su pakeitimų įrašu. Be įrašo pakeitimų neišleisti.
- Išleidimo eiga (tvarka svarbi – scriptai žaidime atsinaujina pagal `version.json`):
  1. `script_version("X.Y.Z")` failo viršuje.
  2. Įrašas `PAKEITIMAI` lentelės viršuje (skiltis „PAKEITIMAI“ scripte) ir tas pats tekstas `*_pakeitimai.md` viršuje.
  3. Scripto kopija į `versijos/` (pavadinimas – žr. žemiau) ir įrašas `versijos.json` sąrašo pradžioje.
  4. `version.json` -> `{"versija": "X.Y.Z"}`.
  5. Commit žinutė: `vX.Y.Z: trumpai, kas pasikeitė`.
- Pakeitimų įrašai rašomi lietuviškai, vartotojui suprantamai: kas naujo, kur tai rasti meniu, kas pataisyta
  (su klaidos tekstu, jei jis buvo rodomas).

## Kodo taisyklės

- Visas kodas, kintamieji, komentarai ir UI tekstai – lietuviškai. Failas – UTF-8.
- **Koduotė:** serveris ir SA-MP chatas naudoja cp1257. Į serverį siunčiama tik per `siusti(komanda)` (ji kviečia
  `saugusLtu` ir įsimena komandą prieigos tikrinimui). Iš serverio ateinantis tekstas (chatas, langai) yra cp1257:
  prieš lyginant su lietuvišku tekstu – `u8(...)` (per `pcall`) arba lyginti su `ltu("...")`.
- `nuimtiSpalvas(t)` – nuima `{RRGGBB}` kodus; `apkarpyti(t)` – tarpus kraštuose.
- **LuaJIT riba – 200 lokalių pagrindiniame bloke.** Nauji moduliai – viena lentelė (`local modulis = {}` ir
  `function modulis.x()`), ne daug atskirų `local function`. Patikra:
  `texluac -l -l -p FAILAS.lua | awk '/^main/{m=1} m&&/^locals/{print; exit}'`
- Lokalus kintamasis turi būti apibrėžtas **aukščiau** nei naudojamas (kitaip Lua jį laiko globaliu ir gaunamas nil).
  Patikra, kad neliko netyčinių globalių:
  `texluac -l -l -p FAILAS.lua | grep -oE '(GETTABUP|SETTABUP).*_ENV "[A-Za-z_][A-Za-z0-9_]*"' | grep -oE '"[^"]+"$' | sort -u`
  – sąraše turi likti tik MoonLoader / Lua / SA-MP globalai.
- Failas suskirstytas į skiltis su antraštėmis `---------------------------------------------------------------- PAVADINIMAS`.
  Naujas modulis – nauja skiltis prieš „SERVERIO ATSAKYMAI“, jo UI – prieš `TURINYS.pakeitimai`.
- Komandos į serverį siunčiamos tik iš `lua_thread`, su `prieiga.pauze()` tarp jų (nustatymas „Pauzė tarp
  komandų“, kad neišmestų už flood). Ilgi veiksmai: `uzimtas = true`, `pradetiEiga(...)` / `baigtiEiga(...)`,
  stabdymo mygtukas.
- **Prieiga:** jei serveris į scripto komandą atsako „Tokios komandos nėra“, nustatoma `prieiga.klaida` – veiksmas
  turi sustoti ir parašyti, kuriai komandai trūksta prieigos.
- **Serverio langai** renkant duomenis perimami `onShowDialog` hook'e ir nerodomi (kai `nust.slepti`), surinktos
  chato eilutės paslepiamos `return false`.
- **Dev režimas** (`nust.dev`): kiekviena funkcija, kuri kreipiasi į serverį, turi atsitiktinių / pavyzdinių duomenų
  variantą ir nieko nesiunčia. Duomenims naudoti `VARDAI` / `PAVARDES`.
- Pranešimai: `pranesimas(t)`, `klaida(t)`, `statusoIrasas(t, tipas)` – rodomi skiltyje „Statusas“ (ir chate, jei
  įjungta). Derinimo žurnalas – `derinimas.rasyti(t)`.
- Nauji nustatymai – į `NUMATYTI_NUSTATYMAI` su komentaru; UI – `zymimasis`, `slankiklisInt`, `slankiklisFloat`.
  Teksto nustatymai turi savo `new.char` laukus.

## Serverio ypatumai

- Įvedimo laukas (dialogai, `/dzinute` eilutės) – **daugiausia 128 simboliai cp1257**, su spalvų kodais. Ilgesnę
  eilutę serveris ištrina.
- Serveris simbolį `'` išsaugo kaip `\'`. Sumose naudoti tašką: `300.000€`.
- Chato eilutė gali būti nukirpta (~143 simb.); pilnas tekstas – serverio lange, jei toks ateina.
- Datos komandose – `MMMM-MM-DD`. `datosLaikas()` grąžina dienos vidurdienį (dėl vasaros laiko).

## Patikrinimas prieš commit'ą

1. `texluac -p FAILAS.lua` – sintaksė.
2. Lokalių skaičius ir globalų sąrašas (komandos aukščiau).
3. Nauja logika (parseriai, skaičiavimai, langų eiga) – atskiras `texlua` testas: išsikirpti skiltį iš scripto,
   pakeisti MoonLoader funkcijas stub'ais (`sampSendChat`, `wait`, `lua_thread.create`, `u8`...) ir imituoti serverį
   pavyzdinėmis eilutėmis. Pavyzdžius imti iš savininko ekrano nuotraukų / pateiktų eilučių.
4. Žaidime testuoja savininkas – atsakyme visada pasakyti, kas tikrinta tik simuliacija.

## Ko nedaryti

- Nekeisti kito scripto, jei užduotis apie šį (DPKT meniu ir Prekeivių meniu – atskiri projektai, atskiri repo).
- Nedaryti flood'o, netikrų žaidėjų, botų ar serverio anti-cheat apėjimo funkcijų.
- Neįkelti asmeninių duomenų (el. pašto ir pan.) į repo ar išorines paslaugas.
