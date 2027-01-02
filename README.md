<p align="center">
  <a href="https://northdot.ca/"><img src="banner.svg" alt="Northdot: web design and software for Saskatchewan businesses. Regina, Saskatchewan." width="100%"></a>
</p>

<h3 align="center">Hi, I'm Mykyta. I build real-time 3D, maps and websites that run in any browser.</h3>

<p align="center">
  I run <a href="https://northdot.ca/"><b>Northdot</b></a>, a software studio in Regina, Saskatchewan.<br>
  You see your homepage before you pay anything. If the design isn't right for you, you owe nothing.
</p>

<p align="center">
  <a href="https://northdot.ca/#contact"><img src="cta.svg" alt="Get a free homepage design" width="300"></a>
</p>

<p align="center">
  <a href="https://northdot.ca/"><b>northdot.ca</b></a> ·
  <a href="mailto:hello@northdot.ca">hello@northdot.ca</a> ·
  (306) 209-9874
</p>

<br>

<p align="center"><img src="services.svg" alt="What I build: websites, custom software, search and ads" width="100%"></p>

## Live work

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://northdot.ca/howler/"><img src="img/outrun-the-howl.webp" alt="The game in play: a snowmobile rides under the northern lights through downtown Regina, past Lumsden and Chamberlain, and into Prince Albert, with the storm wolf in the mirror." width="100%"></a><br>
      <b><a href="https://northdot.ca/howler/">Outrun the Howl</a></b> · <a href="https://northdot.ca/howler/">play it</a> · <a href="https://northdot.ca/work/outrun-the-howl/">how it's built</a><br>
      <sub>A 3D game in the browser: a snowmobile ride up Highway 11 from downtown Regina to Prince Albert and back, chased by a blizzard shaped like a wolf. My own WebGL2 renderer with no engine and no libraries, real city blocks, and every sound made in code. The code is 182 KB to download.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://mykytachernenky.github.io/regina-in-motion/"><img src="img/regina-in-motion.webp" alt="A tour of Regina on a 3D map on a snowy December evening: the Legislative Building over frozen Wascana Lake, the Albert Memorial Bridge with its flags, Holy Rosary Cathedral, downtown by Victoria Park, then City Hall's decorated tree as the windows light up" width="100%"></a>
      <b><a href="https://mykytachernenky.github.io/regina-in-motion/">Regina in Motion</a></b> · <a href="https://mykytachernenky.github.io/regina-in-motion/">open the map</a> · <a href="https://northdot.ca/work/regina-in-motion/">case study</a><br>
      <sub>Regina's buses on a 3D map, with both downtown and the university modelled from photos. Next buses at any stop, a trip planner with address search, saved stops, reminders and storm notices. Works offline. Built on the City's public timetable data; buses that are reporting a position are shown as a demonstration, not an official feed.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://mykytachernenky.github.io/saskatoon-in-motion/"><img src="img/saskatoon-in-motion.webp" alt="A tour of Saskatoon on a 3D map: a bus crossing the Broadway Bridge at a snowy dusk, then summer views of the Bessborough, Holy Trinity Cathedral's domes, the Traffic Bridge, the railway bridge and the weir, and the river at nightfall" width="100%"></a>
      <b><a href="https://mykytachernenky.github.io/saskatoon-in-motion/">Saskatoon in Motion</a></b> · <a href="https://mykytachernenky.github.io/saskatoon-in-motion/">open the map</a> · <a href="https://northdot.ca/work/saskatoon-in-motion/">case study</a><br>
      <sub>The same app for Saskatoon. The bridges, the weir, downtown and the university are drawn in 3D, buses ride over the bridge decks, and walking directions cross the river at the bridges.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://northdot.ca/windrow/">Windrow</a></b><br>
      <sub>Weather along Highway 11 between Regina and Saskatoon, kilometre by kilometre: Environment and Climate Change Canada's alerts on the road, the wind across it, and the calmer hours to leave. Weather only; road conditions stay with the Highway Hotline.</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://northdot.ca/shelterbelt/">Shelterbelt</a></b><br>
      <sub>COVID-19, flu and RSV in Canada, read calmly: where things stand this week in each province and territory, in plain words, with the date and source of every figure. Information, not medical advice.</sub>
    </td>
  </tr>
</table>

<sub>These are independent projects. No City or agency runs or endorses them.</sub>

## Client work

<table>
  <tr>
    <td valign="top">
      <a href="https://vovas-auto-sales.mykytachernenky.workers.dev/"><img src="img/vovas-auto-sales.jpg" alt="The top of the Vova's Auto Sales website: a black sports car with its headlights up, parked on Scarth Street in Regina at dusk, under the words Used rides for the Living Skies" width="100%"></a><br>
      <b><a href="https://vovas-auto-sales.mykytachernenky.workers.dev/">Vova's Auto Sales</a></b> · <a href="https://vovas-auto-sales.mykytachernenky.workers.dev/">open the site</a> · <a href="https://northdot.ca/work/vovas-auto-sales/">case study</a><br>
      <sub>A used car lot on Reynold Street in Regina. Every vehicle is online with photos, a payment estimate and a chat that reaches the owner. He runs it himself from a dashboard: he adds a vehicle from his phone, marks it sold and answers a chat. The car at the top is drawn in 3D on Scarth Street at dusk, and it rolls when you scroll. Shown with sample vehicles until his own are listed.</sub>
    </td>
  </tr>
</table>

## What's under the hood

- **Graphics.** A WebGL2 renderer written from scratch: high dynamic range with 4x multisampling, moon shadows, bloom, a second camera for the mirror, and northern lights traced in a shader. It lowers its own detail when a phone can't keep up.
- **Maps.** Regina's 99,700 buildings in 142 tiles, with heights from Canada's 1-metre laser scan. A phone downloads only the ones it looks at.
- **Algorithms.** A transit planner (RAPTOR) that runs on the rider's own phone. The City's timetable, about 190,000 lines, packs into a 65 KB download and works offline.
- **Servers.** A Cloudflare Worker with a D1 database runs the game's leaderboard. It shares the game's rules file, so it can refuse scores the game could never produce. Another runs a whole car lot: the listings, the photos, the chat and the owner's sign-in.
- **Testing.** The game's rules run without a screen, so robot riders play it before every release: 516 checks.

Case studies: [Outrun the Howl](https://northdot.ca/work/outrun-the-howl/), [Regina in Motion](https://northdot.ca/work/regina-in-motion/), [Saskatoon in Motion](https://northdot.ca/work/saskatoon-in-motion/), [Vova's Auto Sales](https://northdot.ca/work/vovas-auto-sales/).

## Open source and products

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mykytachernenky.github.io/window-frost/"><img src="img/window-frost.gif" alt="Frost spreading over a window, being wiped away and growing back"></a>
      <b><a href="https://github.com/MykytaChernenky/window-frost">window-frost</a></b> · <a href="https://mykytachernenky.github.io/window-frost/">try it</a><br>
      <sub>Frost that grows across a web page. Wipe it off and it creeps back.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://mykytachernenky.github.io/open-now/"><img src="img/open-now.jpg" alt="A neon open sign on a brick wall"></a>
      <b><a href="https://github.com/MykytaChernenky/open-now">open-now</a></b> · <a href="https://mykytachernenky.github.io/open-now/">try it</a><br>
      <sub>A live open or closed sign for shop websites. Handles late nights, holidays and time zones.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/"><img src="img/northdot-site.jpg" alt="Northdot homepage with northern lights over a Saskatchewan skyline"></a>
      <b><a href="https://northdot.ca/">Northdot</a></b> · studio site<br>
      <sub>The northern lights, the skyline and the road are drawn live in code. No frameworks, and 90 or more out of 100 on Google's mobile speed test.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://stakerhq.io"><img src="img/stakerhq.jpg" alt="StakerHQ homepage"></a>
      <b><a href="https://stakerhq.io">StakerHQ</a></b> · web app and Telegram bot<br>
      <sub>For betting groups that track stakes in a spreadsheet. Reads slips from photos, works out each person's share and keeps running balances, with a web dashboard for the numbers.</sub>
    </td>
  </tr>
</table>

## Design concepts

<sub>Homepages for made-up Saskatchewan businesses, built to show range. Click one to open the full page.</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/work/hoarfrost-plumbing/"><img src="img/hoarfrost-plumbing.jpg" alt="Concept homepage for a plumbing and heating company"></a>
      <b>Hoarfrost Plumbing &amp; Heating</b><br>
      <sub>Built for the -30 phone call: one tap to call and a sticky emergency line.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/work/half-section-bakehouse/"><img src="img/half-section-bakehouse.jpg" alt="Concept homepage for a bakery café"></a>
      <b>Half Section Bakehouse</b><br>
      <sub>Today's bakes on a chalkboard, with pickup ordering up front.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/work/crocus-and-comb/"><img src="img/crocus-and-comb.jpg" alt="Concept homepage for a hair studio"></a>
      <b>Crocus &amp; Comb Hair Studio</b><br>
      <sub>Fashion-style type around an illustrated prairie crocus, with online booking.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/work/bluestem-physio/"><img src="img/bluestem-physio.jpg" alt="Concept homepage for a physiotherapy clinic"></a>
      <b>Bluestem Physio</b><br>
      <sub>Calm and clinical, with a booking card and direct billing explained simply.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/work/grid-road-auto/"><img src="img/grid-road-auto.jpg" alt="Concept homepage for an auto repair and tire shop"></a>
      <b>Grid Road Auto &amp; Tire</b><br>
      <sub>A highway sign of the next openings, posted prices with the tax worked out, and a helper for dashboard warning lights.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://northdot.ca/#contact"><img src="img/your-business.svg" alt="An empty browser window with a plus sign: your business"></a>
      <b>Your business</b><br>
      <sub>I design your homepage first, and you see it before you pay anything.</sub>
    </td>
  </tr>
</table>

## My year in northern lights

<a href="https://github.com/MykytaChernenky/contribution-aurora"><img src="https://raw.githubusercontent.com/MykytaChernenky/MykytaChernenky/output/aurora.svg" alt="My GitHub contributions drawn as northern lights, one ray for each day" width="100%"></a>

<sub>One ray for each day, redrawn every morning. Put one on your own profile with <a href="https://github.com/MykytaChernenky/contribution-aurora">contribution-aurora</a>.</sub>

## How I work

1. **I design your homepage first.** A real page, not a sales deck.
2. **You steer.** I revise until it looks and sounds like you.
3. **I build, launch and keep it running.** Your domain, your content, your logins.

Prices are public: [northdot.ca/#pricing](https://northdot.ca/#pricing). Comparing quotes? Read [what a website costs in Saskatchewan](https://northdot.ca/website-cost/).

## Tools

`TypeScript` `JavaScript` `Python` `WebGL2` `GLSL` `Web Audio` `HTML` `CSS` `Canvas` `SVG animation` `SQLite` `Telegram bots` `MapLibre` `GTFS` `Cloudflare Workers` `GitHub Actions`

<sub>Product code stays in private repositories. Hiring, or curious how something works? Email <a href="mailto:hello@northdot.ca">hello@northdot.ca</a> and I'll walk you through the code.</sub>

<p align="center"><sub>Made in Regina, Saskatchewan · 50.45° N, 104.61° W</sub></p>
