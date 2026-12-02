# Tram-Dispatcher-Simulator

**A free tram dispatcher simulator.** You sit in the control room of a real city's tram
network. The timetable runs on its own until something goes wrong: a car blocks the
track, a breaker trips, a concert ends and 20,000 people want to go home. Then it's
your job to keep the trams moving.

- Real networks: Praha, Brno, Kraków, Warszawa, the Katowice region, Berlin, Dresden,
  Leipzig, plus the fictional city of Brod
- Every tram is simulated: timetables, course numbers, delays, passengers, power supply
- Planned closures, sudden incidents and big events
- A built-in map editor, and a tool that turns any city's public timetable data (GTFS)
  into a playable map
- English and Czech · Windows · free

---

## Install

1. Download the latest zip.
2. Run it. If Windows warns about an unknown publisher, click **More info → Run
   anyway** (the game isn't code-signed as it costs a lot of money).
3. Start **Tram Dispatcher**.

To update, install the new version over the old one. Your maps, saved games and
settings stay where they are (`%LOCALAPPDATA%\Tram Dispatcher`).

---

## Your first shift: a 5-minute tutorial

### 1. Pick a city

Choose a map in the box at the top left, for example **brod** (small, made for
learning) or **praha**. The whole network appears: track, stops, and the trams as coloured
markers in their line's colour.

- **Drag** the map to move it, use the **mouse wheel** to zoom, and press **Fit** to see
  everything again.
- **Right-click a stop** to see its lines, how many passengers get on and off, and
  whether trams can turn there.
- **Right-click a track link** to see the passengers in both directions and to plan a
  closure.

### 2. Set the clock and press Play

Enter a start time next to **Start** (for example `2026-12-03 06:00`, a weekday
morning) and press **Start**. Then press **Play**. Use the speed box to choose **Real
time**, **5x**, **10x** or **60x**.

Trams leave the depots and start their courses. Each tram has a **course number** like
`12/3`: the third tram on line 12 today.

### 3. Watch your vehicles

The **left panel** lists every tram, sorted by line:

| Column | Meaning |
|---|---|
| Course | line / course number |
| Delay | minutes late (or early) |
| Load | how full it is |
| Where | where it is and where it's going |

Click a tram in the list (or on the map) to select it; it gets a red ring. **Show**
centres the map on it.

The bar at the bottom shows the time, how many trams are out, and late and missed
departures.

### 4. Look at the passengers

Press **Demand view**. The track is coloured by how full the trams on it are.
**Demand vs capacity...** lists every line: how many people want to travel, how many
seats you run, and how many were left behind.

### 5. Something goes wrong

Sooner or later a message pops up, for example:

> **INCIDENT:** Car blocking way between Divadlo and Hlavní nádraží, about 20 minutes.
> Lines affected: T3, T7

The game **pauses** so you can think. The closed track is marked on the map. Press
**Lines...**, pick an affected line and decide what it does:

| Action | What happens |
|---|---|
| **Divert around closures** | the line takes the fastest open track around the closure |
| **Split at closure** | the line runs as two parts, each turning before the closure |
| **Suspend** | the line stops running; its trams go to the depot |
| **Normal** | back to the timetable when the track is open again |

Only stops where trams can actually turn work as turning points: loops for every tram,
stub ends and crossovers only for bidirectional trams. The game warns you if your plan
needs a turn that's impossible.

Press **Play** again to continue.

### 6. Fix one tram

Tram stuck behind a long delay? Select it in the left panel and press **Turn back at
first possibility**. It drops its passengers at the next place it can turn and goes
back the other way, into the gap.

### 7. Save

**Save game** keeps the whole situation (every tram, delay and closure), and you can
load it later from the saved-games box.

---

## The dispatcher's toolbox

| Tool | Where | Use it for |
|---|---|---|
| Divert / Split / Suspend | **Lines...** | Closures and incidents |
| Change frequency | **Lines...** | More or fewer trams on a line |
| **Extra trams...** | toolbar | Send extra trams out now, e.g. before an event crowd |
| **New line...** | toolbar | Make a temporary line (E1, E2...): click its stops on the map |
| Edit route on map | **Lines...** | Change the route of a diverted, split or new line |
| Turn back at first possibility | left panel | One tram, fast |
| **Closures...** | toolbar | Plan track closures in advance, and choose what each line does during them |
| **Power view** | toolbar | Which substation feeds which track |
| Reset breaker | right-click a substation | Switch power back on after a trip |

### Power

Substations feed sections of track. If too many trams draw power in one section, the
**breaker trips**: the trams there stop and the game pauses. Right-click the substation
and choose **Reset breaker**, or couple a neighbouring section. Then think about why it
tripped: maybe a diversion squeezed too many trams onto one piece of track.

### Events

Concerts, matches and fairs are announced **two hours ahead**, with the expected crowd.
Use that time well: send extra trams before people arrive and again when the event
ends.

### Chained lines and branches

Some lines don't turn at their terminus: the tram drives on as another line (in Praha,
line 6 continues as line 5 at Nádraží Holešovice). Some lines have **branches**: every
other tram goes to a different terminus, but all of them carry the same line number.

---

## Map editor

Press **Map editor** to switch to the editor (and **< Back to game** to return). You can
edit everything:

- stops, junctions, track links, speed limits
- lines, routes, frequencies, chained lines and branches
- turning loops, depots, substations, incidents and planned closures

Built-in maps are never changed. When you save, the editor writes your own copy, and the
game uses that copy from then on. **New city...** starts an empty map.

## Čeština

Hra je celá i v češtině: přepněte tlačítkem **Čeština / English** na liště. Na
českém systému se česky spustí sama.

**Rychlý start:** vyberte mapu, nastavte čas u **Start**, stiskněte **Spustit**. Při
mimořádnosti se hra zastaví: přes **Linky...** linky odkloňte, rozdělte nebo zastavte,
přes **Posily...** vypravte posilové vozy. Jeden vůz obrátíte tlačítkem **Obrátit při
první možnosti** v levém panelu.
