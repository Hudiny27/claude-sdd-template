# Mi történik a `#spec-ok` után

Állapot: kész: javítva a sablonban (2026-12-01).

## Megállapítás

Az owner észrevette, hogy a `#spec-ok` után az agent hol megáll és `/clear`-t
kér, hol rögtön implementál. A gépen tárolt session-naplók szerint 2026-10-29
óta 49 `#spec-ok` üzenetből (mindegyik csak a kulcsszó) kb. kétharmadnál az
agent rögtön implementált, egyharmadnál megállt; az eeszt-pajzsban, a
pii-pajzsban és a `video_tutorial_wf`-ben is. Az őrfájlok nem sérültek (a
`video_tutorial_wf` és a pii-pajzs őre bájtra azonos a sablonnal).

Ok: két ellentmondó utasítás. Az őr a jóváhagyáskor 2026-10-05 óta azt fűzi
az agent kontextusába, hogy „Implement …” (közvetlen utasítás), a
`feature-spec` átadása viszont csak az ownernek írja ki, hogy `/clear` után
adjon implementációs promptot; az agentnek nem volt szabálya a megállásra.

## Döntések

- A `#spec-ok` után az agent megállás nélkül folytatja ugyanabban a sessionben, friss subagentekkel: L fokozatnál az `execute-plan`, S és M fokozatnál egy friss implementáló subagent; `/clear` és bemásolt prompt nem kell. Az őr üzenete, a `feature-spec` átadása, az `implement.md` és a `CLAUDE.md` munkafolyamat-táblája ezt mondja; regressziós teszt őrzi az őr üzenetét (döntött: owner, 2026-12-01).
- A javítás a pii-pajzsba, a `video_tutorial_wf`-be és az ALU-RDONY-ba (DEV-PVE) kerül át; a távoli gépen előbb csak olvasva nézzük meg az állapotot (döntött: owner, 2026-12-01).
