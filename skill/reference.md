# Template markup reference (template/index.html)

Tabs: `#tab-<slug>` sections inside `<main>`; nav links `href="#<slug>"`. Slugs used: `hainan-itinerary`, `high-speed-rail`, `places`, `preparations`, `hotels`. Rename the visible text freely; keep ids matching the nav hrefs.

## Day card
```html
<section class="card day" id="day-YYYY-MM-DD">
  <h3><time class="chip date" data-atom="date" datetime="YYYY-MM-DD">Sat Dec 12</time></h3>
  <div class="act"><ol class="tl">
    <li><b class="tt">9am: Title</b><p>Description.</p></li>
    <li class="tg" aria-hidden="true">30 min</li>   <!-- gap to next stop -->
    <li><b class="tt">9:30am: Next stop</b></li>
  </ol></div>
  <details class="notes"><summary>Notes</summary><div class="db"><ul><li><p>Pax: 4</p></li></ul></div></details>
  <details class=""><summary>Accommodations</summary><div class="db"><ul><li><p>Hotel (2 rooms)</p></li></ul></div></details>
</section>
```
Day navigation chips: `<a class="chip date" href="#day-YYYY-MM-DD">Sat Dec 12</a>` inside `.daynav`.

## Chips
- Place: `<a class="chip place jump" data-atom="enum" data-enum="<place-enum>" data-index="N" href="#place-N">Name</a>`
- Hotel: same with `chip hotel`, `href="#hotel-N"`. City / person / country: `<span class="chip city|person|country" data-atom="enum" data-enum="..." data-index="N">Name</span>`.
- Local-script label next to a name: `<span class="zhi">本地名 (Pinyin)</span>` (gets a copy button).

## Calendar
The script holds `const E=[[date,startHour,endHour,title,fixedFlag,localLabel], ...]`. Hours are decimals (20.5 = 8:30pm). `fixedFlag` 1 = fixed time (flights, check-out), shown purple. Keep rows in step with the timeline.

## Places tab
`<section class="card place" id="place-N">` with h3 chips, `.zh` local name, and a `details` with `.kv` rows (What it is, Links).

## Hotels tab
`<section class="card" id="hotel-N">` with h3 link, dates, `details` with `.kv` rows (Address, Gym, Other facilities, Check-in / out, Breakfast).

## Rail / transport cards
`<section class="card"><h3>Dec 12 · A -> B</h3>time and fare<details open><summary>Notes</summary>...</details></section>`

## Refresh button
`#refresh` reloads `?v=<timestamp>` from the Pages URL. Set the URL by replacing `YOUR-USER` / `YOUR-REPO`.
