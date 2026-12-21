[index (1).html](https://github.com/user-attachments/files/36651661/index.1.html)
<!doctype html>
<html lang="nl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Der Winterabgang 2026-2027</title>
<meta name="theme-color" content="#070a10">
<style>
  :root {
    --r-terug: #e8e1a0; --r-skiwelt: #f5c451;
    --bg: #0b0e13; --surface: #141920; --surface2: #1a212b; --line: #263040;
    --text: #e9eef5; --muted: #93a0b2; --accent: #6ea8fe;
    --green: #2fbf71; --orange: #f0a030; --red: #e5484d;
    --r-heen: #6ea8fe; --r-brunn: #ff8fb1; --r-gerlos: #c58bff; --r-zinnen: #3cc7c0;
    --radius: 14px;
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; scroll-padding-top: 64px; }
  body { margin: 0; background: var(--bg); color: var(--text); font: 16px/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; -webkit-font-smoothing: antialiased; }
  a { color: var(--accent); }
  .wrap { max-width: 820px; margin: 0 auto; padding: 0 16px; }

  /* Hero */
  .hero { background: radial-gradient(900px 300px at 0% 0%, rgba(110,168,254,.20), transparent 60%), radial-gradient(700px 260px at 100% 0%, rgba(60,199,192,.13), transparent 60%); border-bottom: 1px solid var(--line); padding: 34px 0 26px; }
  .eyebrow { color: var(--accent); font-size: .78rem; font-weight: 700; letter-spacing: .12em; text-transform: uppercase; }
  h1 { font-size: clamp(1.8rem, 6vw, 2.5rem); line-height: 1.1; margin: 6px 0 8px; letter-spacing: -.02em; }
  .hero p { margin: 0; color: var(--muted); max-width: 560px; }
  .pills { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
  .pill { background: rgba(255,255,255,.05); border: 1px solid var(--line); border-radius: 99px; padding: 5px 12px; font-size: .85rem; }
  .pill b { font-weight: 600; }

  /* Nav */
  nav { position: sticky; top: 0; z-index: 10; background: rgba(11,14,19,.82); backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px); border-bottom: 1px solid var(--line); }
  nav .wrap { display: flex; gap: 4px; overflow-x: auto; padding-top: 8px; padding-bottom: 8px; }
  nav a { color: var(--muted); text-decoration: none; padding: 7px 14px; border-radius: 99px; font-size: .9rem; font-weight: 600; white-space: nowrap; }
  nav a:hover, nav a:focus-visible { color: var(--text); background: var(--surface2); outline: none; }

  section { padding-top: 34px; }
  h2 { font-size: 1.35rem; margin: 0 0 4px; letter-spacing: -.01em; }
  .lead { color: var(--muted); margin: 0 0 16px; font-size: .93rem; }
  .card { background: var(--surface); border: 1px solid var(--line); border-radius: var(--radius); }

  /* Overview */
  .facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 10px; }
  .fact { padding: 14px; }
  .fact small { display: block; color: var(--muted); font-size: .72rem; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; margin-bottom: 4px; }
  .fact strong { display: block; font-size: 1.02rem; line-height: 1.3; }
  .fact span { display: block; color: var(--muted); font-size: .85rem; margin-top: 2px; }
  .hotel { display: flex; gap: 14px; align-items: center; justify-content: space-between; flex-wrap: wrap; padding: 14px 16px; margin-top: 10px; }
  .hotel b { font-size: 1.05rem; }
  .hotel span { display: block; color: var(--muted); font-size: .88rem; }
  .btn { display: inline-block; background: var(--accent); color: #0b1220; text-decoration: none; font-weight: 700; font-size: .88rem; padding: 8px 14px; border-radius: 10px; }
  .btn.ghost { background: transparent; color: var(--accent); border: 1px solid var(--line); }

  /* Progress */
  .progress { padding: 16px; margin-bottom: 12px; display: grid; grid-template-columns: auto 1fr; gap: 16px; align-items: center; }
  .pct { font-size: 2.1rem; font-weight: 800; letter-spacing: -.03em; line-height: 1; min-width: 3.4ch; }
  .bar { height: 10px; background: var(--line); border-radius: 99px; overflow: hidden; }
  .bar i { display: block; height: 100%; width: 0; background: var(--red); border-radius: 99px; transition: width .3s, background .3s; }
  .stats { display: flex; gap: 14px; flex-wrap: wrap; font-size: .82rem; color: var(--muted); margin-top: 8px; }
  .stats span::before { content: ""; display: inline-block; width: 8px; height: 8px; border-radius: 50%; margin-right: 6px; background: var(--muted); }
  .stats .g::before { background: var(--green); } .stats .o::before { background: var(--orange); } .stats .r::before { background: var(--red); }
  .tools { display: flex; gap: 8px; margin-bottom: 4px; flex-wrap: wrap; }
  .tools button { background: var(--surface); color: var(--text); border: 1px solid var(--line); border-radius: 99px; padding: 6px 14px; font: inherit; font-size: .85rem; cursor: pointer; }
  .tools button[aria-pressed="true"] { border-color: var(--accent); color: var(--accent); background: rgba(110,168,254,.08); }
  .tools .reset { margin-left: auto; color: var(--muted); }

  /* Tasks */
  .group { margin-top: 22px; }
  .group h3 { margin: 0 0 8px; font-size: .78rem; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); display: flex; align-items: center; gap: 10px; }
  .group h3::after { content: ""; flex: 1; height: 1px; background: var(--line); }
  .group h3 em { font-style: normal; color: var(--text); background: var(--surface2); border-radius: 99px; padding: 1px 9px; font-size: .74rem; letter-spacing: 0; }
  .task { background: var(--surface); border: 1px solid var(--line); border-left: 4px solid var(--line); border-radius: 12px; margin-bottom: 8px; padding: 12px 14px; transition: opacity .2s; }
  .task.ok { border-left-color: var(--line); }
  .task.soon { border-left-color: var(--orange); }
  .task.late { border-left-color: var(--red); }
  .task.done { border-left-color: var(--green); opacity: .6; }
  .task.done .title { text-decoration: line-through; }
  .row { display: flex; gap: 12px; align-items: flex-start; }
  .row input { width: 20px; height: 20px; margin-top: 2px; accent-color: var(--green); flex: none; cursor: pointer; }
  .main { flex: 1; min-width: 0; }
  .title { font-weight: 600; cursor: pointer; }
  .meta { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; font-size: .76rem; }
  .chip { border: 1px solid var(--line); border-radius: 99px; padding: 1px 9px; color: var(--muted); }
  .chip.late { color: var(--red); border-color: rgba(229,72,77,.5); }
  .chip.soon { color: var(--orange); border-color: rgba(240,160,48,.5); }
  .chip.done { color: var(--green); border-color: rgba(47,191,113,.5); }
  details { margin-top: 8px; }
  summary { cursor: pointer; color: var(--accent); font-size: .83rem; list-style: none; }
  summary::-webkit-details-marker { display: none; }
  summary::before { content: "▸ "; } details[open] summary::before { content: "▾ "; }
  details p { margin: 6px 0 0; color: #c3cbd5; font-size: .9rem; }

  /* Map */
  .mapcard { padding: 12px; }

  .mapwrap { position: relative; border-radius: 10px; overflow: hidden; border: 1px solid var(--line); background: #0c141d; }
  #map { display: block; width: 100%; height: 520px; touch-action: none; cursor: grab; user-select: none; -webkit-user-select: none; }
  #map:active { cursor: grabbing; }
  #map text { font-family: system-ui, -apple-system, "Segoe UI", sans-serif; }
  #map .lbl { font-size: 12px; font-weight: 700; fill: #fff; paint-order: stroke; stroke: #0b0e13; stroke-width: 3.5px; stroke-linejoin: round; }
  #map .lbl.sm { font-size: 10.5px; font-weight: 600; fill: #cdd6e2; }
  #map .lbl.sub { font-size: 10px; font-weight: 600; fill: #f0a030; }
  #map .ctr { font-size: 13px; font-weight: 800; letter-spacing: .3em; fill: rgba(205,214,226,.28); text-anchor: middle; }
  #map .ctr.at { fill: rgba(110,168,254,.55); }
  #map path { vector-effect: non-scaling-stroke; }
  .mapctl { position: absolute; right: 10px; top: 10px; display: grid; gap: 6px; }
  .mapctl button { width: 36px; height: 36px; border-radius: 10px; border: 1px solid var(--line); background: rgba(20,25,32,.92); color: var(--text); font-size: 1.2rem; line-height: 1; cursor: pointer; }
  .mapscale { position: absolute; left: 12px; bottom: 10px; color: #cdd6e2; font-size: .72rem; font-weight: 600; }
  .mapscale i { display: block; height: 6px; border: 2px solid #cdd6e2; border-top: 0; margin-bottom: 2px; }
  .maplegend { position: absolute; left: 10px; top: 10px; background: rgba(20,25,32,.88); border: 1px solid var(--line); border-radius: 10px; padding: 6px 10px; font-size: .72rem; color: var(--muted); max-width: 60%; }
  .maplegend b { color: var(--text); }
  .mrow em { font-style: normal; font-size: .72rem; border: 1px solid var(--line); border-radius: 99px; padding: 0 8px; color: var(--muted); }
  .mrow em.live { color: var(--green); border-color: rgba(47,191,113,.5); }
  .areas { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 10px; }
  .area { padding: 14px; border-top: 4px solid var(--line); }
  .area.g { border-top-color: var(--green); } .area.o { border-top-color: var(--orange); } .area.r { border-top-color: var(--red); } .area.pick { border-top-color: #f5c451; }
  .area h4 { margin: 0 0 6px; font-size: 1rem; display: flex; justify-content: space-between; gap: 8px; align-items: baseline; flex-wrap: wrap; }
  .area h4 small { font-size: .72rem; font-weight: 600; color: var(--muted); }
  .area dl { margin: 0 0 8px; display: grid; grid-template-columns: auto 1fr; gap: 3px 12px; font-size: .86rem; }
  .area dt { color: var(--muted); } .area dd { margin: 0; }
  .area p { margin: 0; font-size: .85rem; color: #c3cbd5; }
  .area .tag { display: inline-block; margin-top: 8px; font-size: .74rem; font-weight: 700; padding: 1px 9px; border-radius: 99px; border: 1px solid var(--line); }
  .area.g .tag { color: var(--green); border-color: rgba(47,191,113,.5); } .area.o .tag { color: var(--orange); border-color: rgba(240,160,48,.5); } .area.r .tag { color: var(--red); border-color: rgba(229,72,77,.5); } .area.pick .tag { color: #f5c451; border-color: rgba(245,196,81,.5); }
  .chips { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 10px; }
  .chips button { background: var(--surface2); color: var(--text); border: 1px solid var(--line); border-radius: 99px; padding: 6px 14px; font: inherit; font-size: .85rem; cursor: pointer; }
  .chips button[aria-pressed="true"] { border-color: var(--accent); color: var(--accent); background: rgba(110,168,254,.1); }
  .mapinfo { margin-top: 10px; display: grid; gap: 6px; }
  .mrow { display: flex; align-items: center; gap: 10px; background: var(--surface2); border: 1px solid var(--line); border-radius: 10px; padding: 8px 12px; font-size: .88rem; flex-wrap: wrap; }
  .mrow i { width: 12px; height: 12px; border-radius: 50%; flex: none; }
  .mrow b { min-width: 6.5em; }
  .mrow span { color: var(--muted); flex: 1 1 auto; white-space: nowrap; }
  .mrow a { color: var(--accent); font-weight: 600; text-decoration: none; white-space: nowrap; }
  .note { color: var(--muted); font-size: .78rem; margin: 10px 2px 0; }
  .trips { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 10px; margin-top: 12px; }
  .trip { padding: 14px; border-top: 4px solid var(--line); }
  .trip h4 { margin: 0 0 8px; font-size: 1rem; }
  .trip dl { margin: 0; display: grid; grid-template-columns: auto 1fr; gap: 3px 12px; font-size: .86rem; }
  .trip dt { color: var(--muted); } .trip dd { margin: 0; }

  /* Routes */
  .route { padding: 16px; margin-bottom: 12px; border-left: 5px solid var(--accent); }
  .route h3 { margin: 0 0 8px; font-size: 1.05rem; }
  .route .tags { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 8px; }
  .route ol, .route ul { margin: 6px 0 8px; padding-left: 20px; font-size: .93rem; color: #c8d0da; }
  .route li { margin-bottom: 3px; }
  .route p { margin: 6px 0; font-size: .93rem; color: #c8d0da; }
  .warn { border-left: 3px solid var(--orange); padding: 6px 12px; margin: 10px 0; font-size: .88rem; background: rgba(240,160,48,.08); border-radius: 0 8px 8px 0; }
  .warn.stop { border-left-color: var(--red); background: rgba(229,72,77,.08); }
  .src { font-size: .8rem; color: var(--muted); margin-top: 18px; }
  .src a { color: var(--muted); }
  footer { color: var(--muted); font-size: .8rem; padding: 30px 0 50px; }

  nav a.on { color: var(--text); background: var(--surface2); }
  .next { padding: 14px 16px; margin-top: 10px; }
  .next h4 { margin: 0 0 8px; font-size: .78rem; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); }
  .nrow { display: flex; gap: 10px; align-items: baseline; padding: 6px 0; border-top: 1px solid var(--line); font-size: .93rem; flex-wrap: wrap; }
  .nrow:first-of-type { border-top: none; }
  .nrow b { font-weight: 600; flex: 1 1 14em; }
  .packgrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 10px; }
  .pack { padding: 14px; }
  .pack h3 { margin: 0 0 8px; font-size: .95rem; display: flex; justify-content: space-between; align-items: center; }
  .pack h3 em { font-style: normal; font-size: .75rem; color: var(--muted); background: var(--surface2); border-radius: 99px; padding: 1px 9px; }
  .pack label { display: flex; gap: 10px; align-items: flex-start; padding: 5px 0; font-size: .92rem; cursor: pointer; }
  .pack input { width: 18px; height: 18px; margin-top: 2px; accent-color: var(--green); flex: none; }
  .pack label.on span { color: var(--muted); text-decoration: line-through; }
  .calc { padding: 16px; }
  .cgroup { margin-bottom: 18px; }
  .cgroup:last-child { margin-bottom: 0; }
  .cgroup h4 { margin: 0 0 8px; font-size: .78rem; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; color: var(--muted); }
  .cfields { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; }
  .cf label { display: block; font-size: .8rem; color: var(--muted); margin-bottom: 3px; }
  .cf input { width: 100%; background: var(--surface2); color: var(--text); border: 1px solid var(--line); border-radius: 10px; padding: 9px 10px; font: inherit; font-size: 1rem; }
  .cf input:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
  .presets { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
  .presets button { background: var(--surface2); color: var(--text); border: 1px solid var(--line); border-radius: 99px; padding: 4px 12px; font: inherit; font-size: .8rem; cursor: pointer; }
  .presets button[aria-pressed="true"] { border-color: var(--accent); color: var(--accent); }
  .result { padding: 16px; margin-top: 12px; }
  .rtop { display: flex; gap: 8px 28px; flex-wrap: wrap; align-items: flex-end; }
  .rtop small { display: block; color: var(--muted); font-size: .75rem; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; }
  .big { font-size: 2.3rem; font-weight: 800; letter-spacing: -.02em; line-height: 1.1; }
  .mid { font-size: 1.4rem; font-weight: 700; line-height: 1.2; }
  .stack { display: flex; height: 12px; border-radius: 99px; overflow: hidden; background: var(--line); margin: 14px 0 12px; }
  .stack i { display: block; height: 100%; }
  .tablewrap { overflow-x: auto; }
  table.cost { width: 100%; border-collapse: collapse; font-size: .88rem; }
  .cost th, .cost td { text-align: right; padding: 8px 6px; border-bottom: 1px solid var(--line); vertical-align: top; }
  .cost th:first-child, .cost td:first-child { text-align: left; }
  .cost th { color: var(--muted); font-weight: 600; font-size: .72rem; text-transform: uppercase; letter-spacing: .06em; }
  .cost td small { display: block; color: var(--muted); font-size: .76rem; }
  .cost .dotc { display: inline-block; width: 9px; height: 9px; border-radius: 50%; margin-right: 7px; }
  .cost tfoot td { font-weight: 700; border-bottom: none; }
  .facts4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 8px; margin-top: 14px; }
  .facts4 div { background: var(--surface2); border: 1px solid var(--line); border-radius: 10px; padding: 8px 12px; font-size: .86rem; }
  .facts4 b { display: block; font-size: 1.05rem; }
  @media (max-width: 480px) { #map { height: 400px; } .progress { grid-template-columns: 1fr; gap: 10px; } }
  @media print { body { background: #fff; color: #000; } nav, .tools { display: none; } .card, .task, .route { background: #fff; border-color: #bbb; } }

  /* ================= Der Winterabgang: app-schil, alles in één scherm ================= */
  html, body { height: 100%; }
  body { display: flex; flex-direction: column; height: 100vh; height: 100dvh; overflow: hidden; margin: 0;
    background:
      radial-gradient(1100px 560px at 12% -12%, rgba(110,168,254,.24), transparent 60%),
      radial-gradient(900px 480px at 105% 0%, rgba(60,199,192,.17), transparent 55%),
      radial-gradient(800px 560px at 50% 125%, rgba(197,139,255,.14), transparent 60%), #070a10; }
  #snow { position: fixed; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 30; opacity: .75; }

  .hero { position: relative; flex: none; border: 0; background: none; padding: 0; overflow: hidden; }
  .hero .ridge { position: absolute; left: 0; right: 0; bottom: 0; width: 100%; height: 70%; opacity: .9; pointer-events: none; }
  .heroin { position: relative; max-width: 980px; margin: 0 auto; padding: 14px 16px 18px; display: flex; align-items: flex-end; justify-content: space-between; gap: 12px; }
  .hero .eyebrow { font-size: .66rem; letter-spacing: .22em; color: #8fc1ff; }
  .hero h1 { margin: 2px 0 0; font-family: ui-serif, "Iowan Old Style", "Palatino Linotype", Georgia, serif; font-weight: 800; font-style: italic; letter-spacing: -.02em; line-height: 1.02;
    font-size: clamp(1.9rem, 7.4vw, 3rem); background: linear-gradient(95deg, #ffffff 10%, #cfe6ff 45%, #7fb6ff 80%, #3cc7c0); -webkit-background-clip: text; background-clip: text; color: transparent; text-shadow: 0 0 30px rgba(110,168,254,.25); }
  .hero .yr { margin-top: 3px; font-size: .78rem; font-weight: 700; letter-spacing: .28em; text-transform: uppercase; color: #aebccd; }
  .hero .yr b { color: #f5c451; font-weight: 800; }
  .pill.cd { flex: none; position: relative; background: linear-gradient(135deg, rgba(240,160,48,.22), rgba(229,72,77,.18)); border: 1px solid rgba(240,160,48,.5); color: #ffd9a0; font-weight: 700; font-size: .78rem; padding: 6px 12px; box-shadow: 0 6px 20px rgba(240,160,48,.18); }

  main#stage { flex: 1; min-height: 0; width: 100%; max-width: 980px; margin: 0 auto; padding: 0 14px; position: relative; z-index: 1; }
  #stage > section { display: none; padding: 0; height: 100%; min-height: 0; flex-direction: column; }
  #stage > section.active { display: flex; animation: panelIn .38s cubic-bezier(.2,.8,.2,1); }
  @keyframes panelIn { from { opacity: 0; transform: translateY(10px) scale(.992); } to { opacity: 1; transform: none; } }

  .sechead { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin: 2px 0 8px; min-height: 40px; flex: none; }
  .sechead h2 { font-size: 1.15rem; margin: 0; letter-spacing: -.01em; }
  .sechead .lead { margin: 2px 0 0; font-size: .8rem; line-height: 1.35; }
  #kaart .lead { display: none; }
  @media (max-height: 780px) { .lead { display: none; } }
  .pager { display: flex; align-items: center; gap: 8px; flex: none; }
  .pager button { width: 40px; height: 40px; border-radius: 12px; border: 1px solid rgba(255,255,255,.12); background: rgba(255,255,255,.06); color: var(--text); cursor: pointer; display: grid; place-items: center; transition: transform .15s, background .15s; }
  .pager button:hover:not(:disabled) { background: rgba(110,168,254,.2); } .pager button:active:not(:disabled) { transform: scale(.92); }
  .pager button:disabled { opacity: .3; cursor: default; }
  .pager svg { width: 18px; height: 18px; stroke: currentColor; fill: none; stroke-width: 2.4; stroke-linecap: round; stroke-linejoin: round; }
  .pager span { font-size: .8rem; font-weight: 700; color: var(--muted); min-width: 3.2em; text-align: center; font-variant-numeric: tabular-nums; }

  .pg { position: relative; flex: 1; min-height: 0; }
  .pgin { position: absolute; inset: 0; overflow: hidden; column-count: 1; column-gap: 28px; column-fill: auto; touch-action: pan-y; padding-bottom: 2px; }
  @media (min-width: 860px) { .pgin { column-count: 2; } }
  .pgin > * { margin-top: 0; }
  .pgin .card, .pgin .task, .pgin .fact, .pgin .area, .pgin .trip, .pgin .nrow, .pgin li, .pgin .cgroup, .pgin .pack label, .pgin .warn, .pgin tr { break-inside: avoid; }
  .pgin .pack, .pgin .route, .pgin .calc, .pgin .result, .pgin .next { break-inside: auto; box-decoration-break: clone; -webkit-box-decoration-break: clone; }
  .pgin h3, .pgin h4 { break-after: avoid; }
  .pgin .facts, .pgin .areas, .pgin .packgrid, .pgin .trips { display: block; }
  .pgin .fact, .pgin .area, .pgin .pack { margin-bottom: 10px; }
  .pgin .group:first-child { margin-top: 0; }
  .pgin .group { margin-top: 14px; }
  .pgin .hotel, .pgin .next { margin-top: 0; margin-bottom: 10px; }
  .pgin .pills { margin: 0 0 10px; }
  .pgin .route { margin-bottom: 12px; }

  .card { background: linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.012)), rgba(16,22,31,.78); border: 1px solid rgba(255,255,255,.085); box-shadow: 0 10px 28px rgba(0,0,0,.28), inset 0 1px 0 rgba(255,255,255,.06); }
  .task { background: linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.01)), rgba(16,22,31,.78); border-color: rgba(255,255,255,.08); }
  .fact strong { font-size: 1.05rem; }
  .fact { position: relative; overflow: hidden; }
  .fact::after { content: ""; position: absolute; right: -30px; top: -30px; width: 90px; height: 90px; border-radius: 50%; background: radial-gradient(circle, rgba(110,168,254,.22), transparent 70%); }
  .progress { padding: 10px 14px; margin-bottom: 8px; flex: none; gap: 12px; }
  .pct { font-size: 1.6rem; background: linear-gradient(120deg, #fff, #8fc1ff); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .tools { flex: none; margin-bottom: 8px; }
  .tools button { padding: 5px 12px; }
  .btn { background: linear-gradient(135deg, #6ea8fe, #3cc7c0); }
  .pills { display: flex; flex-wrap: wrap; gap: 8px; }

  /* Kaart vult het scherm */
  #kaart .mapcard { flex: 1; min-height: 0; display: flex; flex-direction: column; padding: 8px; }
  #kaart .chips { flex: none; flex-wrap: nowrap; overflow-x: auto; scrollbar-width: none; margin-bottom: 8px; padding-bottom: 2px; }
  #kaart .chips::-webkit-scrollbar { display: none; }
  #kaart .chips button { flex: none; padding: 6px 12px; font-size: .8rem; }
  #kaart .mapwrap { flex: 1; min-height: 0; }
  #map { height: 100%; }
  #kaart .mapinfo { flex: none; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 5px; margin-top: 8px; }
  #kaart .mrow { padding: 5px 10px; font-size: .78rem; gap: 8px; flex-wrap: nowrap; }
  #kaart .mrow b { min-width: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 11em; }
  #kaart .mrow span { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  #kaart .trips { display: none; }
  details.mapnote { flex: none; margin-top: 6px; } details.mapnote .note { margin: 4px 2px 0; }
  details.mapnote summary { font-size: .76rem; color: var(--muted); }

  /* Tabbalk */
  .tabbar { flex: none; position: relative; z-index: 40; display: flex; gap: 2px; padding: 6px 8px calc(6px + env(safe-area-inset-bottom)); background: rgba(8,11,17,.88); backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); border-top: 1px solid rgba(255,255,255,.09); }
  .tabbar .in { display: flex; gap: 2px; width: 100%; max-width: 980px; margin: 0 auto; }
  .tab { flex: 1; min-width: 0; background: none; border: 0; color: var(--muted); font: inherit; font-size: .64rem; font-weight: 700; letter-spacing: .02em; display: flex; flex-direction: column; align-items: center; gap: 3px; padding: 2px 0; cursor: pointer; position: relative; }
  .tab .ic { width: 44px; height: 30px; border-radius: 15px; display: grid; place-items: center; transition: background .25s, box-shadow .25s, transform .2s, color .2s; }
  .tab svg { width: 21px; height: 21px; stroke: currentColor; fill: none; stroke-width: 1.9; stroke-linecap: round; stroke-linejoin: round; }
  .tab:hover .ic { background: rgba(255,255,255,.07); }
  .tab[aria-selected="true"] { color: #fff; }
  .tab[aria-selected="true"] .ic { background: linear-gradient(135deg, #6ea8fe, #3cc7c0); color: #06101c; box-shadow: 0 6px 18px rgba(110,168,254,.45); transform: translateY(-2px); }
  .tab .bdg { position: absolute; top: -1px; left: calc(50% + 8px); min-width: 16px; height: 16px; border-radius: 8px; background: var(--red); color: #fff; font-size: .62rem; display: none; place-items: center; padding: 0 4px; box-shadow: 0 0 0 2px #080b11; }
  .tab .bdg.o { background: var(--orange); color: #1a1100; }
  @media (min-width: 700px) { .tab { font-size: .76rem; } .tab svg { width: 22px; height: 22px; } }
  @media (max-width: 380px) { .tab { font-size: .58rem; } .tab .ic { width: 38px; } }

  @media (max-width: 520px) {
    .heroin { padding: 10px 14px 14px; }
    .hero .eyebrow { font-size: .6rem; letter-spacing: .16em; white-space: nowrap; }
    .hero .hs { display: none; }
    .hero h1 { font-size: 1.85rem; }
    .hero .yr { font-size: .7rem; }
    .pill.cd { position: absolute; right: 14px; top: 10px; padding: 3px 9px; font-size: .68rem; }
    .heroin { display: block; }
    .progress { padding: 8px 12px; margin-bottom: 6px; } .progress .stats { display: none; } .pct { font-size: 1.35rem; min-width: 3ch; }
    .progress .bar { margin-top: 4px !important; height: 8px; }
    .tools { margin-bottom: 6px; } .tools button { padding: 4px 11px; font-size: .8rem; }
    .pgin .pills .pill:nth-child(n+3) { display: none; }
    .pgin .facts { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 8px; }
    .pgin .fact { padding: 10px; margin: 0; } .fact strong { font-size: .9rem; } .fact span { font-size: .76rem; } .fact small { font-size: .64rem; }
    .task { padding: 9px 11px; margin-bottom: 6px; } .title { font-size: .93rem; line-height: 1.3; } .meta { margin-top: 4px; }
    .group h3 { margin-bottom: 6px; }
    .sechead { margin-bottom: 6px; min-height: 36px; } .pager button { width: 36px; height: 36px; }
  }

  /* Binnen een tab gewoon omlaag scrollen; de pagina zelf blijft staan */
  .pgin { column-count: auto !important; column-width: auto !important; overflow-x: hidden; overflow-y: auto; -webkit-overflow-scrolling: touch; overscroll-behavior: contain; scrollbar-width: thin; scrollbar-color: rgba(255,255,255,.25) transparent; padding: 0 2px 24px 0; touch-action: pan-y; }
  .pager { display: none !important; }
  .pgin .facts { display: grid !important; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 10px; margin-bottom: 10px; }
  .pgin .areas { display: grid !important; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 10px; }
  .pgin .packgrid { display: grid !important; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 10px; }
  .pgin .fact, .pgin .area, .pgin .pack { margin-bottom: 0; }
  @media (max-width: 520px) { .pgin .facts { grid-template-columns: 1fr 1fr; gap: 8px; } }
  @media (prefers-reduced-motion: reduce) { #stage > section.active { animation: none; } }
</style>
</head>
<body>

<canvas id="snow" aria-hidden="true"></canvas>

<header class="hero">
  <svg class="ridge" viewBox="0 0 1000 200" preserveAspectRatio="none" aria-hidden="true">
    <defs><linearGradient id="rg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#6ea8fe" stop-opacity=".30"/><stop offset="1" stop-color="#6ea8fe" stop-opacity="0"/></linearGradient>
    <linearGradient id="rg2" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#3cc7c0" stop-opacity=".20"/><stop offset="1" stop-color="#3cc7c0" stop-opacity="0"/></linearGradient></defs>
    <path d="M0 200V120l70-50 55 38 85-80 70 66 60-40 90 90 80-70 70 52 95-96 85 78 80-44 60 36V200z" fill="url(#rg2)"/>
    <path d="M0 200V150l90-60 60 44 100-96 75 70 70-34 95 72 90-82 80 60 110-92 90 84 90-48V200z" fill="url(#rg)"/>
  </svg>
  <div class="heroin">
    <div>
      <div class="eyebrow">Skireis · St. Jakob<span class="hs"> in Defereggen</span></div>
      <h1>Der Winterabgang</h1>
      <div class="yr"><b>2026</b> – <b>2027</b></div>
    </div>
    <span class="pill cd" id="countdown"></span>
  </div>
</header>

<main class="wrap" id="stage">

  <section id="overzicht">
    <h2>Overzicht</h2>
    <p class="lead">De planning van heen tot terug.</p>
    <div class="pills">
      <span class="pill"><b>Hotel</b> Mühlenhof</span>
      <span class="pill"><b>Met</b> Sam, Tessa, Jiske en Joep</span>
      <span class="pill"><b>Auto</b> Peugeot 3008 PHEV</span>
      <span class="pill"><b>25 dec</b> t/m <b>2 jan</b></span>
    </div>
    <div class="facts">
      <div class="card fact"><small>Heen</small><strong>25-12, 20:30 tot 21:00</strong><span>Almelo, daarna Oldenzaal (Jiske en Tessa)</span></div>
      <div class="card fact"><small>Aankomst</small><strong>26-12 in de ochtend</strong><span>Direct skiën</span></div>
      <div class="card fact"><small>Terug dames</small><strong>30-12</strong><span>Met de vader van Joep</span></div>
      <div class="card fact"><small>Terug Sam, Cas, Joep</small><strong>2-1 's ochtends</strong><span>Joep in Arnhem, dan Almelo</span></div>
    </div>
    <div class="card next" id="nextCard">
      <h4>Eerstvolgende taken</h4>
      <div id="nextList"></div>
    </div>
    <div class="card hotel">
      <div><b>Hotel Mühlenhof</b><span>Dorf 45, St. Jakob in Defereggen</span></div>
      <a class="btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/M%C3%BChlenhof,+Dorf+45,+St.+Jakob+in+Defereggen,+Austria">Open in Google Maps</a>
    </div>
    <p class="note">Vinkjes worden alleen in deze browser onthouden. Oranje = deadline binnen 2 dagen, rood = deadline voorbij.</p>
  </section>

  <section id="planner">
    <h2>Planner</h2>
    <p class="lead">Vink af wat klaar is. Klik op een taak voor de details.</p>

    <div class="card progress">
      <div class="pct" id="pPct">0%</div>
      <div>
        <div><b id="pCount">0 van 0</b> taken klaar</div>
        <div class="bar" style="margin-top:8px"><i id="pBar"></i></div>
        <div class="stats"><span class="g" id="sDone"></span><span class="o" id="sSoon"></span><span class="r" id="sLate"></span></div>
      </div>
    </div>

    <div class="tools" role="group" aria-label="Filter">
      <button data-f="all" aria-pressed="true">Alles</button>
      <button data-f="open" aria-pressed="false">Nog open</button>
      <button data-f="done" aria-pressed="false">Klaar</button>
      <button class="reset" id="reset">Resetten</button>
    </div>

    <div id="list"></div>
  </section>

  <section id="inpakken">
    <h2>Inpaklijst</h2>
    <p class="lead">Vink af wat er in de tas of de auto zit.</p>
    <div class="card progress" style="margin-bottom:12px">
      <div class="pct" id="kPct">0%</div>
      <div>
        <div><b id="kCount">0 van 0</b> spullen ingepakt</div>
        <div class="bar" style="margin-top:8px"><i id="kBar"></i></div>
      </div>
    </div>
    <div class="packgrid" id="packList"></div>
  </section>

  <section id="kaart">
    <h2>Kaart</h2>
    <p class="lead">Kies een route om hem op de kaart te zien: de heenreis vanaf Almelo, de terugreis via Arnhem en de dagtrips. Sleep om te schuiven, knijp of gebruik + en − om te zoomen.</p>

    <div class="card mapcard">
      <div class="chips" id="mapChips" role="group" aria-label="Kies een route">
        <button data-r="reis" aria-pressed="true">Hele reis</button>
        <button data-r="heen" aria-pressed="false">Heen</button>
        <button data-r="terug" aria-pressed="false">Terug</button>
        <button data-r="dag" aria-pressed="false">Dagtrips</button>
        <button data-r="brunn" aria-pressed="false">Brunnalm</button>
        <button data-r="gerlos" aria-pressed="false">Gerlos</button>
        <button data-r="zinnen" aria-pressed="false">Drei Zinnen</button>
        <button data-r="skiwelt" aria-pressed="false">SkiWelt</button>
        <button data-r="meer" aria-pressed="false">Meer gebieden</button>
      </div>
      <div class="mapwrap">
        <svg id="map" viewBox="0 0 6620 4800" role="img" aria-label="Kaart van Nederland, Duitsland, Oostenrijk en Noord-Italië met de routes"></svg>
        <div class="maplegend" id="mapLegend"></div>
        <div class="mapctl"><button id="mZin" aria-label="Inzoomen">+</button><button id="mZout" aria-label="Uitzoomen">−</button><button id="mFit" aria-label="Alles tonen">⤢</button></div>
        <div class="mapscale" id="mapScale"></div>
      </div>
      <div class="mapinfo" id="mapInfo"></div>
      <details class="mapnote"><summary>Over deze kaart</summary><p class="note">De kaart is volledig ingebouwd en werkt dus ook zonder internet. De lijnen volgen de belangrijkste steden en passen, maar zijn schematisch en niet exact de weg. Als je telefoon of browser verbinding heeft, haalt de kaart de echte route, rijtijd en afstand erbij (OpenStreetMap/OSRM) en zie je "live" bij de route staan. Tijden zonder "live" zijn mijn schattingen. Sneeuw, verkeer en pauzes zijn nooit meegerekend.</p></details>
    </div>

    <div class="trips">
      <div class="card trip" style="border-top-color:var(--r-brunn)">
        <h4>Brunnalm</h4>
        <dl>
          <dt>Rijden</dt><dd data-time="brunn">In St. Jakob zelf</dd>
          <dt>Skipas</dt><dd>Aparte pas, bij de kassa</dd>
          <dt>Parkeren</dt><dd>Gratis, bij de gondel</dd>
        </dl>
      </div>
      <div class="card trip" style="border-top-color:var(--r-gerlos)">
        <h4>Gerlos</h4>
        <dl>
          <dt>Rijden</dt><dd data-time="gerlos">Ca. 2 uur (schatting)</dd>
          <dt>Skipas</dt><dd>Aparte pas, bij de kassa</dd>
          <dt>Tol</dt><dd>Felbertauern, 2 doorritten</dd>
        </dl>
      </div>
      <div class="card trip" style="border-top-color:var(--r-zinnen)">
        <h4>Drei Zinnen</h4>
        <dl>
          <dt>Rijden</dt><dd data-time="zinnen">Ca. 2 uur (schatting)</dd>
          <dt>Skipas</dt><dd>Aparte pas, bij het dalstation</dd>
          <dt>Land</dt><dd>Italië, neem je ID mee</dd>
        </dl>
      </div>
      <div class="card trip" style="border-top-color:var(--r-skiwelt)">
        <h4>SkiWelt</h4>
        <dl>
          <dt>Rijden</dt><dd data-time="skiwelt">Ca. 2 uur 10 (schatting)</dd>
          <dt>Skipas</dt><dd>Aparte pas, bij de kassa</dd>
          <dt>Tol</dt><dd>Felbertauern, 2 doorritten</dd>
        </dl>
      </div>
    </div>
  </section>

  <section id="gebieden">
    <h2>Skigebieden</h2>
    <p class="lead">Jullie plannen vier gebieden. Daaronder staan extra opties vanuit St. Jakob. Pistekilometers komen van de gebiedssites; de rijtijden zijn mijn schattingen, dus check ze in je navigatie. Groen past bij je eisen (max ca. 2 uur rijden, minimaal 60 km piste), oranje zit er net naast en rood past niet.</p>
    <div class="areas">
      <div class="card area pick">
        <h4>SkiWelt Wilder Kaiser-Brixental <small>jullie keuze</small></h4>
        <dl><dt>Piste</dt><dd>275 km, 620 tot 1864 m</dd><dt>Niveau</dt><dd>115 km makkelijk, 121 km gemiddeld, 10 km moeilijk</dd><dt>Rijden</dt><dd>Ca. 2 uur 10 (schatting)</dd><dt>Liften</dt><dd>43 volgens tirol.at</dd></dl>
        <p>Negen dorpen verbonden (Brixen im Thale, Ellmau, Going, Hopfgarten, Itter, Scheffau, Söll, Westendorf). Veel brede, makkelijke tot gemiddelde pistes. Als je op de heenreis door het Brixental rijdt, kun je er nog dichterbij komen.</p>
        <span class="tag">Net boven 2 uur</span>
      </div>
      <div class="card area g">
        <h4>KitzSki Kitzbühel <small>188 km</small></h4>
        <dl><dt>Piste</dt><dd>188 km plus 45 km skiroutes</dd><dt>Niveau</dt><dd>102 km makkelijk, 66 gemiddeld, 20 moeilijk</dd><dt>Rijden</dt><dd>Ca. 1 uur 45 (schatting)</dd></dl>
        <p>Groot, mooi gebied met onder andere de Streif. Ligt aan de weg van de Felbertauern naar het noorden, dus goed te combineren met SkiWelt.</p>
        <span class="tag">Past bij je eisen</span>
      </div>
      <div class="card area g">
        <h4>Zell am See-Kaprun <small>138 km</small></h4>
        <dl><dt>Piste</dt><dd>Schmittenhöhe 77 km plus Kitzsteinhorn 61 km</dd><dt>Rijden</dt><dd>Ca. 2 uur (schatting)</dd></dl>
        <p>Twee gebieden bij elkaar. De Schmittenhöhe is breed en gemiddeld, de Kitzsteinhorn is hoger en sneeuwzekerder.</p>
        <span class="tag">Net binnen 2 uur</span>
      </div>
      <div class="card area o">
        <h4>Skicircus Saalbach <small>groot</small></h4>
        <dl><dt>Piste</dt><dd>Ca. 270 km (mijn eigen berekening uit de Ski ALPIN CARD, niet officieel)</dd><dt>Rijden</dt><dd>Ca. 2 uur 15 (schatting)</dd></dl>
        <p>Een van de grootste gebieden van Oostenrijk, maar ook op eigen houtje een stuk verder rijden.</p>
        <span class="tag">Boven je max</span>
      </div>
      <div class="card area o">
        <h4>Kronplatz <small>125 km</small></h4>
        <dl><dt>Piste</dt><dd>125 km, 973 tot 2275 m</dd><dt>Niveau</dt><dd>60 km makkelijk, 36 gemiddeld, 29 moeilijk</dd><dt>Rijden</dt><dd>Ca. 2 uur 15 (schatting)</dd></dl>
        <p>Brede, goed geprepareerde pistes met zicht op de Dolomieten. In Italië, dus neem je ID mee.</p>
        <span class="tag">Boven je max</span>
      </div>
      <div class="card area o">
        <h4>Kals-Matrei <small>ca. 47 km</small></h4>
        <dl><dt>Piste</dt><dd>Ca. 47 km (uit mijn eerdere zoekresultaat)</dd><dt>Rijden</dt><dd>Ca. 50 minuten (schatting)</dd></dl>
        <p>Dichtbij en rustig, maar kleiner dan je minimum van 60 km.</p>
        <span class="tag">Te klein voor je eis</span>
      </div>
      <div class="card area r">
        <h4>Lienz (Zettersfeld en Hochstein) <small>ca. 37 km</small></h4>
        <dl><dt>Piste</dt><dd>Ca. 37 km (uit mijn eerdere zoekresultaat)</dd><dt>Rijden</dt><dd>Ca. 1 uur (schatting)</dd></dl>
        <p>Handig als reserve bij slecht weer of een rustige dag, maar klein.</p>
        <span class="tag">Te klein voor je eis</span>
      </div>
    </div>
    <p class="src">Bronnen: <a href="https://www.tirol.at/reisefuehrer/sport/skifahren/skigebiete/a-skiwelt-wilder-kaiser-brixental" target="_blank" rel="noopener">tirol.at SkiWelt</a>, <a href="https://www.zellamsee-kaprun.com" target="_blank" rel="noopener">Zell am See-Kaprun</a>, <a href="https://www.skiresort.com" target="_blank" rel="noopener">skiresort.com</a> (KitzSki en Kronplatz).</p>
  </section>

  <section id="kosten">
    <h2>Kosten</h2>
    <p class="lead">Brandstof en tol voor de hele reis. Pas de getallen aan, dan rekent het totaal direct mee.</p>

    <div class="card calc" id="calcIn"></div>

    <div class="card result" id="calcOut"></div>

    <p class="note">Prijzen per liter van 14 tot 16 december 2026: Nederland €2,082 en Duitsland €1,925 (<a href="https://www.fuel-prices.eu/nl/" target="_blank" rel="noopener">fuel-prices.eu</a>, Super E10 volgens <a href="https://www.adac.de/news/aktueller-spritpreis/?embed=true" target="_blank" rel="noopener">ADAC</a> €1,842) en Oostenrijk €1,635 (<a href="https://www.wko.at/industrie/energierohstoff-kraftstoff/kraftstoffpreise" target="_blank" rel="noopener">WKO</a>, Eurosuper 95). Het verbruik van 8,0 l/100 km is mijn eigen aanname voor een plug-in hybride met lege accu, dakkoffer, vier personen en bergwegen. Pas het aan op wat jouw auto werkelijk gebruikt. De afstanden komen van de routeplanner op de kaart. Stroom voor het laden van de accu en parkeerkosten zijn niet meegerekend.</p>
  </section>

  <section id="routes">
    <h2>Routes</h2>
    <p class="lead">Tijden en afstanden met "ca." zijn mijn schattingen. Check ze in je navigatie en kijk op de dag zelf naar wegstatus en sneeuw.</p>

    <div class="card route" style="border-left-color:var(--r-heen)">
      <h3>Heen: Almelo → Oldenzaal → St. Jakob</h3>
      <div class="tags"><span class="chip" data-time="heen">Ca. 1050 km · ca. 11 uur rijden</span><span class="chip">Tol: Felbertauern</span></div>
      <ol>
        <li>Almelo → Oldenzaal: Jiske en Tessa ophalen.</li>
        <li>Door Duitsland richting München, dan de A8 richting Salzburg tot de grens bij Kufstein.</li>
        <li>Afrit Kufstein Süd, dan de borden volgen naar de Felbertauernstraße via Kitzbühel en Mittersill.</li>
        <li>Door de Felbertauerntunnel (tol) naar Oost-Tirol en bij Matrei/Huben het Defereggental in.</li>
        <li>Door naar St. Jakob, hotel Mühlenhof (Dorf 45).</li>
      </ol>
      <p>Vertrek rond 20:30 tot 21:00 uit Almelo en ca. 21:15 tot 21:30 in Oldenzaal. Reken op aankomst tussen ca. 09:00 en 11:00 op 26-12, afhankelijk van pauzes, tankstops en verkeer.</p>
      <div class="warn"><b>Tol:</b> Felbertauerntunnel voor een personenauto €13,50 per doorrit (tarief van de Osttirol-site, check het actuele tarief). Een ADAC-voorverkoopkaart voor 2 doorritten kost €24,00 en is 2 jaar geldig. Wegenwacht Felbertauern, 24 uur: +43 4875 880611.</div>
      <a class="btn" data-gmap="heen" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/Almelo,+Netherlands/Oldenzaal,+Netherlands/Munich,+Germany/Kitzb%C3%BChel,+Austria/Mittersill,+Austria/St.+Jakob+in+Defereggen,+Austria">Open in Google Maps</a>
    </div>

    <div class="card route" style="border-left-color:var(--r-brunn)">
      <h3>Brunnalm, St. Jakob in Defereggen</h3>
      <ul>
        <li>Dalstation Brunnalmbahn: Außerrotte 33, 9963 St. Jakob in Defereggen.</li>
        <li>Gratis parkeren op een geasfalteerde parkeerplaats direct bij de gondel, meestal genoeg ruimte.</li>
        <li>Skipas koop je bij de kassa. Dit is je eerste skidag: rij na aankomst eerst langs de verhuur.</li>
        <li>Check in Maps hoe ver het dalstation van het hotel ligt.</li>
      </ul>
      <div class="warn">Het is een bergweg met flinke stijging en soms zijn sneeuwkettingen nodig. De weg eindigt in de winter aan het einde van het dal.</div>
      <a class="btn" data-gmap="brunn" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/St.+Jakob+in+Defereggen,+Austria/Brunnalmbahn,+St.+Jakob+in+Defereggen,+Austria">Open in Google Maps</a>
    </div>

    <div class="card route" style="border-left-color:var(--r-gerlos)">
      <h3>Gerlos (Zillertal Arena)</h3>
      <div class="tags"><span class="chip" data-time="gerlos">Ca. 2 uur rijden</span><span class="chip">Tol: Felbertauern</span></div>
      <ol>
        <li>St. Jakob → Huben/Matrei, door het Defereggental.</li>
        <li>Felbertauerntunnel (tol) naar Mittersill.</li>
        <li>Bij Mittersill de B165 Gerlosstraße over de Gerlospas naar Gerlos.</li>
      </ol>
      <ul>
        <li>Parkeren bij de liften: Isskogelbahn Gerlos, Gerlos Dorfbahn of de Tennishalle.</li>
        <li>Skipas voor de Zillertal Arena koop je bij de kassa van het gebied.</li>
      </ul>
      <div class="warn">De Zillertal Arena-site meldt dat de B165 tolplichtig is vanuit Salzburg, maar noemt geen bedrag. Check in je navigatie of er tol op jullie traject zit.</div>
      <a class="btn" data-gmap="gerlos" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/St.+Jakob+in+Defereggen,+Austria/Mittersill,+Austria/Isskogelbahn,+Gerlos,+Austria">Open in Google Maps</a>
    </div>

    <div class="card route" style="border-left-color:var(--r-zinnen)">
      <h3>Drei Zinnen Dolomiten (Sexten, Italië)</h3>
      <div class="tags"><span class="chip" data-time="zinnen">Ca. 2 uur rijden</span><span class="chip">Via Italië</span></div>
      <ol>
        <li>St. Jakob → Huben/Matrei → Lienz.</li>
        <li>Lienz → Sillian → de grens over bij Innichen (Italië).</li>
        <li>Door het Pustertal naar Sexten of Moos, naar het dalstation van je keuze.</li>
      </ol>
      <div class="warn stop"><b>Niet via de Staller Sattel (Antholz):</b> die pas is in de winter gesloten.</div>
      <ul>
        <li>Dalstations: Helmjet Sexten, Vierschach-Helm, Bad Moos-Rotwandwiesen, Signaue (Alpe Nemes) en Kreuzbergpass.</li>
        <li>Bij de dalstations is volop gratis parkeerruimte. Soms zijn sneeuwkettingen nodig.</li>
        <li>Skipas koop je bij het dalstation.</li>
        <li>Neem je ID mee, want je rijdt Italië in.</li>
      </ul>
      <div class="warn">In Zuid-Tirol geldt in de winter volgens mijn kennis een winteruitrustingsplicht (winterbanden of kettingen aan boord), in elk geval van 15 november tot 15 april. Check dit nog even.</div>
      <a class="btn" data-gmap="zinnen" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/St.+Jakob+in+Defereggen,+Austria/Lienz,+Austria/Sillian,+Austria/Helmjet,+Sexten,+Italy">Open in Google Maps</a>
    </div>

    <div class="card route" style="border-left-color:var(--r-skiwelt)">
      <h3>SkiWelt Wilder Kaiser-Brixental</h3>
      <div class="tags"><span class="chip" data-time="skiwelt">Ca. 2 uur 10 rijden</span><span class="chip">Tol: Felbertauern</span></div>
      <ol>
        <li>St. Jakob → Huben/Matrei → Felbertauerntunnel (tol) → Mittersill.</li>
        <li>Over de Pass Thurn naar Kitzbühel.</li>
        <li>Door het Brixental (Kirchberg) naar Brixen im Thale of Westendorf, of verder naar Söll, Ellmau of Going. Kies het dorp met de dalstation die het beste past bij de pistes die je wilt.</li>
      </ol>
      <ul><li>Skipas koop je bij de kassa. Volgens tirol.at is ook de Snow Card Tirol geldig.</li><li>Het gebied heeft nachtskiën en veel brede pistes. Check van tevoren welke liften open zijn.</li></ul>
      <a class="btn" data-gmap="skiwelt" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/St.+Jakob+in+Defereggen,+Austria/Mittersill,+Austria/Kitzb%C3%BChel,+Austria/Brixen+im+Thale,+Austria">Open in Google Maps</a>
    </div>

    <div class="card route" style="border-left-color:var(--r-terug)">
      <h3>Terug: St. Jakob → Arnhem → Almelo (2-1 's ochtends)</h3>
      <div class="tags"><span class="chip">Ca. 11 uur tot Arnhem</span><span class="chip">Daarna ca. 1 uur naar Almelo</span></div>
      <ol>
        <li>Zelfde route terug door de Alpen: Defereggental → Felbertauerntunnel (tol) → Mittersill → Kitzbühel → Kufstein.</li>
        <li>Door Duitsland naar Arnhem: via München en Nürnberg, dan Würzburg, Frankfurt en Keulen. Joep afzetten in Arnhem.</li>
        <li>Van Arnhem door naar Almelo.</li>
      </ol>
      <p>Jiske en Tessa gaan al op 30-12 terug met de vader van Joep.</p>
      <a class="btn" data-gmap="terug" target="_blank" rel="noopener" href="https://www.google.com/maps/dir/St.+Jakob+in+Defereggen,+Austria/Mittersill,+Austria/Kitzb%C3%BChel,+Austria/Munich,+Germany/Frankfurt,+Germany/Cologne,+Germany/Arnhem,+Netherlands/Almelo,+Netherlands">Open in Google Maps</a>
    </div>

    <p class="src">Bronnen: <a href="https://www.felbertauernstrasse.at/en/getting-here/" target="_blank" rel="noopener">Felbertauernstraße</a>, <a href="https://www.osttirol.com/en/mobility/getting-around-in-osttirol/tolls-and-parking-fees" target="_blank" rel="noopener">Osttirol tol en parkeren</a>, <a href="https://www.skiresort.com/en/ski-resort/st-jakob-im-defereggental-brunnalm/arrival-car/" target="_blank" rel="noopener">Brunnalm aanrijden</a>, <a href="https://www.zillertalarena.com/en/gerlos/winter/anreise.html" target="_blank" rel="noopener">Zillertal Arena Gerlos</a>, <a href="https://www.skiresort.com/en/ski-resort/3-zinnen-dolomites-helm-stiergarten-rotwand-kreuzbergpass/arrival-car/" target="_blank" rel="noopener">Drei Zinnen aanrijden</a>.</p>
  </section>

</main>

<script>
/* ------------------------------ Taken ------------------------------ */
const TASKS = [
  {g:"Nu regelen", id:"huur", t:"Ski's huren voor Jiske en Cas reserveren", due:"2026-12-21", who:"Cas", note:"In de kerstweek kan de verhuur vol zitten, dus reserveer vooraf bij een verhuur in St. Jakob (of vraag het hotel). Geef schoenmaat, lengte, gewicht en niveau door, en vraag of skischoenen en helm erbij kunnen. Vraag meteen of je de ski's van Cas na afloop kunt overnemen of overkopen."},
  {g:"Nu regelen", id:"verz", t:"Verzekeringen checken: reis, wintersport, ziektekosten", due:"2026-12-21", who:"Iedereen", note:"Check of jullie reisverzekering wintersport dekt (pistehulp en berghulp, medische kosten, gehuurde ski's). Zo niet, sluit er voor 25-12 een af. Neem de Europese zorgpas (EHIC, achterop de zorgpas) of je zorgpas mee en check of de pechhulp voor de auto in Oostenrijk geldt."},

  {g:"Nu regelen", id:"idcheck", t:"ID-kaart of paspoort controleren", due:"2026-12-21", who:"Iedereen", note:"Check of iedereens ID-kaart of paspoort nog geldig is. Je hebt het nodig voor Italië (Drei Zinnen) en voor een eventuele grenscontrole."},

  {g:"Auto en spullen", id:"koffer", t:"Dakkoffer op de auto monteren", due:"2026-12-21", who:"Cas", note:"Check de maximale dakbelasting (in het instructieboekje), of de koffer lang genoeg is voor de ski's en de hoogte voor parkeergarages. Met dakkoffer is het verbruik hoger en veel koffers hebben een maximumsnelheid (vaak rond 130 km/u)."},
  {g:"Auto en spullen", id:"banden", t:"Banden en sneeuwkettingen checken", due:"2026-12-23", who:"Cas", note:"Check profiel en bandenspanning en of de kettingen passen op jullie bandmaat. Leg ze thuis een keer aan, dat is makkelijker dan in de sneeuw."},
  {g:"Auto en spullen", id:"skis", t:"Ski's van Sam en Tessa ophalen en op de auto passen", due:"2026-12-22", who:"Cas", note:"De dakkoffer zit er dan al op, dus je ziet meteen of alles past: ski's, stokken en tassen. Spreek de ophaaltijd af met Sam en Tessa."},
  {g:"Auto en spullen", id:"verpl", t:"Verplichte spullen in de auto: EHBO, gevarendriehoek, hesje", due:"2026-12-23", who:"Cas", note:"Check dat ze er allemaal in liggen voordat je vertrekt."},
  {g:"Auto en spullen", id:"boodschap", t:"Boodschappen doen voor vertrek", due:"2026-12-24", who:"Iedereen", note:"Jullie doen zelf de boodschappen. In Oostenrijk zijn winkels normaal gesproken dicht op feestdagen en zondagen. Dat zijn 26-12 (zaterdag), 27-12 (zondag) en 1-1, dus check dit en de openingstijden bij het hotel. Doe de boodschappen daarom voor vertrek in Nederland: eten, drinken en ontbijt voor in elk geval 26-12 en 27-12."},
  {g:"Auto en spullen", id:"route", t:"Route heen doornemen en tol regelen", due:"2026-12-24", who:"Sam", note:"Zie de kaart en de routes onderaan. De Felbertauerntunnel kost volgens de Osttirol-site €13,50 per doorrit voor een personenauto (check het actuele tarief). Een ADAC-voorverkoopkaart voor 2 doorritten kost €24,00 en is 2 jaar geldig, dus goedkoper dan 2× betalen. Check de wegstatus en de sneeuwvoorspelling voor de rit. De brandstofkosten staan onder het kopje Kosten."},
  {g:"Auto en spullen", id:"italie", t:"Winteruitrusting en ID checken voor Drei Zinnen", due:"2026-12-24", who:"Cas", note:"Drei Zinnen ligt in Italië. In Zuid-Tirol geldt in de winter een winteruitrustingsplicht (check de actuele regels), en neem je ID mee. Rij niet via de Staller Sattel, want die is in de winter gesloten."},
  {g:"Auto en spullen", id:"autopap", t:"Autopapieren en onderhoud checken", due:"2026-12-23", who:"Cas", note:"Kentekenbewijs en verzekeringsbewijs in de auto, APK-datum, olie, ruitenwissers, verlichting en bandenspanning (met een volle auto en dakkoffer is een hogere spanning vaak nodig, zie het instructieboekje)."},
  {g:"Auto en spullen", id:"geld", t:"Betaalpas en creditcard checken voor het buitenland", due:"2026-12-23", who:"Iedereen", note:"Check of je pas niet verloopt, of de limiet genoeg is en of betalen in het buitenland aan staat. Neem een tweede kaart en wat contant geld mee, want niet elke hut of parkeerautomaat neemt een pinpas."},
  {g:"Auto en spullen", id:"data", t:"Mobiele data en offline kaarten regelen", due:"2026-12-24", who:"Iedereen", note:"In de EU werkt je abonnement normaal zonder extra kosten, maar check de fair-use-limiet. Download offline kaarten van Oostenrijk en Zuid-Tirol in Google Maps, want in het dal en rond de Felbertauern kan het bereik wegvallen."},
  {g:"Auto en spullen", id:"polis", t:"Polisnummers en noodnummers in je telefoon zetten", due:"2026-12-24", who:"Iedereen", note:"Zet de polisnummers van de reis- en autoverzekering, het alarmnummer van de verzekeraar en 112 in je telefoon. Maak een foto van je ID en zorgpas."},
  {g:"Auto en spullen", id:"medic", t:"EHBO-spullen en eigen medicijnen inpakken", due:"2026-12-24", who:"Iedereen", note:"Pijnstillers, pleisters en blarenpleisters, zonnebrand en wat je zelf nodig hebt."},
  {g:"Auto en spullen", id:"pak", t:"Eigen spullen inpakken", due:"2026-12-24", who:"Cas", note:"Gebruik de inpaklijst hieronder en vink af wat er al in je tas zit."},
  {g:"Auto en spullen", id:"oldenzaal", t:"Ophaaltijd in Oldenzaal afstemmen met Jiske en Tessa", due:"2026-12-24", who:"Cas", note:"Jullie vertrekken rond 20:30 tot 21:00 uit Almelo, dus zeg dat jullie er ca. 21:15 tot 21:30 zijn (mijn schatting, check het zelf). Vraag hoeveel bagage ze meenemen, zodat je de auto kunt indelen."},

  {g:"Vertrekdag 25-12", id:"laden", t:"Accu volladen voor vertrek", due:"2026-12-25", who:"Cas", note:"Zo begin je de reis met een volle accu en rijd je de eerste kilometers elektrisch. Tank pas na de grens (zie Kosten)."},
  {g:"Vertrekdag 25-12", id:"inladen", t:"Auto inladen", due:"2026-12-25", who:"Sam en Cas", note:"Ski's en grote tassen in de dakkoffer, kleine tassen binnen. Jullie gaan direct skiën, dus zet skikleding, skischoenen, helm en bril in een tas binnen handbereik en niet onderin de koffer. Houd ook een tas met snacks, drinken, laders en een jas bij de hand."},
  {g:"Vertrekdag 25-12", id:"slapen", t:"Overdag uitslapen voor de nachtrit", due:"2026-12-25", who:"Sam en Cas", note:"Jullie rijden 's nachts, dus probeer op 25-12 overdag een paar uur te slapen. Drink niet te veel koffie en neem bij vermoeidheid direct een pauze."},
  {g:"Vertrekdag 25-12", id:"thuis", t:"Thuis regelen voor vertrek", due:"2026-12-25", who:"Iedereen", note:"Deuren en ramen dicht, verwarming lager, afval buiten en zorg dat iemand thuis weet wanneer je terugkomt."},
  {g:"Vertrekdag 25-12", id:"docs", t:"Documenten check: ID, zorgpas, pinpas, rijbewijs", due:"2026-12-25", who:"Iedereen", note:"Vraag in de groepsapp of iedereen alles heeft voordat je weggaat."},

  {g:"Ter plaatse", id:"pas", t:"Skipassen kopen", due:"2026-12-26", who:"Iedereen", note:"Elk gebied heeft een eigen skipas: Brunnalm, Gerlos, Drei Zinnen en SkiWelt. Je koopt ze bij de kassa van het gebied, dus kies per skidag. Neem een pinpas of creditcard mee."},
  {g:"Ter plaatse", id:"verhuur", t:"Huurski's ophalen voor Jiske en Cas", due:"2026-12-26", who:"Jiske en Cas", note:"Jullie skiën direct na aankomst, dus ga met je reservering eerst naar de verhuur en daarna pas naar het hotel. Check of de verhuur open is als jullie aankomen en laat de bindingen afstellen. Vraag ook tot hoe laat je ze kunt inleveren."},
  {g:"Ter plaatse", id:"dagen", t:"Skidagen kiezen: Brunnalm, Gerlos, Drei Zinnen en SkiWelt", due:"2026-12-26", who:"Iedereen", note:"Brunnalm ligt in St. Jakob zelf. Gerlos, Drei Zinnen en SkiWelt zijn elk ca. 2 uur rijden (schatting), dus kies daarvoor goed weer en vertrek vroeg. Check sneeuw en wegstatus op de ochtend zelf. De kaart en routes staan onderaan."},

  {g:"Terugreis", id:"inl1", t:"Huurski's van Jiske inleveren", due:"2026-12-30", who:"Jiske", note:"Doe dit uiterlijk 30-12 voordat de dames vertrekken, en check de openingstijden."},
  {g:"Terugreis", id:"inl2", t:"Huurski's van Cas inleveren of overkopen", due:"2027-01-01", who:"Cas", note:"Vraag bij de verhuur of je de ski's na afloop kunt overnemen of overkopen. Zo niet, lever ze dan in op de laatste skidag, of check of het ook op de ochtend van 2-1 voor vertrek kan."},
  {g:"Terugreis", id:"opruim", t:"Hotel opruimen en sleutel teruggeven", due:"2027-01-01", who:"Iedereen", note:"Ruim op, neem het afval mee, spreek af hoe je de sleutel teruggeeft en bedank de eigenaar."},
  {g:"Terugreis", id:"terug", t:"Terugrit 2-1: Joep afzetten in Arnhem, door naar Almelo", due:"2027-01-02", who:"Sam en Cas", note:"Vertrek 's ochtends. Check de wegstatus en laad de auto in met Joeps spullen op een handige plek zodat je in Arnhem snel kunt uitladen."},
];

const KEY = "skireis-st-jakob-v1";
let done = {};
try { done = JSON.parse(localStorage.getItem(KEY) || "{}"); } catch (e) { done = {}; }
let filter = "all";
function save() { try { localStorage.setItem(KEY, JSON.stringify(done)); } catch (e) {} }

function dayDiff(iso) {
  const [y, m, d] = iso.split("-").map(Number);
  const due = new Date(y, m - 1, d);
  const now = new Date(); now.setHours(0, 0, 0, 0);
  return Math.round((due - now) / 86400000);
}
function fmt(iso) {
  const [y, m, d] = iso.split("-").map(Number);
  return new Date(y, m - 1, d).toLocaleDateString("nl-NL", { weekday: "short", day: "numeric", month: "short" });
}
function status(t) {
  if (done[t.id]) return "done";
  const n = dayDiff(t.due);
  return n < 0 ? "late" : n <= 2 ? "soon" : "ok";
}
function dueLabel(t, s) {
  const n = dayDiff(t.due);
  if (s === "done") return "klaar";
  if (n < 0) return fmt(t.due) + " · te laat";
  if (n === 0) return "vandaag";
  if (n === 1) return "morgen";
  return fmt(t.due);
}
function el(tag, cls, text) {
  const e = document.createElement(tag);
  if (cls) e.className = cls;
  if (text != null) e.textContent = text;
  return e;
}

function render() {
  const list = document.getElementById("list");
  list.replaceChildren();
  let nDone = 0, nSoon = 0, nLate = 0;

  [...new Set(TASKS.map(t => t.g))].forEach(g => {
    const items = TASKS.filter(t => t.g === g);
    const visible = items.filter(t => filter === "all" || (filter === "done") === !!done[t.id]);
    const gd = items.filter(t => done[t.id]).length;
    const wrap = el("div", "group");
    if (visible.length) {
      const h = el("h3", null, g + " ");
      h.appendChild(el("em", null, gd + "/" + items.length));
      wrap.appendChild(h);
    }
    items.forEach(t => {
      const s = status(t);
      if (s === "done") nDone++; else if (s === "soon") nSoon++; else if (s === "late") nLate++;
      if (!visible.includes(t)) return;

      const card = el("div", "task " + s);
      const row = el("div", "row");
      const cb = document.createElement("input");
      cb.type = "checkbox"; cb.checked = !!done[t.id]; cb.id = "c-" + t.id;
      cb.setAttribute("aria-label", t.t);
      cb.addEventListener("change", () => { if (cb.checked) done[t.id] = 1; else delete done[t.id]; save(); render(); });
      const main = el("div", "main");
      const title = el("label", "title", t.t); title.htmlFor = cb.id;
      const meta = el("div", "meta");
      meta.appendChild(el("span", "chip " + (s === "ok" ? "" : s), dueLabel(t, s)));
      meta.appendChild(el("span", "chip", t.who));
      main.append(title, meta);
      if (t.note) {
        const det = el("details"); det.appendChild(el("summary", null, "Details"));
        det.appendChild(el("p", null, t.note)); main.appendChild(det);
      }
      row.append(cb, main); card.appendChild(row); wrap.appendChild(card);
    });
    list.appendChild(wrap);
  });

  const total = TASKS.length, pct = Math.round(nDone / total * 100);
  document.getElementById("pCount").textContent = nDone + " van " + total;
  document.getElementById("pPct").textContent = pct + "%";
  const bar = document.getElementById("pBar");
  bar.style.width = pct + "%";
  bar.style.background = nLate ? "var(--red)" : (nSoon ? "var(--orange)" : "var(--green)");
  document.getElementById("sDone").textContent = nDone + " klaar";
  document.getElementById("sSoon").textContent = nSoon + " binnen 2 dagen";
  document.getElementById("sLate").textContent = nLate + " te laat";
  renderNext();
}

document.querySelectorAll(".tools [data-f]").forEach(b => b.addEventListener("click", () => {
  filter = b.dataset.f;
  document.querySelectorAll(".tools [data-f]").forEach(x => x.setAttribute("aria-pressed", x === b));
  render();
}));
document.getElementById("reset").addEventListener("click", () => {
  if (confirm("Alle vinkjes wissen?")) { done = {}; save(); render(); renderPack(); }
});
render();


/* ------------------------------ Overzicht: aftelling en volgende taken ------------------------------ */
function renderNext() {
  const box = document.getElementById("nextList");
  if (!box) return;
  box.replaceChildren();
  const open = TASKS.filter(t => !done[t.id]).sort((a, b) => a.due.localeCompare(b.due)).slice(0, 4);
  if (!open.length) { box.appendChild(el("div", "nrow", "Alles is geregeld. Fijne reis!")); return; }
  open.forEach(t => {
    const s = status(t);
    const row = el("div", "nrow");
    row.appendChild(el("b", null, t.t));
    row.appendChild(el("span", "chip " + (s === "ok" ? "" : s), dueLabel(t, s)));
    row.appendChild(el("span", "chip", t.who));
    box.appendChild(row);
  });
}
(function countdown() {
  const c = document.getElementById("countdown");
  const n = dayDiff("2026-12-25"), back = dayDiff("2027-01-02");
  c.textContent = n > 1 ? "Vertrek over " + n + " dagen" : n === 1 ? "Vertrek morgen" : n === 0 ? "Vandaag vertrekken jullie" : back >= 0 ? "Jullie zijn op reis" : "Reis afgerond";
})();

/* ------------------------------ Inpaklijst ------------------------------ */
const PACK = [
  {g:"Skispullen", items:["Skijas","Dunne onderjas","Skibroek","Colletjes","Skischoenen (als je ze niet huurt)","Helm (als je hem niet huurt)","Skibril","Handschoenen, plus een reservepaar","Muts of buff","Skisokken, minstens 3 paar","Thermokleding onder en boven","Zonnebrand en lippenbalsem","Scoops voor het skiën","Rugzakje voor op de piste","Zakje of hoes voor je skipas"]},
  {g:"Documenten en geld", items:["ID-kaart of paspoort","Zorgpas of EHIC","Rijbewijs (Sam en Cas)","Kentekenbewijs en verzekeringsbewijs auto","Polisnummers reisverzekering","Pinpas en creditcard","Contant geld","ADAC-tolkaart of geld voor de Felbertauern"]},
  {g:"Chillkleding en toilettas", items:["Longsleeves","Hoodies","Vesten","Joggingbroek","Winterlaarzen","Broeken en shirts voor 8 dagen","Ondergoed en sokken","Warme jas voor après-ski","Pyjama","Toilettas","Pijnstillers, pleisters en eigen medicijnen"]},
  {g:"Elektronica", items:["Telefoon en oplader","Powerbank","Laadkabel voor CarPlay in de auto","Koptelefoon","GoPro (met lader en SD-kaart)"]},
  {g:"Spelletjes", items:["Spelletjes (kaarten, bordspel)"]},
  {g:"In de auto", items:["Sneeuwkettingen en handschoenen","IJskrabber","Gevarendriehoek, hesje en EHBO-set","Deken"]},
  {g:"Eten en drinken", items:["Ontbijt en lunch voor de eerste dagen","Eten voor 26-12 en 27-12 (winkels dicht)","Drinken en snacks voor onderweg","Koffie of thee in een thermosfles"]}
];
function renderPack() {
  const box = document.getElementById("packList");
  if (!box) return;
  box.replaceChildren();
  let tot = 0, ok = 0;
  PACK.forEach(grp => {
    const card = el("div", "card pack");
    const keys = grp.items.map((_, i) => "p:" + grp.g + ":" + i);
    const n = keys.filter(k => done[k]).length;
    const h = el("h3", null, grp.g); h.appendChild(el("em", null, n + "/" + keys.length));
    card.appendChild(h);
    grp.items.forEach((name, i) => {
      const k = keys[i];
      const lab = el("label", done[k] ? "on" : "");
      const cb = document.createElement("input"); cb.type = "checkbox"; cb.checked = !!done[k];
      cb.addEventListener("change", () => { if (cb.checked) done[k] = 1; else delete done[k]; save(); renderPack(); });
      lab.append(cb, el("span", null, name));
      card.appendChild(lab);
      tot++; if (done[k]) ok++;
    });
    box.appendChild(card);
  });
  const pct = Math.round(ok / tot * 100);
  document.getElementById("kCount").textContent = ok + " van " + tot;
  document.getElementById("kPct").textContent = pct + "%";
  const bar = document.getElementById("kBar");
  bar.style.width = pct + "%";
  bar.style.background = pct < 40 ? "var(--red)" : pct < 100 ? "var(--orange)" : "var(--green)";
}
renderPack();

/* ------------------------------ Kosten: brandstofberekening ------------------------------ */
(function costs() {
  const KEYC = "skireis-calc-v1";
  const DEF = { price: 1.85, cons: 8.0, tank: 43, evKm: 40, charges: 1, heenKm: 1040, terugKm: 1080,
                gerlosN: 1, gerlosKm: 220, zinnenN: 1, zinnenKm: 210, skiwN: 1, skiwKm: 250, localKm: 100, toll: 13.5, persons: 4 };
  let saved = {};
  try { saved = JSON.parse(localStorage.getItem(KEYC) || "{}"); } catch (e) { saved = {}; }
  const v = Object.assign({}, DEF, saved);
  const P = { nl: 2.082, de: 1.842, at: 1.635 };
  const mixPrice = Math.round(((P.nl + P.de + P.at) / 3) * 100) / 100;
  if (!("price" in saved)) v.price = mixPrice;

  const GROUPS = [
    { t: "Brandstof", f: [
      { k: "price", l: "Prijs per liter (€)", step: 0.01 },
      { k: "cons", l: "Verbruik (l/100 km)", step: 0.1 },
      { k: "tank", l: "Tankinhoud (liter)", step: 1 } ] },
    { t: "Afstand", f: [
      { k: "heenKm", l: "Heenreis (km)", step: 10 },
      { k: "terugKm", l: "Terugreis via Arnhem (km)", step: 10 },
      { k: "localKm", l: "Ter plaatse (km)", step: 10 } ] },
    { t: "Dagtrips", f: [
      { k: "gerlosN", l: "Keer naar Gerlos", step: 1 },
      { k: "gerlosKm", l: "Gerlos heen en terug (km)", step: 10 },
      { k: "zinnenN", l: "Keer naar Drei Zinnen", step: 1 },
      { k: "zinnenKm", l: "Drei Zinnen heen en terug (km)", step: 10 },
      { k: "skiwN", l: "Keer naar SkiWelt", step: 1 },
      { k: "skiwKm", l: "SkiWelt heen en terug (km)", step: 10 } ] },
    { t: "Tol, accu en verdelen", f: [
      { k: "toll", l: "Felbertauern per doorrit (€)", step: 0.5 },
      { k: "evKm", l: "Elektrisch op volle accu (km)", step: 5 },
      { k: "charges", l: "Keer met volle accu starten (0 tot 2)", step: 1 },
      { k: "persons", l: "Kosten delen met (personen)", step: 1 } ] }
  ];

  const inEl = document.getElementById("calcIn"), outEl = document.getElementById("calcOut");
  const inputs = {};
  const eur = n => n.toLocaleString("nl-NL", { style: "currency", currency: "EUR" });
  const eur0 = n => n.toLocaleString("nl-NL", { style: "currency", currency: "EUR", maximumFractionDigits: 0 });
  const num = (n, d) => n.toLocaleString("nl-NL", { maximumFractionDigits: d == null ? 0 : d });
  function persist() { try { localStorage.setItem(KEYC, JSON.stringify(saved)); } catch (e) {} }

  GROUPS.forEach(g => {
    const wrap = el("div", "cgroup");
    wrap.appendChild(el("h4", null, g.t));
    const grid = el("div", "cfields");
    g.f.forEach(f => {
      const cf = el("div", "cf");
      const lab = el("label", null, f.l); lab.htmlFor = "cf-" + f.k;
      const inp = document.createElement("input");
      inp.type = "number"; inp.id = "cf-" + f.k; inp.step = f.step; inp.min = 0; inp.inputMode = "decimal"; inp.value = v[f.k];
      inp.addEventListener("input", () => {
        const x = parseFloat(String(inp.value).replace(",", "."));
        if (isFinite(x) && x >= 0) { v[f.k] = x; saved[f.k] = x; persist(); update(); }
      });
      inputs[f.k] = inp;
      cf.append(lab, inp); grid.appendChild(cf);
    });
    wrap.appendChild(grid);
    if (g.t === "Brandstof") {
      const pr = el("div", "presets");
      const presets = [["Gemiddelde NL, DE, AT", mixPrice, "price"], ["Nederland " + num(P.nl, 2), P.nl, "price"], ["Duitsland " + num(P.de, 2), P.de, "price"], ["Oostenrijk " + num(P.at, 2), P.at, "price"],
                       ["Zuinig 6,5", 6.5, "cons"], ["Realistisch 8,0", 8.0, "cons"], ["Zwaar 9,5", 9.5, "cons"]];
      presets.forEach(([name, val, key]) => {
        const b = el("button", null, name); b.type = "button"; b.dataset.k = key; b.dataset.v = val;
        b.addEventListener("click", () => { v[key] = val; saved[key] = val; inputs[key].value = val; persist(); update(); });
        pr.appendChild(b);
      });
      wrap.appendChild(pr);
    }
    inEl.appendChild(wrap);
  });

  const COL = { heen: "#6ea8fe", gerlos: "#c58bff", zinnen: "#3cc7c0", skiwelt: "#f5c451", local: "#ff8fb1", terug: "#93a0b2" };

  function update() {
    document.querySelectorAll(".presets button").forEach(b => b.setAttribute("aria-pressed", Math.abs(v[b.dataset.k] - parseFloat(b.dataset.v)) < 0.0051));
    const mk = (key, name, km, ev, passages) => {
      const fuelKm = Math.max(0, km - ev), l = fuelKm * v.cons / 100;
      return { key, name, km, l, fuel: l * v.price, tol: passages * v.toll, passages };
    };
    const rows = [mk("heen", "Heenreis", v.heenKm, v.charges >= 1 ? v.evKm : 0, 1)];
    if (v.gerlosN > 0) rows.push(mk("gerlos", "Gerlos, " + num(v.gerlosN) + "×", v.gerlosN * v.gerlosKm, 0, 2 * v.gerlosN));
    if (v.zinnenN > 0) rows.push(mk("zinnen", "Drei Zinnen, " + num(v.zinnenN) + "×", v.zinnenN * v.zinnenKm, 0, 0));
    if (v.skiwN > 0) rows.push(mk("skiwelt", "SkiWelt, " + num(v.skiwN) + "×", v.skiwN * v.skiwKm, 0, 2 * v.skiwN));
    rows.push(mk("local", "Ter plaatse", v.localKm, 0, 0));
    rows.push(mk("terug", "Terugreis", v.terugKm, v.charges >= 2 ? v.evKm : 0, 1));
    rows.forEach(r => { r.tot = r.fuel + r.tol; });

    const sum = k => rows.reduce((a, r) => a + r[k], 0);
    const total = sum("tot"), fuel = sum("fuel"), tol = sum("tol"), liters = sum("l"), km = sum("km"), passages = sum("passages");
    const persons = Math.max(1, Math.round(v.persons));
    const tanks = v.tank > 0 ? liters / v.tank : 0;
    const range = v.cons > 0 ? v.tank / v.cons * 100 : 0;
    const saving = liters * Math.max(0, P.nl - P.at);

    outEl.replaceChildren();
    const top = el("div", "rtop");
    const a = el("div"); a.append(el("small", null, "Totaal"), el("div", "big", eur(total)));
    const b = el("div"); b.append(el("small", null, "Per persoon (" + persons + ")"), el("div", "mid", eur(total / persons)));
    const c = el("div"); c.append(el("small", null, "Brandstof"), el("div", "mid", eur(fuel)));
    const d = el("div"); d.append(el("small", null, "Tol"), el("div", "mid", eur(tol)));
    top.append(a, b, c, d);
    outEl.appendChild(top);

    const stack = el("div", "stack");
    rows.forEach(r => { if (r.tot > 0 && total > 0) { const i = el("i"); i.style.width = (r.tot / total * 100) + "%"; i.style.background = COL[r.key]; i.title = r.name; stack.appendChild(i); } });
    outEl.appendChild(stack);

    const wrap = el("div", "tablewrap");
    const t = el("table", "cost");
    const thead = el("thead"), hr = el("tr");
    ["Rit", "Brandstof", "Tol", "Totaal"].forEach(x => hr.appendChild(el("th", null, x)));
    thead.appendChild(hr); t.appendChild(thead);
    const tb = el("tbody");
    rows.forEach(r => {
      const tr = el("tr");
      const td0 = el("td"); const dot = el("span", "dotc"); dot.style.background = COL[r.key];
      td0.append(dot, document.createTextNode(r.name), el("small", null, num(r.km) + " km · " + num(r.l, 0) + " l"));
      tr.append(td0, el("td", null, eur(r.fuel)), el("td", null, r.tol ? eur(r.tol) : "–"), el("td", null, eur(r.tot)));
      tb.appendChild(tr);
    });
    t.appendChild(tb);
    const tf = el("tfoot"), fr = el("tr");
    const f0 = el("td"); f0.appendChild(document.createTextNode("Totaal")); f0.appendChild(el("small", null, num(km) + " km · " + num(liters, 0) + " l"));
    fr.append(f0, el("td", null, eur(fuel)), el("td", null, eur(tol)), el("td", null, eur(total)));
    tf.appendChild(fr); t.appendChild(tf);
    wrap.appendChild(t); outEl.appendChild(wrap);

    const f4 = el("div", "facts4");
    const fact = (h, s) => { const x = el("div"); x.append(el("b", null, h), document.createTextNode(s)); return x; };
    f4.append(fact("Ca. " + num(tanks, 1) + " tankbeurten", "met een tank van " + num(v.tank) + " liter"),
              fact("Ca. " + num(range) + " km", "bereik per tank bij " + num(v.cons, 1) + " l/100 km"),
              fact(num(passages) + " doorritten tol", "Felbertauern: heen, terug, Gerlos en SkiWelt"));
    outEl.appendChild(f4);

    if (saving >= 1) {
      const w = el("div", "warn");
      w.innerHTML = "";
      w.append(el("b", null, "Tank-tip: "), document.createTextNode("benzine is in Oostenrijk (€" + num(P.at, 2) + ") ca. €" + num(P.nl - P.at, 2) + " per liter goedkoper dan in Nederland (€" + num(P.nl, 2) + "). Tank je alle " + num(liters, 0) + " liter in Oostenrijk, dan scheelt dat ca. " + eur0(saving) + ". Tank dus pas na de grens, in Duitsland of Oostenrijk."));
      outEl.appendChild(w);
    }
  }

  // Afstanden uit de routeplanner op de kaart, tenzij je ze zelf hebt aangepast
  let gotTerug = false;
  window.addEventListener("route-km", ev => {
    const { key, km } = ev.detail;
    const set = (k, val) => { if (!(k in saved)) { v[k] = Math.round(val / 10) * 10; inputs[k].value = v[k]; } };
    if (key === "heen") { set("heenKm", km); if (!gotTerug && !("terugKm" in saved)) { v.terugKm = Math.round((km + 40) / 10) * 10; inputs.terugKm.value = v.terugKm; } }
    if (key === "gerlos") set("gerlosKm", km * 2);
    if (key === "zinnen") set("zinnenKm", km * 2);
    if (key === "skiwelt") set("skiwKm", km * 2);
    if (key === "terug") { set("terugKm", km); gotTerug = true; }
    update();
  });
  update();
})();

/* ------------------------------ Menu: actieve sectie ------------------------------ */
(function navActive() {
  const links = [...document.querySelectorAll("nav a")];
  if (!("IntersectionObserver" in window)) return;
  const io = new IntersectionObserver(entries => {
    entries.forEach(en => { if (en.isIntersecting) links.forEach(a => a.classList.toggle("on", a.getAttribute("href") === "#" + en.target.id)); });
  }, { rootMargin: "-45% 0px -50% 0px" });
  document.querySelectorAll("main section").forEach(sec => io.observe(sec));
})();

/* ------------------------------ Kaart (ingebouwd, werkt zonder internet) ------------------------------ */
(function initMap() {
  const NS = "http://www.w3.org/2000/svg";
  const GEO = {"fr":"M2839 4734 2834 4730 2835 4727 2842 4727 2862 4718 2862 4716 2851 4709 2849 4704 2846 4707 2845 4706 2844 4704 2851 4699 2847 4694 2843 4694 2835 4699 2837 4696 2835 4687 2835 4684 2837 4685 2842 4682 2844 4684 2847 4675 2855 4673 2856 4671 2856 4665 2860 4659 2856 4656 2858 4647 2863 4642 2867 4641 2866 4638 2867 4631 2866 4626 2868 4627 2869 4630 2872 4628 2878 4633 2881 4631 2884 4629 2885 4625 2886 4620 2884 4618 2892 4617 2905 4610 2926 4605 2932 4601 2933 4596 2945 4580 2954 4579 2968 4583 2975 4589 2978 4598 2980 4598 2987 4584 2990 4575 2987 4569 2989 4563 2988 4558 2982 4548 2987 4540 2986 4534 2987 4529 2993 4521 2992 4519 2993 4515 2991 4513 2989 4503 2990 4499 2993 4496 3005 4495 3007 4499 3013 4503 3011 4511 3014 4517 3013 4523 3017 4550 3017 4559 3011 4588 3011 4604 3008 4608 3011 4610 3013 4614 3011 4618 3013 4619 3015 4626 3022 4630 3018 4616 3024 4626 3025 4631 3027 4663 3029 4670 3027 4678 3026 4688 3032 4712 3030 4749 3032 4756 3031 4764 3029 4769 3024 4775 3010 4800 2856 4800 2856 4799 2857 4796 2872 4787 2873 4783 2869 4779 2864 4767 2862 4766 2856 4768 2854 4763 2851 4761 2842 4760 2844 4756 2840 4754 2837 4754 2844 4750 2844 4748 2838 4748 2841 4742 2840 4739 2838 4738 2839 4734ZM3016 4614 3015 4614 3011 4606 3016 4614ZM753 2815 751 2809 769 2805 774 2814 774 2817 777 2823 779 2823 778 2827 784 2839 783 2846 791 2840 786 2836 787 2833 784 2828 783 2823 788 2827 785 2822 779 2820 774 2807 776 2802 781 2798 782 2794 791 2793 790 2790 810 2786 809 2789 811 2793 807 2801 807 2808 811 2813 819 2815 833 2816 849 2813 861 2807 877 2809 898 2804 905 2807 901 2802 897 2799 889 2799 888 2801 885 2795 876 2791 873 2783 866 2776 864 2753 861 2749 857 2747 857 2745 861 2741 863 2738 864 2723 866 2720 867 2723 868 2719 868 2715 864 2713 868 2691 871 2689 875 2692 875 2690 867 2688 864 2690 861 2696 859 2691 858 2682 859 2675 857 2675 856 2669 858 2662 864 2657 861 2655 859 2657 855 2635 857 2632 867 2634 867 2632 854 2629 852 2634 850 2631 846 2620 843 2616 846 2614 840 2609 836 2601 840 2601 838 2593 836 2593 835 2598 823 2589 824 2585 817 2587 815 2585 815 2566 808 2549 802 2541 803 2536 809 2531 811 2514 807 2504 805 2502 790 2496 792 2483 799 2483 805 2486 811 2485 814 2487 816 2493 819 2492 854 2501 854 2505 856 2505 863 2501 869 2503 875 2501 882 2491 894 2486 923 2491 929 2513 925 2516 924 2522 922 2523 915 2525 915 2532 923 2552 938 2571 940 2575 941 2582 938 2590 939 2593 945 2591 951 2596 954 2595 952 2590 953 2586 960 2581 986 2583 1009 2591 1042 2593 1055 2596 1063 2592 1075 2597 1089 2597 1099 2602 1108 2605 1127 2616 1131 2611 1162 2604 1171 2600 1177 2595 1181 2594 1188 2585 1201 2575 1249 2564 1258 2560 1265 2552 1251 2561 1235 2563 1219 2561 1193 2554 1184 2546 1183 2543 1185 2537 1195 2519 1202 2492 1215 2481 1244 2468 1247 2465 1285 2443 1301 2437 1317 2438 1397 2412 1407 2406 1415 2398 1440 2377 1453 2363 1459 2344 1465 2335 1472 2335 1491 2344 1495 2342 1495 2340 1491 2340 1489 2336 1493 2336 1493 2334 1486 2333 1483 2330 1479 2323 1471 2319 1470 2317 1471 2295 1475 2287 1483 2289 1483 2287 1472 2279 1476 2266 1477 2240 1483 2236 1477 2227 1474 2197 1474 2185 1482 2163 1477 2145 1477 2139 1484 2135 1491 2133 1500 2122 1506 2117 1543 2101 1547 2102 1554 2098 1585 2094 1620 2082 1634 2084 1650 2080 1660 2074 1663 2081 1667 2100 1677 2111 1678 2118 1671 2127 1675 2140 1673 2146 1677 2149 1679 2155 1693 2158 1696 2163 1704 2170 1708 2180 1731 2191 1734 2189 1743 2175 1774 2165 1779 2166 1785 2175 1790 2185 1797 2188 1801 2199 1799 2203 1805 2229 1806 2242 1812 2248 1824 2253 1837 2249 1843 2244 1846 2244 1850 2246 1848 2252 1850 2254 1863 2254 1872 2257 1879 2266 1881 2292 1883 2304 1889 2311 1890 2309 1892 2308 1898 2297 1901 2296 1917 2296 1928 2302 1949 2297 1968 2312 1972 2323 1977 2325 1978 2323 1977 2319 1980 2318 1984 2320 1988 2324 1988 2328 1979 2336 1973 2356 1973 2362 1984 2362 1989 2382 1980 2388 1974 2395 1973 2398 1975 2399 1975 2408 1974 2407 1987 2414 2003 2412 2033 2420 2039 2419 2066 2406 2076 2403 2080 2395 2081 2386 2080 2377 2081 2375 2102 2354 2107 2352 2108 2356 2116 2356 2118 2358 2116 2375 2113 2373 2109 2381 2109 2389 2101 2412 2104 2417 2113 2420 2116 2426 2115 2435 2111 2442 2111 2446 2113 2449 2113 2461 2116 2464 2120 2465 2137 2461 2149 2470 2159 2474 2170 2488 2176 2494 2181 2495 2193 2492 2202 2501 2203 2506 2200 2508 2200 2512 2201 2516 2206 2516 2208 2512 2221 2519 2232 2539 2231 2548 2232 2550 2236 2552 2250 2543 2261 2546 2261 2543 2268 2537 2282 2541 2289 2535 2297 2538 2307 2550 2324 2555 2327 2559 2330 2567 2353 2564 2358 2561 2358 2557 2359 2555 2366 2554 2365 2552 2376 2550 2386 2553 2402 2563 2407 2564 2414 2560 2416 2560 2435 2569 2439 2575 2439 2580 2450 2592 2451 2593 2449 2596 2446 2596 2445 2599 2447 2602 2463 2619 2463 2624 2468 2627 2470 2638 2475 2636 2476 2641 2475 2648 2477 2652 2498 2656 2501 2651 2499 2641 2501 2637 2516 2638 2531 2645 2535 2645 2534 2656 2537 2664 2541 2668 2547 2664 2547 2659 2550 2658 2557 2663 2563 2666 2580 2666 2586 2669 2590 2662 2598 2660 2601 2652 2605 2650 2613 2649 2614 2652 2625 2655 2627 2659 2625 2662 2632 2672 2639 2678 2651 2681 2656 2688 2659 2689 2666 2687 2675 2689 2684 2685 2700 2690 2715 2689 2745 2706 2764 2710 2766 2713 2757 2729 2745 2758 2735 2763 2731 2772 2722 2773 2721 2781 2719 2784 2705 2800 2699 2802 2691 2816 2689 2836 2691 2844 2683 2853 2683 2859 2679 2867 2677 2878 2679 2894 2679 2898 2677 2902 2670 2907 2667 2924 2652 2946 2651 2954 2646 2966 2644 2972 2645 2984 2654 2999 2654 3009 2652 3012 2647 3018 2646 3028 2642 3035 2643 3045 2642 3048 2639 3051 2635 3065 2637 3081 2633 3088 2635 3099 2637 3100 2648 3118 2649 3121 2647 3125 2635 3130 2627 3137 2631 3140 2631 3143 2630 3145 2625 3145 2628 3152 2624 3156 2614 3153 2614 3157 2616 3159 2616 3163 2612 3169 2609 3170 2593 3170 2579 3175 2576 3171 2566 3167 2564 3162 2568 3153 2563 3154 2553 3151 2543 3153 2535 3150 2528 3153 2531 3164 2527 3170 2518 3173 2518 3178 2513 3181 2508 3190 2507 3194 2530 3191 2534 3189 2541 3198 2540 3201 2524 3213 2524 3226 2511 3237 2506 3243 2502 3249 2489 3261 2483 3264 2483 3269 2474 3275 2470 3281 2472 3287 2468 3294 2454 3304 2434 3311 2424 3317 2421 3327 2426 3338 2419 3358 2422 3364 2421 3372 2419 3375 2411 3380 2404 3388 2390 3396 2361 3425 2362 3429 2367 3435 2351 3458 2350 3463 2351 3470 2348 3474 2359 3481 2365 3489 2365 3492 2358 3510 2356 3524 2355 3526 2347 3527 2334 3533 2330 3536 2329 3540 2334 3549 2330 3561 2334 3558 2344 3556 2353 3555 2359 3558 2365 3555 2375 3543 2388 3534 2393 3528 2392 3521 2391 3520 2387 3522 2384 3520 2380 3506 2381 3501 2391 3487 2397 3482 2416 3478 2432 3466 2445 3463 2458 3463 2487 3471 2492 3476 2490 3486 2485 3493 2485 3496 2499 3519 2492 3533 2489 3544 2487 3555 2489 3560 2504 3563 2508 3566 2503 3574 2503 3584 2506 3587 2512 3584 2516 3586 2530 3602 2537 3623 2532 3627 2527 3639 2523 3643 2515 3646 2508 3646 2508 3651 2506 3652 2506 3650 2502 3648 2494 3652 2492 3657 2490 3667 2493 3684 2497 3691 2502 3695 2510 3698 2517 3704 2526 3708 2527 3714 2524 3724 2527 3730 2528 3742 2529 3747 2547 3759 2552 3769 2564 3777 2562 3785 2551 3803 2554 3822 2548 3827 2543 3836 2539 3832 2524 3837 2516 3849 2508 3850 2507 3853 2509 3858 2503 3861 2482 3853 2475 3858 2470 3858 2461 3862 2456 3869 2459 3875 2462 3878 2463 3885 2465 3890 2474 3892 2479 3896 2480 3905 2480 3921 2483 3928 2489 3934 2503 3942 2507 3943 2516 3941 2529 3946 2534 3953 2532 3962 2535 3969 2536 3978 2543 3994 2529 3992 2525 3995 2522 4000 2520 4006 2522 4012 2520 4015 2513 4027 2503 4036 2501 4040 2501 4049 2506 4058 2517 4069 2510 4073 2509 4075 2507 4089 2517 4109 2525 4117 2529 4128 2539 4127 2561 4138 2586 4154 2593 4156 2597 4163 2607 4163 2647 4152 2654 4146 2661 4147 2658 4157 2665 4167 2668 4175 2668 4180 2660 4188 2656 4202 2642 4217 2629 4234 2626 4241 2630 4262 2625 4265 2625 4270 2623 4271 2618 4277 2612 4271 2609 4272 2605 4276 2604 4283 2600 4288 2597 4294 2583 4293 2577 4298 2578 4301 2573 4307 2571 4303 2567 4302 2562 4303 2560 4307 2557 4318 2560 4334 2557 4336 2555 4331 2550 4329 2540 4339 2539 4336 2528 4336 2525 4338 2522 4342 2522 4346 2524 4350 2518 4358 2517 4365 2512 4372 2508 4372 2506 4368 2505 4369 2506 4375 2491 4377 2489 4374 2485 4373 2480 4378 2481 4385 2478 4390 2478 4395 2470 4396 2467 4403 2460 4411 2454 4415 2453 4419 2457 4421 2469 4417 2473 4418 2474 4420 2472 4425 2468 4428 2468 4434 2470 4440 2457 4448 2455 4447 2454 4444 2443 4445 2440 4452 2437 4455 2431 4453 2416 4456 2412 4459 2409 4464 2411 4473 2405 4473 2402 4469 2393 4464 2381 4465 2369 4472 2368 4486 2372 4487 2374 4486 2373 4489 2357 4491 2355 4489 2364 4484 2363 4479 2360 4475 2344 4477 2341 4471 2330 4470 2325 4466 2327 4460 2320 4460 2315 4464 2318 4465 2320 4472 2329 4476 2327 4479 2314 4479 2310 4487 2303 4484 2297 4479 2296 4476 2303 4470 2301 4468 2296 4465 2294 4461 2287 4460 2279 4456 2275 4446 2267 4444 2262 4452 2254 4449 2248 4438 2245 4436 2241 4438 2220 4436 2215 4438 2211 4435 2215 4419 2213 4416 2210 4400 2200 4394 2190 4402 2156 4402 2150 4399 2146 4393 2144 4385 2149 4377 2154 4373 2172 4373 2177 4371 2185 4363 2187 4356 2186 4349 2175 4355 2170 4354 2166 4349 2164 4340 2153 4338 2149 4332 2145 4345 2146 4351 2153 4357 2156 4365 2153 4371 2149 4375 2143 4376 2130 4368 2118 4374 2116 4375 2114 4379 2118 4391 2124 4390 2115 4398 2114 4393 2111 4385 2096 4373 2093 4365 2093 4342 2090 4333 2084 4326 2090 4341 2090 4363 2093 4373 2098 4379 2104 4384 2109 4390 2108 4396 2078 4396 2064 4392 2059 4389 2059 4383 2062 4379 2063 4375 2062 4371 2048 4363 2028 4366 1984 4361 1974 4354 1971 4347 1974 4339 1969 4334 1958 4333 1947 4335 1940 4338 1897 4376 1875 4387 1869 4394 1853 4416 1850 4418 1841 4413 1829 4415 1815 4421 1801 4434 1788 4450 1784 4459 1775 4468 1767 4492 1761 4517 1761 4520 1764 4522 1761 4563 1761 4611 1763 4634 1770 4640 1780 4642 1782 4645 1782 4652 1788 4663 1789 4671 1775 4673 1770 4672 1762 4667 1759 4661 1750 4659 1747 4662 1740 4659 1734 4665 1724 4666 1712 4676 1700 4676 1693 4678 1685 4685 1683 4688 1688 4699 1678 4698 1669 4694 1665 4694 1661 4702 1657 4702 1649 4698 1646 4694 1642 4690 1641 4685 1632 4683 1613 4671 1594 4676 1585 4675 1581 4678 1579 4684 1571 4692 1568 4694 1558 4695 1552 4690 1550 4685 1547 4674 1545 4669 1533 4666 1518 4655 1503 4652 1503 4642 1505 4635 1508 4632 1513 4631 1510 4627 1503 4623 1505 4617 1482 4614 1470 4605 1467 4605 1461 4608 1455 4607 1452 4619 1448 4622 1434 4594 1430 4592 1430 4588 1426 4586 1402 4586 1393 4588 1390 4585 1385 4572 1381 4569 1361 4566 1354 4561 1348 4565 1342 4559 1327 4551 1317 4550 1307 4546 1297 4549 1296 4553 1296 4559 1294 4568 1296 4571 1292 4576 1298 4581 1299 4586 1298 4591 1294 4595 1263 4594 1260 4593 1253 4595 1245 4595 1244 4594 1244 4590 1238 4585 1235 4586 1225 4599 1223 4599 1216 4587 1202 4582 1195 4586 1162 4595 1154 4591 1150 4587 1146 4585 1144 4579 1141 4576 1138 4572 1137 4567 1138 4561 1129 4565 1123 4564 1121 4559 1106 4547 1103 4553 1101 4551 1087 4563 1080 4563 1070 4558 1065 4558 1065 4565 1058 4568 1056 4567 1056 4561 1050 4560 1051 4558 1042 4545 1033 4537 1027 4537 1025 4534 1023 4532 1025 4527 1021 4516 1016 4514 1001 4517 985 4516 978 4513 969 4504 959 4502 953 4497 945 4498 932 4488 920 4486 913 4479 913 4475 914 4471 918 4467 914 4466 906 4472 903 4490 899 4491 889 4489 882 4482 879 4476 889 4463 894 4450 897 4438 896 4427 890 4420 883 4422 869 4415 862 4417 860 4424 853 4426 850 4423 848 4418 849 4412 843 4409 828 4413 827 4404 824 4401 819 4398 819 4387 819 4384 823 4387 828 4383 845 4380 850 4373 858 4367 866 4349 881 4326 882 4317 887 4299 895 4250 900 4233 907 4194 920 4109 926 4049 924 4033 930 4023 934 4006 938 4000 943 4000 955 4004 962 4002 965 3999 965 3994 961 3989 963 3989 962 3985 947 3970 941 3967 929 3988 927 4001 923 4012 935 3864 944 3816 947 3753 955 3734 958 3729 962 3729 963 3736 962 3740 965 3746 979 3759 990 3765 1014 3793 1020 3802 1025 3828 1028 3856 1036 3877 1042 3886 1050 3895 1056 3899 1060 3904 1059 3912 1062 3930 1065 3932 1062 3915 1064 3907 1062 3901 1053 3893 1064 3894 1073 3901 1068 3891 1052 3884 1045 3878 1041 3870 1029 3792 1019 3764 1014 3757 1005 3746 977 3724 976 3717 968 3713 958 3702 945 3697 936 3687 929 3688 926 3687 929 3662 942 3658 946 3658 958 3674 963 3678 976 3685 972 3679 955 3664 950 3658 945 3640 952 3631 960 3629 961 3625 960 3619 957 3615 961 3611 958 3608 953 3595 960 3598 962 3595 965 3588 962 3585 958 3583 955 3569 949 3565 951 3562 944 3557 945 3553 935 3552 933 3550 933 3548 938 3541 937 3535 939 3531 953 3522 954 3518 953 3509 948 3503 939 3502 932 3507 933 3516 927 3515 920 3504 915 3503 905 3495 902 3494 892 3497 887 3497 883 3483 880 3478 876 3474 857 3473 852 3471 854 3467 851 3463 840 3462 834 3455 826 3452 821 3440 822 3451 821 3453 819 3452 817 3449 813 3427 814 3421 811 3420 807 3409 799 3400 797 3393 794 3390 788 3389 780 3374 770 3362 756 3354 753 3338 754 3332 756 3329 760 3325 760 3321 770 3313 772 3308 775 3297 781 3289 779 3279 774 3273 762 3265 739 3261 732 3257 739 3252 747 3250 749 3239 746 3234 746 3226 748 3219 754 3214 772 3212 777 3210 779 3213 789 3216 793 3216 791 3214 798 3216 799 3218 795 3218 795 3220 803 3226 811 3228 817 3235 822 3237 833 3237 821 3233 812 3222 798 3212 789 3210 785 3206 777 3204 751 3206 744 3210 739 3218 733 3220 725 3226 718 3224 707 3214 700 3214 699 3215 698 3220 692 3220 673 3210 673 3208 687 3213 691 3212 695 3208 685 3196 683 3197 684 3201 683 3204 682 3204 681 3195 679 3190 671 3185 687 3175 694 3177 692 3179 694 3181 703 3173 692 3171 694 3167 684 3162 685 3157 683 3152 685 3150 709 3148 697 3148 678 3141 670 3144 662 3144 659 3146 656 3144 662 3141 666 3138 667 3134 664 3137 655 3138 658 3139 659 3142 650 3140 650 3147 647 3149 637 3146 620 3150 615 3146 610 3137 602 3133 605 3130 611 3130 614 3136 617 3134 620 3136 622 3130 624 3133 629 3135 635 3135 639 3132 638 3130 645 3119 646 3113 642 3107 644 3113 640 3115 643 3117 641 3120 639 3120 629 3111 636 3113 634 3110 626 3107 629 3109 614 3112 610 3118 601 3122 601 3117 596 3120 596 3110 598 3109 593 3107 591 3101 589 3101 591 3119 598 3128 597 3131 596 3132 593 3128 592 3129 590 3127 586 3122 586 3127 584 3127 582 3118 581 3119 580 3122 582 3126 576 3124 570 3127 564 3126 567 3124 563 3120 561 3121 559 3124 561 3126 559 3136 561 3144 568 3157 561 3155 559 3157 556 3148 556 3142 559 3133 557 3121 552 3113 545 3108 548 3096 563 3089 561 3081 558 3083 558 3074 556 3074 555 3077 547 3076 551 3080 554 3087 552 3089 550 3087 544 3091 547 3095 544 3096 541 3103 533 3095 515 3091 518 3089 530 3093 530 3091 526 3089 515 3087 515 3085 518 3082 518 3078 523 3079 527 3068 530 3066 530 3064 520 3074 510 3079 513 3081 514 3085 497 3089 495 3088 481 3066 479 3068 464 3066 461 3065 458 3062 450 3062 447 3061 446 3057 443 3056 434 3062 431 3059 419 3060 411 3047 412 3044 409 3043 406 3038 397 3030 392 3029 394 3035 392 3039 388 3045 384 3044 389 3042 389 3039 385 3040 382 3044 375 3037 369 3036 366 3032 364 3023 362 3026 363 3031 368 3039 363 3040 360 3044 356 3037 354 3037 353 3042 356 3044 354 3048 360 3048 360 3050 354 3056 346 3059 317 3058 317 3050 322 3049 322 3041 317 3025 305 3007 286 2992 279 2998 272 2992 262 2992 248 2988 253 2978 256 2980 319 2966 330 2969 333 2968 336 2957 335 2953 333 2950 330 2941 328 2938 319 2936 316 2930 311 2932 300 2926 295 2927 286 2945 281 2947 283 2939 280 2930 283 2924 281 2921 267 2920 267 2914 278 2913 277 2908 281 2898 283 2896 286 2898 284 2909 289 2911 307 2910 312 2913 316 2914 326 2911 338 2910 333 2912 337 2913 353 2910 353 2908 344 2907 344 2904 340 2907 337 2906 336 2903 326 2904 331 2897 337 2891 334 2891 326 2896 328 2891 326 2891 324 2896 321 2894 315 2899 310 2899 312 2898 310 2896 301 2899 312 2883 333 2870 320 2877 300 2881 288 2890 273 2895 269 2896 255 2891 254 2897 253 2898 243 2898 240 2896 237 2887 241 2887 241 2883 237 2875 236 2869 240 2859 243 2858 243 2856 239 2853 241 2844 246 2835 249 2830 253 2832 252 2830 258 2826 265 2825 275 2830 277 2830 272 2819 274 2817 286 2820 281 2817 282 2815 280 2813 280 2811 300 2811 306 2807 310 2807 307 2805 307 2803 312 2802 323 2796 328 2796 331 2801 330 2807 335 2807 342 2803 352 2805 352 2803 348 2801 356 2793 364 2790 372 2793 374 2791 377 2794 380 2791 379 2786 395 2780 395 2788 397 2789 396 2793 399 2796 399 2803 404 2797 410 2796 408 2799 408 2801 419 2811 420 2809 419 2807 420 2805 418 2800 417 2794 419 2794 419 2796 422 2799 422 2788 423 2785 426 2785 427 2780 429 2784 433 2785 442 2784 450 2790 460 2789 460 2794 471 2795 474 2794 471 2782 471 2780 481 2778 472 2768 471 2763 473 2760 478 2758 484 2747 503 2754 500 2758 507 2758 512 2753 531 2745 534 2746 539 2738 543 2739 544 2743 542 2755 540 2758 542 2762 544 2755 556 2741 558 2742 562 2738 567 2739 568 2741 567 2749 570 2752 565 2762 560 2770 560 2772 561 2772 572 2753 575 2754 579 2751 583 2754 582 2756 583 2756 583 2758 576 2762 576 2763 584 2768 598 2770 598 2776 595 2778 595 2780 618 2803 622 2816 620 2819 621 2821 640 2832 636 2840 640 2841 646 2848 648 2838 655 2838 659 2837 669 2823 690 2809 690 2807 685 2805 693 2802 697 2803 699 2807 704 2805 715 2796 718 2790 720 2796 725 2796 725 2799 715 2811 718 2814 730 2805 732 2806 732 2814 735 2816 738 2825 741 2822 741 2815 744 2823 746 2825 749 2823 749 2821 746 2820 748 2816 750 2815 753 2815ZM1551 4667 1559 4667 1552 4654 1550 4655 1548 4665 1551 4667ZM2385 4492 2387 4495 2387 4499 2377 4504 2370 4500 2372 4497 2383 4495 2385 4492ZM930 3620 938 3625 940 3630 939 3643 934 3656 930 3654 927 3644 923 3635 904 3613 901 3607 901 3601 895 3584 901 3585 908 3589 921 3601 926 3599 929 3602 929 3612 932 3615 930 3620ZM920 3553 908 3550 889 3537 879 3539 866 3526 866 3524 877 3521 883 3525 882 3528 875 3526 878 3533 894 3528 894 3531 892 3531 892 3533 914 3538 919 3541 925 3551 920 3553ZM740 3304 751 3313 753 3323 751 3327 749 3325 741 3312 737 3308 731 3311 728 3306 725 3295 722 3290 733 3289 740 3293 740 3304ZM721 3384 727 3391 707 3389 705 3383 706 3380 710 3380 721 3384ZM562 3201 570 3202 572 3204 572 3209 566 3211 551 3210 541 3206 537 3204 538 3199 533 3185 537 3181 550 3188 562 3201ZM181 2855 187 2858 187 2861 178 2866 174 2867 174 2865 177 2865 175 2862 169 2863 169 2861 177 2856 181 2855Z","xukraine":"M6624 2902 6583 2868 6543 2854 6470 2892 6437 2880 6436 2892 6419 2895 6397 2882 6386 2890 6386 2914 6367 2901 6355 2922 6294 2936 6288 2972 6269 3002 6091 3030 6055 3077 6020 3087 5951 3017 5886 3031 5847 3012 5817 3020 5802 3004 5740 3009 5677 2971 5663 2998 5635 2998 5626 3016 5611 2973 5574 2971 5549 2927 5525 2927 5505 2893 5508 2879 5481 2878 5482 2829 5516 2795 5526 2747 5543 2709 5557 2702 5560 2678 5624 2697 5622 2675 5588 2651 5599 2618 5581 2542 5604 2498 5786 2287 5841 2279 5847 2252 5866 2239 5861 2186 5837 2158 5873 2143 5841 2119 5818 2056 5774 2009 5786 1979 5769 1947 5766 1918 5792 1906 5841 1924 5893 1885 5917 1837 6076 1815 6245 1829 6401 1875 6459 1873 6466 1901 6484 1905 6482 1924 6523 1913 6565 1923 6559 1953 6569 1961 6591 1916 6624 1933 6624 2902Z","xbelarus":"M5768 1941 5754 1902 5773 1857 5766 1847 5782 1802 5776 1778 5750 1762 5745 1746 5691 1731 5682 1713 5726 1647 5820 1599 5830 1577 5827 1496 5818 1480 5825 1454 5765 1317 5745 1218 5776 1231 5878 1212 5895 1232 5919 1234 5975 1202 6002 1207 5997 1172 6005 1160 6054 1160 6080 1123 6112 1126 6129 1110 6148 1131 6137 1133 6140 1157 6189 1153 6194 1129 6175 1104 6150 1109 6143 1096 6159 1073 6163 1048 6184 1029 6180 970 6192 939 6217 915 6262 909 6286 858 6352 864 6363 835 6391 818 6321 799 6341 762 6338 745 6351 730 6355 694 6395 688 6426 652 6545 662 6555 623 6624 563 6624 1933 6591 1916 6569 1961 6559 1953 6565 1923 6523 1913 6482 1924 6484 1905 6466 1901 6459 1873 6401 1875 6245 1829 6067 1815 5917 1837 5893 1885 5841 1924 5792 1906 5766 1918 5768 1941Z","xlithuania":"M6352 707 6351 730 6338 745 6341 762 6321 799 6391 818 6363 835 6352 864 6286 858 6262 909 6217 915 6192 939 6180 970 6184 1029 6163 1048 6159 1073 6143 1096 6150 1109 6175 1104 6194 1129 6189 1153 6140 1157 6137 1133 6148 1131 6129 1110 6112 1126 6080 1123 6054 1160 6005 1160 5997 1172 6005 1194 5999 1209 5975 1202 5919 1234 5895 1232 5878 1212 5773 1231 5745 1218 5743 1166 5719 1135 5660 1111 5643 1086 5618 1080 5605 1093 5593 1074 5587 1052 5592 996 5620 950 5602 921 5576 909 5566 879 5470 892 5456 872 5359 841 5334 813 5313 825 5310 789 5296 796 5309 768 5289 697 5275 676 5269 625 5271 578 5298 575 5317 538 5474 475 5585 495 5635 476 5663 509 5706 488 5751 502 5788 493 5872 523 5907 510 5939 519 6015 467 6054 541 6169 558 6269 645 6289 677 6352 707ZM5246 815 5277 751 5277 683 5286 703 5281 774 5259 818 5246 815Z","xrussia":"M6624 419 6621 394 6598 377 6607 354 6583 338 6552 347 6576 287 6563 269 6590 252 6593 213 6529 171 6532 141 6498 142 6494 129 6504 119 6506 96 6528 86 6527 68 6537 61 6532 58 6585 42 6560 26 6556 0 6624 0 6624 419ZM5605 1093 5019 1070 4990 1063 5045 1002 5058 968 5050 933 5061 911 5160 907 5246 815 5259 819 5169 910 5278 930 5308 911 5297 837 5311 838 5313 825 5334 813 5359 841 5456 872 5465 890 5566 879 5579 912 5616 934 5618 967 5592 996 5588 1064 5605 1093Z","cz":"M4054 2142 4065 2141 4088 2142 4088 2126 4091 2121 4091 2112 4084 2105 4084 2102 4091 2098 4092 2094 4096 2097 4106 2099 4108 2102 4112 2106 4115 2105 4117 2098 4119 2097 4122 2098 4124 2106 4136 2107 4141 2109 4144 2114 4144 2117 4141 2126 4141 2130 4148 2143 4158 2150 4160 2156 4159 2165 4161 2167 4164 2168 4169 2161 4178 2160 4216 2173 4223 2180 4246 2177 4257 2198 4263 2198 4275 2194 4281 2197 4286 2209 4286 2213 4282 2216 4283 2219 4291 2217 4303 2206 4312 2207 4321 2213 4324 2212 4326 2209 4329 2202 4331 2202 4338 2202 4351 2207 4368 2224 4369 2229 4363 2232 4364 2235 4362 2240 4363 2244 4355 2252 4343 2252 4338 2258 4328 2264 4329 2269 4325 2268 4324 2273 4325 2278 4331 2279 4335 2289 4338 2291 4343 2288 4353 2289 4355 2295 4355 2300 4359 2304 4372 2311 4385 2332 4391 2338 4397 2357 4407 2368 4415 2372 4423 2371 4429 2363 4436 2357 4441 2348 4446 2344 4458 2342 4465 2335 4472 2336 4474 2330 4477 2330 4481 2336 4483 2337 4484 2334 4479 2315 4467 2304 4461 2287 4455 2278 4455 2273 4460 2270 4465 2271 4473 2276 4478 2275 4498 2281 4507 2287 4518 2286 4518 2291 4522 2299 4529 2303 4547 2306 4543 2307 4546 2311 4547 2319 4550 2324 4552 2319 4556 2318 4561 2322 4563 2327 4565 2328 4573 2320 4582 2320 4599 2323 4604 2321 4613 2311 4615 2306 4619 2306 4625 2313 4621 2324 4627 2335 4625 2339 4613 2348 4596 2351 4594 2354 4595 2356 4604 2368 4610 2369 4613 2368 4624 2371 4622 2374 4622 2377 4626 2382 4630 2393 4645 2408 4652 2409 4659 2407 4664 2402 4676 2401 4683 2398 4681 2393 4677 2393 4676 2386 4683 2388 4694 2395 4693 2400 4695 2403 4707 2406 4716 2412 4726 2416 4729 2425 4733 2428 4736 2427 4741 2422 4740 2421 4748 2420 4770 2431 4775 2431 4782 2426 4785 2428 4787 2433 4787 2442 4791 2444 4787 2450 4787 2458 4794 2477 4796 2486 4800 2490 4809 2491 4818 2499 4827 2497 4831 2502 4831 2512 4835 2520 4838 2536 4838 2547 4827 2549 4819 2556 4813 2556 4801 2551 4793 2554 4784 2553 4780 2556 4778 2566 4770 2571 4757 2585 4751 2583 4751 2597 4740 2606 4713 2617 4707 2623 4702 2630 4699 2639 4696 2657 4696 2672 4695 2679 4690 2686 4685 2691 4679 2694 4663 2694 4657 2702 4653 2720 4649 2723 4636 2724 4633 2726 4627 2738 4623 2741 4585 2756 4578 2755 4570 2747 4554 2754 4532 2743 4523 2740 4514 2742 4503 2750 4500 2758 4491 2768 4486 2776 4477 2805 4471 2813 4470 2819 4464 2811 4461 2791 4456 2784 4442 2787 4432 2781 4418 2780 4415 2778 4412 2766 4390 2759 4380 2760 4375 2759 4371 2761 4359 2781 4321 2776 4303 2777 4293 2773 4273 2758 4273 2754 4272 2753 4268 2754 4268 2751 4267 2750 4262 2750 4264 2747 4255 2745 4251 2738 4245 2738 4233 2744 4224 2743 4209 2734 4193 2727 4179 2716 4162 2709 4148 2707 4145 2704 4143 2705 4142 2711 4139 2714 4119 2719 4121 2710 4118 2702 4103 2701 4092 2697 4087 2698 4087 2702 4084 2709 4085 2735 4080 2757 4080 2761 4082 2766 4080 2771 4076 2772 4065 2767 4053 2767 4049 2777 4048 2783 4037 2792 4034 2798 4033 2823 4028 2827 4025 2827 4021 2819 4014 2820 4014 2817 4012 2814 4001 2818 3990 2813 3986 2807 3983 2809 3979 2821 3976 2824 3958 2833 3939 2826 3911 2823 3903 2818 3899 2812 3898 2808 3903 2801 3899 2797 3895 2790 3873 2774 3861 2770 3857 2766 3843 2740 3829 2736 3823 2727 3821 2722 3821 2716 3817 2716 3802 2709 3798 2713 3796 2719 3785 2712 3777 2702 3777 2694 3774 2688 3760 2672 3754 2668 3742 2668 3737 2665 3731 2653 3713 2629 3704 2620 3702 2611 3687 2600 3677 2599 3678 2603 3674 2603 3662 2602 3655 2597 3649 2583 3645 2579 3636 2574 3630 2567 3629 2547 3623 2546 3621 2543 3617 2535 3614 2521 3605 2514 3606 2511 3604 2510 3605 2506 3604 2499 3589 2490 3582 2477 3584 2473 3596 2466 3597 2451 3601 2452 3609 2434 3608 2427 3597 2420 3599 2413 3598 2409 3595 2406 3588 2405 3585 2402 3555 2387 3554 2379 3544 2369 3542 2360 3543 2349 3539 2342 3525 2331 3523 2327 3528 2321 3529 2317 3528 2313 3522 2305 3536 2306 3540 2309 3542 2319 3554 2324 3553 2327 3551 2329 3558 2337 3560 2349 3563 2352 3565 2352 3568 2350 3567 2340 3567 2335 3568 2332 3572 2327 3572 2322 3579 2316 3584 2305 3598 2297 3598 2293 3600 2289 3607 2283 3629 2280 3642 2282 3651 2271 3661 2270 3666 2267 3686 2279 3692 2279 3701 2270 3704 2252 3707 2251 3712 2253 3722 2250 3733 2251 3738 2247 3741 2242 3747 2225 3758 2229 3761 2227 3765 2219 3774 2211 3777 2213 3781 2220 3786 2222 3789 2221 3799 2211 3798 2207 3804 2201 3805 2197 3802 2193 3810 2188 3837 2186 3852 2182 3864 2183 3874 2177 3873 2171 3875 2166 3882 2166 3887 2161 3893 2159 3903 2159 3934 2145 3942 2136 3949 2135 3964 2136 3970 2131 3971 2124 3959 2119 3954 2114 3954 2111 3956 2109 3943 2105 3948 2094 3953 2089 3959 2088 3966 2090 3972 2096 3974 2096 3980 2094 3987 2094 3989 2093 3990 2089 3995 2097 4002 2100 4009 2107 4009 2115 4004 2126 4006 2128 4019 2124 4021 2127 4016 2139 4015 2144 4016 2146 4026 2149 4033 2155 4044 2157 4048 2156 4054 2142Z","de":"M2436 2461 2415 2457 2403 2448 2397 2449 2394 2442 2384 2437 2381 2434 2375 2418 2372 2413 2369 2417 2365 2406 2362 2401 2360 2389 2357 2386 2360 2381 2358 2381 2360 2368 2363 2360 2360 2356 2362 2351 2367 2349 2370 2345 2369 2338 2367 2336 2375 2327 2388 2323 2391 2320 2390 2317 2391 2314 2394 2309 2396 2307 2403 2309 2409 2308 2411 2305 2411 2301 2404 2290 2407 2270 2402 2266 2401 2260 2404 2256 2388 2252 2379 2254 2374 2248 2375 2245 2371 2243 2372 2241 2369 2237 2373 2232 2383 2224 2387 2217 2386 2216 2373 2215 2369 2213 2367 2209 2369 2207 2354 2186 2340 2187 2340 2179 2337 2177 2337 2171 2332 2162 2335 2162 2338 2160 2338 2151 2340 2148 2347 2147 2349 2144 2351 2139 2348 2133 2351 2128 2338 2121 2337 2114 2339 2109 2339 2108 2332 2109 2324 2107 2313 2110 2313 2103 2309 2087 2315 2085 2318 2086 2322 2091 2326 2091 2334 2078 2353 2064 2364 2058 2367 2054 2362 2051 2369 2046 2364 2045 2355 2051 2350 2049 2348 2043 2349 2036 2351 2030 2357 2022 2367 2005 2376 1996 2377 1986 2379 1984 2376 1980 2378 1963 2376 1947 2355 1921 2355 1913 2358 1907 2344 1901 2340 1896 2342 1887 2341 1885 2334 1881 2326 1880 2327 1876 2331 1873 2331 1867 2328 1861 2324 1858 2325 1855 2328 1853 2354 1844 2369 1848 2356 1834 2362 1831 2382 1841 2390 1840 2394 1846 2405 1849 2405 1854 2412 1852 2414 1849 2412 1842 2428 1846 2441 1837 2461 1831 2477 1830 2483 1827 2492 1815 2496 1812 2496 1808 2489 1799 2470 1790 2469 1785 2470 1782 2477 1780 2484 1769 2500 1766 2510 1752 2519 1748 2529 1736 2539 1729 2535 1720 2535 1714 2541 1702 2542 1690 2539 1683 2528 1665 2523 1669 2513 1670 2482 1664 2473 1658 2471 1642 2469 1637 2483 1632 2475 1625 2476 1618 2475 1615 2482 1609 2507 1607 2517 1610 2527 1609 2536 1612 2540 1606 2545 1553 2548 1544 2564 1520 2569 1510 2571 1490 2567 1456 2569 1450 2571 1440 2571 1427 2575 1424 2578 1418 2579 1414 2578 1411 2585 1403 2594 1404 2604 1409 2600 1403 2592 1400 2548 1399 2541 1396 2537 1387 2537 1365 2543 1346 2545 1343 2556 1345 2560 1339 2560 1335 2553 1330 2550 1328 2550 1324 2577 1300 2593 1294 2622 1291 2626 1295 2631 1296 2660 1291 2718 1283 2734 1288 2733 1298 2738 1309 2746 1319 2752 1323 2751 1328 2758 1331 2760 1334 2760 1339 2758 1342 2750 1347 2739 1350 2745 1363 2747 1366 2755 1364 2764 1371 2768 1377 2773 1378 2778 1376 2785 1368 2789 1358 2790 1347 2785 1341 2773 1342 2773 1338 2775 1333 2776 1323 2778 1319 2780 1316 2792 1315 2799 1320 2803 1327 2835 1337 2835 1339 2826 1348 2823 1354 2822 1363 2822 1379 2823 1387 2826 1393 2827 1385 2825 1358 2827 1351 2836 1345 2838 1336 2828 1317 2823 1300 2822 1295 2823 1285 2831 1269 2836 1251 2839 1243 2846 1236 2855 1232 2861 1234 2866 1239 2880 1247 2896 1251 2918 1247 2926 1248 2929 1244 2945 1241 2960 1241 2964 1239 2976 1241 2982 1247 3001 1277 3017 1293 3020 1302 3036 1323 3044 1325 3058 1333 3082 1338 3085 1337 3082 1333 3075 1329 3058 1327 3051 1325 3037 1316 3029 1310 3026 1287 3008 1276 3003 1266 2999 1251 2992 1248 2980 1239 2966 1233 2940 1232 2928 1228 2924 1232 2919 1231 2906 1219 2890 1189 2901 1185 2914 1192 2918 1193 2922 1191 2926 1175 2926 1171 2917 1162 2918 1156 2907 1156 2896 1163 2886 1146 2893 1130 2891 1123 2907 1118 2915 1105 2911 1105 2899 1113 2900 1109 2884 1112 2872 1112 2860 1119 2855 1118 2849 1113 2845 1106 2844 1099 2847 1095 2853 1093 2863 1092 2863 1090 2854 1087 2851 1090 2850 1084 2854 1078 2858 1080 2874 1076 2896 1076 2900 1074 2912 1066 2924 1060 2925 1055 2925 1048 2920 1041 2904 1026 2900 1019 2895 1018 2889 1021 2887 1018 2894 1014 2887 998 2884 994 2862 979 2863 972 2854 954 2853 947 2853 940 2856 931 2870 933 2889 928 2961 945 2964 947 2966 958 2970 960 2987 959 2997 954 3001 957 3011 957 3030 946 3036 940 3036 951 3046 954 3058 954 3066 958 3079 965 3083 973 3097 969 3096 963 3101 963 3107 966 3112 971 3114 981 3117 986 3121 989 3119 991 3112 989 3107 994 3104 994 3104 998 3116 996 3119 1000 3124 998 3125 1000 3123 1004 3125 1008 3125 1014 3123 1032 3117 1043 3111 1048 3103 1052 3086 1055 3086 1057 3095 1061 3142 1051 3145 1052 3157 1062 3153 1065 3156 1077 3154 1081 3152 1085 3145 1088 3145 1092 3147 1094 3145 1103 3149 1101 3152 1098 3157 1088 3160 1079 3163 1074 3170 1074 3180 1067 3192 1069 3203 1078 3234 1090 3252 1105 3260 1107 3269 1105 3286 1092 3300 1086 3316 1084 3316 1086 3307 1087 3314 1087 3318 1090 3333 1082 3339 1084 3329 1094 3325 1092 3328 1097 3330 1115 3329 1119 3330 1132 3330 1138 3325 1145 3302 1158 3295 1167 3291 1169 3281 1173 3276 1171 3264 1185 3269 1197 3278 1201 3288 1201 3290 1211 3293 1212 3297 1212 3305 1204 3323 1198 3347 1195 3349 1197 3352 1203 3359 1205 3359 1213 3360 1216 3362 1218 3370 1218 3377 1212 3382 1218 3390 1218 3398 1227 3401 1228 3405 1214 3404 1209 3409 1206 3408 1199 3415 1193 3413 1189 3420 1191 3424 1188 3427 1180 3434 1175 3435 1171 3434 1169 3441 1158 3447 1154 3454 1153 3471 1155 3517 1146 3524 1142 3525 1150 3525 1166 3530 1171 3528 1167 3527 1159 3525 1156 3528 1153 3533 1150 3535 1146 3527 1148 3528 1145 3544 1127 3563 1118 3574 1109 3581 1096 3593 1081 3602 1066 3605 1058 3611 1054 3611 1055 3610 1055 3614 1061 3622 1064 3666 1064 3674 1068 3678 1065 3684 1066 3687 1070 3682 1074 3677 1075 3656 1073 3643 1070 3638 1074 3629 1073 3626 1074 3626 1078 3624 1076 3620 1078 3621 1082 3624 1083 3623 1083 3623 1084 3615 1083 3612 1085 3610 1088 3607 1085 3603 1083 3593 1084 3589 1092 3590 1096 3584 1094 3583 1096 3584 1100 3584 1104 3578 1107 3581 1114 3581 1117 3579 1119 3587 1125 3592 1126 3596 1123 3591 1123 3587 1119 3590 1113 3599 1107 3600 1100 3617 1092 3612 1090 3612 1088 3619 1088 3619 1086 3623 1089 3639 1083 3638 1078 3640 1077 3647 1076 3647 1078 3642 1081 3640 1088 3645 1080 3650 1087 3652 1084 3657 1086 3660 1083 3666 1093 3673 1093 3680 1088 3681 1083 3688 1076 3704 1068 3708 1070 3706 1072 3706 1076 3708 1080 3710 1083 3720 1088 3717 1094 3718 1099 3723 1107 3724 1116 3735 1117 3735 1119 3730 1121 3736 1121 3758 1130 3765 1142 3769 1146 3765 1150 3769 1150 3777 1146 3781 1148 3777 1154 3779 1156 3784 1154 3787 1163 3796 1173 3800 1173 3800 1171 3795 1165 3795 1163 3819 1158 3840 1148 3842 1149 3838 1152 3838 1154 3859 1169 3852 1186 3847 1189 3857 1200 3866 1204 3868 1211 3867 1213 3878 1217 3879 1220 3875 1226 3861 1237 3859 1241 3861 1244 3868 1247 3874 1255 3878 1257 3880 1257 3894 1268 3900 1269 3904 1274 3908 1273 3917 1277 3933 1278 3939 1277 3942 1272 3948 1275 3949 1279 3938 1288 3948 1290 3948 1303 3955 1321 3955 1341 3956 1348 3961 1354 3962 1360 3967 1367 3969 1382 3974 1405 3975 1416 3983 1425 3976 1436 3972 1439 3971 1443 3970 1447 3973 1461 3964 1485 3946 1500 3924 1512 3929 1527 3929 1531 3928 1537 3921 1545 3923 1549 3927 1552 3939 1555 3945 1562 3971 1579 3981 1594 3987 1598 3992 1605 4004 1609 4022 1627 4017 1638 4016 1645 4019 1648 4020 1651 4012 1665 4002 1673 4003 1685 4011 1707 4011 1713 4015 1717 4033 1724 4035 1729 4035 1736 4032 1740 4035 1746 4030 1763 4033 1768 4045 1777 4040 1784 4038 1792 4034 1799 4033 1821 4030 1826 4024 1836 4013 1847 4010 1853 4011 1859 4021 1869 4023 1885 4037 1897 4040 1903 4042 1910 4042 1918 4040 1924 4035 1930 4034 1936 4035 1941 4040 1945 4052 1949 4061 1955 4077 1962 4083 1970 4081 1973 4084 2000 4096 2018 4094 2027 4096 2029 4092 2035 4088 2052 4088 2063 4084 2068 4083 2081 4064 2125 4054 2137 4054 2142 4051 2150 4048 2156 4044 2157 4033 2155 4026 2149 4016 2146 4015 2144 4016 2139 4021 2127 4019 2124 4006 2128 4004 2126 4009 2115 4009 2107 4002 2100 3995 2097 3990 2089 3989 2093 3987 2094 3980 2094 3974 2096 3972 2096 3966 2090 3959 2088 3953 2089 3948 2094 3943 2105 3956 2109 3954 2111 3954 2114 3959 2119 3971 2124 3970 2131 3964 2136 3949 2135 3942 2136 3934 2145 3903 2159 3893 2159 3887 2161 3882 2166 3875 2166 3873 2171 3874 2177 3864 2183 3852 2182 3837 2186 3810 2188 3802 2193 3805 2197 3804 2201 3798 2207 3799 2211 3789 2221 3786 2222 3781 2220 3777 2213 3774 2211 3765 2219 3761 2227 3758 2229 3747 2225 3741 2242 3738 2247 3733 2251 3722 2250 3715 2253 3707 2251 3704 2252 3701 2270 3692 2279 3686 2279 3666 2267 3661 2270 3651 2271 3642 2282 3629 2280 3607 2283 3600 2289 3598 2293 3598 2297 3584 2305 3579 2316 3572 2322 3572 2327 3568 2332 3567 2335 3567 2340 3568 2350 3565 2352 3563 2352 3560 2349 3558 2337 3551 2329 3553 2327 3554 2324 3542 2319 3540 2309 3536 2306 3522 2305 3528 2313 3529 2317 3528 2321 3523 2327 3525 2331 3539 2342 3543 2349 3542 2360 3544 2369 3554 2379 3555 2387 3585 2402 3588 2405 3595 2406 3598 2409 3599 2413 3597 2420 3608 2427 3609 2434 3601 2452 3597 2451 3596 2466 3584 2473 3582 2477 3589 2490 3604 2499 3605 2502 3604 2510 3606 2511 3605 2514 3614 2521 3617 2535 3621 2543 3623 2546 3629 2547 3630 2567 3633 2571 3636 2574 3645 2579 3649 2583 3655 2597 3659 2600 3674 2603 3678 2603 3677 2599 3680 2598 3690 2602 3702 2611 3704 2620 3713 2629 3731 2653 3737 2665 3742 2668 3754 2668 3760 2672 3774 2688 3777 2694 3777 2702 3779 2707 3791 2716 3796 2719 3798 2713 3802 2709 3817 2716 3821 2716 3821 2722 3823 2727 3829 2736 3843 2740 3857 2766 3861 2770 3854 2785 3861 2791 3858 2797 3859 2807 3857 2821 3853 2829 3849 2832 3845 2832 3842 2843 3833 2839 3823 2830 3803 2825 3791 2828 3788 2832 3791 2845 3787 2857 3787 2871 3785 2874 3784 2882 3781 2887 3762 2904 3755 2908 3728 2913 3708 2921 3689 2937 3675 2941 3667 2952 3651 2966 3653 2978 3669 2995 3675 3011 3688 3023 3695 3038 3700 3046 3687 3067 3686 3075 3681 3083 3684 3086 3695 3089 3706 3086 3711 3091 3716 3102 3716 3113 3713 3120 3709 3125 3710 3132 3707 3137 3707 3143 3709 3152 3704 3159 3700 3160 3696 3158 3689 3158 3679 3150 3668 3139 3664 3138 3659 3134 3658 3126 3660 3119 3666 3116 3654 3105 3655 3100 3634 3097 3624 3101 3615 3109 3604 3111 3593 3103 3590 3093 3586 3092 3575 3096 3564 3093 3553 3096 3551 3095 3551 3091 3553 3085 3553 3081 3542 3088 3542 3092 3547 3098 3547 3109 3541 3119 3495 3117 3478 3120 3472 3128 3461 3125 3433 3123 3427 3129 3424 3139 3419 3146 3406 3149 3397 3147 3393 3148 3384 3159 3388 3162 3389 3164 3387 3167 3372 3169 3363 3180 3358 3182 3354 3181 3354 3173 3350 3171 3328 3183 3308 3183 3305 3181 3304 3177 3305 3174 3304 3170 3295 3160 3285 3154 3283 3152 3291 3145 3287 3142 3279 3141 3271 3145 3266 3146 3264 3145 3262 3141 3236 3131 3231 3131 3222 3141 3211 3140 3206 3136 3207 3130 3206 3126 3201 3127 3198 3128 3201 3137 3199 3152 3203 3156 3206 3162 3206 3168 3201 3181 3198 3186 3189 3190 3185 3201 3177 3209 3164 3217 3149 3219 3147 3218 3150 3213 3154 3212 3155 3209 3154 3205 3158 3193 3158 3188 3154 3186 3146 3188 3143 3191 3139 3190 3133 3192 3128 3178 3133 3172 3122 3153 3116 3157 3114 3156 3114 3152 3107 3143 3107 3138 3102 3140 3090 3138 3085 3140 3081 3137 3080 3127 3078 3125 3072 3124 3065 3131 3060 3141 3054 3143 3042 3143 3030 3140 2975 3105 2961 3103 2958 3099 2926 3096 2912 3104 2900 3103 2891 3096 2891 3094 2894 3093 2883 3084 2878 3084 2876 3090 2878 3092 2867 3092 2867 3088 2864 3083 2868 3076 2867 3073 2860 3072 2858 3066 2853 3063 2851 3065 2851 3071 2848 3073 2846 3071 2845 3062 2842 3060 2833 3061 2835 3066 2832 3068 2818 3071 2814 3077 2813 3083 2806 3088 2804 3092 2805 3097 2804 3100 2817 3108 2820 3108 2829 3103 2839 3101 2846 3103 2845 3110 2844 3107 2840 3110 2842 3113 2841 3120 2839 3122 2837 3123 2830 3113 2823 3114 2818 3118 2815 3125 2797 3126 2788 3123 2784 3115 2773 3113 2762 3115 2759 3119 2750 3124 2747 3129 2736 3132 2710 3132 2708 3124 2693 3122 2686 3131 2682 3133 2666 3137 2651 3131 2657 3131 2659 3129 2661 3121 2647 3125 2649 3121 2648 3118 2637 3100 2635 3099 2633 3088 2637 3081 2635 3065 2639 3051 2642 3048 2643 3045 2642 3035 2646 3028 2647 3018 2652 3012 2654 3009 2654 2999 2645 2984 2644 2972 2646 2966 2651 2954 2652 2946 2667 2924 2670 2907 2677 2902 2679 2898 2679 2894 2677 2878 2679 2867 2683 2859 2683 2853 2691 2844 2689 2836 2691 2816 2699 2802 2705 2800 2719 2784 2721 2781 2722 2773 2731 2772 2735 2763 2745 2758 2757 2729 2766 2712 2764 2710 2745 2706 2715 2689 2700 2690 2684 2685 2675 2689 2666 2687 2659 2689 2656 2688 2651 2681 2639 2678 2632 2672 2625 2662 2627 2659 2625 2655 2614 2652 2613 2649 2605 2650 2601 2652 2598 2660 2590 2662 2586 2669 2580 2666 2563 2666 2557 2663 2550 2658 2547 2659 2547 2664 2541 2668 2537 2664 2534 2656 2535 2645 2531 2645 2516 2638 2501 2637 2499 2641 2501 2651 2498 2656 2477 2652 2475 2648 2476 2641 2475 2636 2470 2638 2468 2627 2463 2624 2463 2619 2447 2602 2445 2599 2446 2596 2449 2596 2451 2593 2439 2580 2440 2578 2438 2572 2435 2569 2416 2560 2405 2563 2405 2552 2407 2527 2416 2516 2419 2508 2419 2506 2416 2503 2419 2499 2434 2490 2432 2487 2435 2486 2433 2480 2433 2477 2435 2476 2434 2471 2436 2461ZM3934 1226 3931 1228 3934 1232 3936 1237 3914 1239 3906 1236 3896 1244 3885 1247 3873 1247 3866 1245 3862 1241 3868 1237 3882 1232 3883 1230 3885 1221 3878 1209 3878 1201 3892 1203 3889 1213 3889 1218 3892 1213 3894 1212 3902 1212 3899 1216 3906 1218 3905 1214 3907 1207 3907 1199 3904 1194 3899 1195 3893 1183 3886 1180 3880 1183 3882 1189 3875 1197 3868 1199 3869 1195 3873 1189 3872 1185 3870 1185 3862 1188 3856 1195 3853 1193 3859 1177 3861 1170 3859 1165 3849 1154 3850 1150 3854 1148 3857 1146 3861 1148 3868 1165 3874 1169 3900 1182 3938 1218 3934 1226ZM3826 1102 3836 1096 3836 1094 3828 1094 3824 1098 3819 1094 3799 1096 3795 1098 3786 1107 3781 1115 3772 1118 3771 1125 3774 1123 3772 1121 3784 1120 3785 1127 3784 1130 3781 1132 3769 1129 3762 1125 3767 1115 3762 1119 3763 1121 3759 1121 3754 1123 3749 1119 3743 1117 3741 1115 3741 1111 3739 1110 3731 1113 3730 1110 3731 1108 3737 1109 3737 1107 3725 1099 3727 1092 3731 1087 3736 1085 3741 1088 3743 1086 3746 1088 3754 1084 3751 1084 3748 1082 3748 1074 3746 1074 3743 1070 3732 1072 3737 1064 3753 1059 3753 1057 3755 1055 3747 1052 3746 1049 3747 1048 3747 1045 3738 1048 3734 1044 3733 1038 3730 1037 3749 1033 3758 1038 3760 1044 3762 1040 3760 1035 3767 1028 3774 1024 3769 1035 3772 1037 3769 1043 3777 1041 3778 1037 3772 1035 3772 1033 3775 1030 3783 1043 3782 1047 3786 1052 3800 1054 3799 1051 3803 1045 3803 1043 3799 1033 3803 1030 3803 1029 3801 1029 3797 1033 3788 1033 3784 1027 3779 1026 3774 1016 3767 1024 3755 1032 3751 1030 3751 1027 3752 1021 3757 1014 3759 1007 3746 1010 3746 1006 3751 1001 3778 993 3784 993 3788 996 3788 998 3778 1005 3777 1009 3779 1019 3781 1022 3793 1027 3818 1023 3826 1024 3833 1030 3834 1038 3828 1045 3816 1054 3814 1058 3816 1069 3821 1076 3834 1080 3838 1083 3847 1095 3851 1096 3844 1105 3842 1117 3836 1115 3840 1114 3840 1109 3834 1112 3828 1111 3828 1109 3839 1104 3840 1100 3826 1102ZM3725 1024 3724 1035 3722 1041 3716 1047 3715 1059 3714 1059 3714 1049 3722 1021 3727 1018 3732 1018 3732 1020 3732 1023 3731 1023 3731 1027 3730 1027 3730 1021 3725 1024ZM3416 1183 3416 1174 3432 1166 3420 1178 3417 1183 3416 1183ZM3388 1199 3396 1193 3403 1191 3409 1193 3401 1212 3399 1212 3398 1210 3400 1204 3399 1201 3396 1203 3398 1208 3395 1210 3391 1210 3385 1206 3388 1199ZM3373 1076 3349 1072 3345 1074 3347 1076 3334 1076 3332 1073 3333 1067 3331 1064 3323 1063 3318 1066 3317 1062 3314 1063 3314 1059 3318 1047 3326 1041 3336 1039 3352 1046 3359 1051 3373 1076ZM2914 1043 2914 1047 2905 1057 2892 1060 2889 1059 2886 1055 2889 1054 2888 1051 2886 1049 2899 1041 2914 1043ZM2864 1032 2863 1043 2858 1050 2849 1052 2844 1046 2845 1041 2849 1039 2864 1032ZM2797 926 2804 932 2813 934 2855 932 2851 935 2826 934 2815 940 2801 940 2798 937 2793 937 2788 940 2786 943 2786 967 2783 977 2782 973 2782 965 2784 933 2785 926 2801 890 2809 880 2818 885 2806 886 2804 887 2810 888 2811 891 2810 895 2802 899 2798 904 2796 910 2798 915 2797 926ZM2835 974 2840 976 2844 981 2838 994 2816 992 2804 985 2813 975 2825 973 2835 974ZM2802 1008 2806 1010 2797 1014 2792 1011 2785 1000 2790 990 2798 985 2798 987 2792 992 2802 1008ZM2754 1280 2762 1279 2766 1282 2761 1282 2757 1286 2753 1284 2751 1286 2754 1280ZM2699 1264 2703 1261 2708 1261 2719 1265 2703 1263 2703 1267 2699 1264ZM2714 1141 2715 1143 2712 1144 2710 1142 2714 1141ZM2708 1146 2705 1143 2704 1142 2708 1143 2708 1146ZM2667 1265 2675 1264 2691 1265 2691 1267 2679 1272 2673 1272 2668 1269 2665 1273 2662 1272 2667 1265ZM2651 1271 2655 1274 2655 1275 2633 1276 2633 1282 2625 1281 2624 1277 2628 1272 2651 1271ZM2607 1280 2615 1280 2618 1282 2615 1284 2604 1282 2607 1280ZM2568 1283 2578 1281 2600 1282 2600 1283 2590 1287 2567 1290 2559 1288 2568 1283ZM2515 1295 2542 1292 2550 1294 2508 1298 2515 1295ZM2494 1319 2479 1323 2479 1325 2482 1326 2485 1331 2480 1327 2475 1329 2470 1327 2467 1324 2466 1320 2484 1315 2491 1314 2494 1319Z","xestonia":"M5907 37 5921 0 6015 0 5949 16 5919 42 5907 37ZM6556 0 6560 26 6585 42 6532 58 6537 61 6527 68 6528 86 6504 98 6504 119 6494 125 6498 142 6446 135 6405 112 6390 129 6332 145 6240 68 6238 47 6194 43 6182 23 6157 26 6124 0 6556 0ZM6093 0 6082 5 6078 0 6093 0ZM5495 2 5465 25 5448 8 5457 0 5495 2ZM5694 53 5703 64 5693 60 5694 53Z","xlatvia":"M6532 141 6529 171 6594 220 6590 252 6563 269 6576 287 6552 347 6583 338 6607 354 6598 377 6621 394 6624 420 6624 563 6555 623 6545 662 6426 652 6379 695 6328 697 6289 677 6269 645 6169 558 6054 541 6015 467 5939 519 5907 510 5872 523 5788 493 5751 502 5706 488 5663 509 5635 476 5585 495 5474 475 5325 532 5289 577 5271 578 5255 530 5262 444 5266 478 5276 479 5272 449 5259 435 5272 393 5271 351 5335 297 5345 208 5402 128 5455 120 5550 77 5574 74 5571 106 5583 124 5675 189 5701 271 5785 310 5836 296 5919 231 5925 211 5918 116 5901 47 5988 3 6124 0 6157 26 6182 23 6194 43 6238 47 6240 68 6332 145 6390 129 6405 112 6446 135 6532 141Z","xnorway":"M2542 0 2534 2 2532 1 2542 0Z","xsweden":"M4423 1 4422 0 4423 1ZM4413 0 4430 9 4439 25 4428 21 4434 37 4420 24 4406 31 4404 21 4412 23 4387 1 4401 19 4398 32 4376 31 4423 77 4368 31 4425 89 4399 87 4409 112 4396 122 4394 112 4387 112 4387 130 4409 133 4420 159 4410 169 4418 175 4393 185 4396 204 4378 217 4377 247 4400 287 4372 284 4378 315 4366 360 4378 367 4357 371 4357 404 4334 407 4294 523 4262 569 4245 568 4249 550 4218 542 4207 552 4206 538 4163 558 4149 556 4149 544 4129 554 4106 544 4101 554 4033 552 4030 565 4047 591 4036 599 4016 597 4014 583 3994 588 3937 654 3935 682 3968 737 3936 780 3828 774 3762 797 3698 779 3669 785 3675 770 3699 765 3686 736 3713 692 3687 675 3687 650 3667 634 3595 509 3645 533 3666 529 3668 516 3628 474 3646 460 3680 464 3689 436 3677 405 3650 406 3624 354 3577 323 3574 296 3550 272 3546 245 3536 244 3544 236 3527 229 3537 227 3525 225 3536 212 3517 195 3528 182 3519 182 3525 173 3518 162 3503 196 3488 182 3496 153 3488 143 3491 114 3481 118 3475 101 3492 89 3450 90 3470 65 3440 48 3460 29 3456 18 3466 0 4413 0ZM4890 7 4937 11 4902 22 4896 46 4878 28 4890 7ZM4873 27 4888 52 4868 58 4859 81 4834 80 4824 115 4834 118 4827 158 4853 168 4857 182 4826 191 4806 211 4815 227 4755 257 4765 262 4746 271 4742 291 4754 299 4743 299 4737 316 4703 323 4733 272 4715 280 4721 260 4695 222 4711 186 4698 154 4701 135 4766 59 4795 49 4812 23 4833 52 4842 25 4873 27ZM4502 194 4474 281 4462 289 4468 295 4456 309 4448 352 4436 361 4397 496 4370 534 4368 424 4407 338 4429 329 4472 234 4474 209 4492 193 4502 194ZM4232 565 4228 578 4217 568 4222 563 4232 565ZM3455 0 3452 3 3450 0 3455 0ZM3444 0 3425 19 3412 2 3444 0Z","lu":"M2361 2364 2358 2381 2360 2381 2357 2386 2360 2389 2362 2401 2365 2406 2369 2417 2372 2413 2375 2418 2381 2434 2384 2437 2394 2442 2397 2449 2403 2448 2415 2457 2428 2458 2436 2461 2434 2471 2435 2476 2433 2477 2435 2486 2432 2487 2434 2490 2419 2499 2416 2503 2419 2506 2419 2508 2416 2516 2407 2527 2405 2552 2405 2563 2396 2560 2386 2553 2376 2550 2365 2552 2366 2554 2359 2555 2358 2557 2358 2561 2353 2564 2330 2567 2327 2559 2324 2555 2307 2550 2297 2538 2302 2536 2306 2532 2308 2527 2305 2525 2315 2507 2315 2503 2309 2501 2307 2498 2308 2496 2308 2492 2311 2490 2309 2486 2306 2486 2300 2483 2300 2479 2295 2468 2287 2464 2283 2452 2287 2448 2285 2446 2286 2442 2291 2443 2282 2436 2283 2433 2290 2421 2291 2417 2295 2413 2298 2412 2301 2407 2299 2403 2299 2399 2306 2395 2306 2386 2311 2380 2313 2371 2327 2362 2330 2351 2338 2348 2341 2354 2346 2356 2355 2352 2357 2355 2358 2363 2361 2364Z","be":"M1660 2074 1672 2068 1698 2049 1778 2001 1822 1987 1823 1999 1822 2013 1825 2021 1830 2026 1836 2028 1842 2029 1851 2028 1852 2018 1854 2016 1872 2013 1901 2021 1904 2024 1906 2027 1906 2034 1911 2039 1934 2038 1939 2037 1947 2030 1972 2018 1981 2011 1989 2001 1991 1990 1996 1993 1998 2002 2008 2011 2008 2015 2006 2020 2008 2019 2012 2011 2005 2007 2003 1995 1999 1989 2005 1989 2016 1994 2025 1995 2029 1993 2029 1985 2022 1977 2024 1970 2022 1967 2043 1957 2048 1957 2052 1959 2050 1972 2054 1974 2062 1973 2071 1975 2076 1972 2091 1954 2100 1951 2107 1955 2109 1957 2109 1962 2107 1971 2109 1976 2098 1972 2097 1976 2115 1978 2125 1982 2130 1981 2134 1977 2142 1966 2146 1957 2149 1957 2155 1962 2159 1969 2156 1978 2156 1988 2163 1995 2167 2006 2170 2008 2181 2008 2185 2012 2185 2022 2219 2022 2235 2014 2239 2014 2244 2017 2247 2021 2250 2034 2254 2037 2265 2041 2271 2046 2285 2045 2289 2047 2295 2054 2305 2053 2307 2058 2304 2061 2304 2064 2308 2069 2300 2071 2301 2075 2300 2080 2297 2084 2295 2082 2294 2083 2292 2090 2294 2093 2292 2100 2284 2112 2292 2112 2284 2127 2278 2129 2264 2144 2265 2151 2268 2156 2280 2161 2278 2172 2281 2174 2285 2174 2290 2168 2298 2174 2337 2175 2337 2177 2340 2179 2340 2187 2351 2185 2354 2186 2358 2189 2369 2207 2367 2209 2369 2213 2373 2215 2386 2216 2387 2217 2383 2224 2373 2232 2369 2237 2372 2241 2371 2243 2375 2245 2374 2248 2379 2254 2388 2252 2404 2256 2401 2260 2402 2266 2407 2270 2404 2290 2411 2301 2411 2305 2409 2308 2403 2309 2396 2307 2392 2311 2390 2317 2391 2320 2388 2323 2375 2327 2369 2333 2367 2336 2369 2338 2370 2345 2367 2349 2362 2351 2360 2356 2363 2360 2361 2364 2358 2363 2357 2355 2355 2352 2346 2356 2341 2354 2338 2348 2330 2351 2327 2362 2313 2371 2311 2380 2306 2386 2306 2395 2299 2399 2299 2403 2301 2407 2298 2412 2295 2413 2291 2417 2290 2421 2283 2433 2282 2436 2291 2443 2286 2442 2285 2446 2287 2448 2283 2452 2287 2464 2295 2468 2300 2479 2300 2483 2306 2486 2309 2486 2311 2490 2308 2492 2308 2496 2307 2498 2309 2501 2315 2503 2315 2510 2311 2513 2307 2523 2305 2525 2308 2527 2306 2532 2302 2536 2297 2538 2289 2535 2282 2541 2268 2537 2261 2543 2261 2546 2250 2543 2236 2552 2232 2550 2231 2548 2232 2539 2221 2519 2208 2512 2206 2516 2201 2516 2200 2512 2200 2508 2203 2506 2202 2501 2193 2492 2181 2495 2176 2494 2170 2488 2159 2474 2149 2470 2137 2461 2120 2465 2116 2464 2113 2461 2113 2449 2111 2446 2111 2442 2115 2435 2116 2426 2113 2420 2104 2417 2101 2412 2109 2389 2109 2381 2113 2373 2116 2375 2118 2358 2116 2356 2108 2356 2107 2352 2102 2354 2081 2375 2080 2377 2081 2386 2080 2395 2076 2403 2066 2406 2039 2419 2033 2420 2003 2412 1987 2414 1974 2407 1975 2408 1975 2399 1973 2398 1974 2395 1980 2388 1989 2382 1984 2362 1973 2362 1973 2356 1979 2336 1988 2328 1988 2324 1984 2320 1980 2318 1977 2319 1978 2323 1977 2325 1972 2323 1968 2312 1949 2297 1928 2302 1917 2296 1901 2296 1898 2297 1892 2308 1890 2309 1889 2311 1883 2304 1881 2292 1879 2266 1872 2257 1863 2254 1850 2254 1848 2252 1850 2246 1846 2244 1843 2244 1837 2249 1824 2253 1812 2248 1806 2242 1805 2229 1799 2203 1801 2199 1797 2188 1790 2185 1785 2175 1779 2166 1774 2165 1743 2175 1734 2189 1731 2191 1708 2180 1704 2170 1696 2163 1693 2158 1679 2155 1677 2149 1673 2146 1675 2140 1671 2127 1678 2118 1677 2111 1667 2100 1665 2094 1663 2081 1660 2074Z","xmacedonia":"M5213 4787 5280 4741 5317 4773 5329 4735 5346 4726 5393 4729 5442 4700 5467 4710 5508 4689 5559 4761 5620 4800 5211 4800 5213 4787Z","xalbania":"M4940 4797 4944 4769 4925 4743 5007 4604 5017 4624 5014 4643 5027 4660 5073 4633 5092 4647 5112 4704 5131 4705 5163 4737 5180 4800 4940 4797Z","xkosovo":"M5080 4632 5086 4604 5071 4577 5080 4568 5101 4577 5108 4559 5158 4544 5155 4515 5195 4475 5184 4441 5221 4421 5234 4435 5229 4449 5278 4473 5289 4502 5301 4501 5311 4534 5339 4544 5334 4577 5411 4606 5381 4684 5361 4698 5370 4726 5329 4735 5317 4773 5280 4741 5219 4776 5211 4800 5180 4800 5163 4737 5131 4705 5112 4704 5080 4632Z","xturkey":"M6420 4798 6438 4775 6464 4783 6476 4770 6505 4800 6420 4798Z","xspain":"M819 4387 828 4413 843 4409 853 4426 869 4415 896 4427 879 4476 885 4486 903 4490 906 4472 918 4467 913 4479 945 4498 1021 4516 1025 4534 1058 4568 1106 4547 1123 4564 1138 4561 1146 4585 1162 4595 1202 4582 1223 4599 1238 4585 1294 4595 1296 4553 1310 4547 1381 4569 1393 4588 1430 4588 1448 4622 1443 4641 1451 4649 1443 4654 1451 4670 1502 4649 1545 4669 1558 4695 1613 4671 1661 4702 1750 4659 1789 4671 1790 4695 1815 4703 1805 4728 1783 4723 1777 4734 1777 4758 1795 4780 1794 4800 0 4800 0 4324 18 4324 29 4301 63 4332 112 4332 114 4348 136 4339 296 4385 435 4356 422 4363 424 4373 471 4344 500 4359 487 4371 495 4376 583 4404 579 4387 595 4371 629 4364 645 4390 650 4376 754 4414 819 4387ZM1559 4667 1548 4661 1552 4654 1559 4667Z","xdenmark":"M2858 926 2853 893 2860 860 2837 857 2825 880 2817 869 2823 841 2862 858 2848 769 2813 761 2789 725 2774 733 2789 759 2746 735 2764 669 2752 604 2765 657 2804 627 2776 573 2757 566 2754 602 2749 593 2752 435 2762 398 2771 387 2767 408 2788 421 2788 434 2838 427 2845 450 2870 455 2877 431 2860 412 2906 388 2891 384 2914 359 2935 356 2957 388 2940 398 2934 430 2953 416 2946 414 2953 402 2976 410 2971 427 2986 441 2995 430 2980 432 2982 391 2955 393 2970 376 2957 358 2961 318 3008 293 3041 309 3057 288 3101 282 3077 268 2971 299 2945 282 2860 314 2846 345 2823 362 2820 385 2830 392 2807 393 2842 393 2846 411 2837 422 2797 392 2787 371 2775 367 2776 389 2773 369 2776 356 2848 263 3003 250 3034 227 3111 123 3156 120 3222 77 3244 79 3223 90 3201 129 3224 169 3222 229 3204 245 3185 297 3164 302 3116 272 3103 282 3118 275 3155 302 3178 305 3169 328 3184 385 3146 384 3079 408 3144 386 3182 389 3184 414 3159 433 3153 459 3182 419 3209 444 3278 440 3305 466 3295 500 3264 531 3261 554 3244 544 3251 533 3235 533 3224 547 3229 566 3221 570 3217 549 3187 540 3213 535 3215 517 3196 511 3160 556 3169 578 3162 595 3171 595 3153 650 3138 635 3091 644 3126 656 3121 670 3129 675 3119 690 3077 698 3031 686 3089 712 3020 753 3051 756 3037 772 3061 825 3056 841 3018 853 3022 860 3011 862 3032 874 3007 889 3036 885 3065 901 3071 931 3060 934 3068 949 3044 940 3042 920 3008 957 2985 960 2858 926ZM3478 968 3470 1004 3405 1012 3312 964 3333 950 3316 934 3318 924 3357 911 3428 956 3424 946 3440 940 3438 926 3478 968ZM3185 931 3218 944 3192 951 3154 907 3185 931ZM3605 894 3613 914 3575 912 3548 934 3530 928 3542 903 3563 903 3558 880 3605 894ZM3122 912 3130 936 3108 941 3093 932 3116 936 3074 925 3070 905 3088 915 3078 895 3045 883 3077 876 3122 912ZM3253 921 3304 854 3262 974 3253 979 3234 948 3258 934 3253 921ZM4120 862 4105 902 4030 870 4045 807 4120 862ZM2816 798 2806 786 2801 761 2818 772 2816 798ZM3262 875 3222 891 3133 874 3148 858 3135 844 3118 841 3122 862 3114 862 3114 836 3094 822 3095 795 3079 791 3086 780 3060 759 3081 768 3054 751 3069 737 3095 747 3177 714 3218 740 3199 762 3209 767 3236 752 3228 743 3237 742 3240 716 3262 754 3229 761 3225 767 3250 765 3280 813 3269 809 3276 836 3262 875ZM3638 718 3615 735 3608 714 3626 690 3638 718ZM3229 636 3217 615 3223 601 3239 636 3248 636 3231 672 3217 653 3229 636ZM3484 918 3540 948 3499 992 3497 1029 3481 1002 3490 983 3451 918 3484 905 3432 872 3473 885 3452 862 3469 856 3454 854 3452 837 3363 840 3358 827 3364 829 3368 823 3342 801 3349 796 3329 792 3354 779 3344 749 3328 746 3341 733 3338 721 3299 702 3329 702 3288 677 3344 675 3336 679 3350 690 3349 679 3381 673 3380 648 3410 639 3405 618 3372 609 3365 601 3429 618 3462 609 3457 629 3441 628 3452 657 3431 665 3456 661 3461 675 3441 681 3461 683 3464 702 3481 659 3498 644 3495 620 3506 629 3517 679 3490 702 3507 691 3519 704 3525 681 3512 618 3481 618 3481 608 3555 561 3629 587 3607 622 3624 661 3624 687 3602 717 3567 725 3546 754 3551 770 3592 791 3598 813 3543 832 3526 858 3522 846 3510 850 3516 858 3540 861 3530 878 3539 899 3513 909 3490 897 3484 918ZM3412 387 3430 384 3438 381 3422 397 3412 387ZM2899 358 2856 397 2828 378 2834 363 2858 352 2849 351 2855 332 2886 327 2909 307 2903 337 2891 336 2899 358ZM3345 200 3349 212 3325 213 3330 224 3318 240 3284 220 3345 200Z","xromania":"M5580 3068 5635 2998 5663 2998 5677 2971 5740 3009 5802 3004 5817 3020 5847 3012 5886 3031 5951 3017 6020 3087 6055 3077 6091 3030 6269 3002 6288 2972 6294 2936 6369 2917 6429 2950 6423 2957 6439 2964 6447 2997 6462 3005 6461 3023 6479 3052 6472 3056 6489 3100 6522 3152 6541 3162 6541 3187 6572 3217 6586 3257 6624 3291 6624 4249 6607 4202 6570 4215 6553 4191 6504 4195 6478 4163 6435 4147 6264 4197 6192 4281 6119 4305 6033 4275 5992 4279 5936 4259 5876 4274 5745 4236 5635 4250 5621 4238 5626 4208 5655 4190 5656 4172 5590 4131 5588 4108 5562 4095 5548 4061 5569 4030 5600 4034 5604 4025 5595 4013 5538 3980 5480 4049 5454 4002 5388 3994 5373 3967 5341 3964 5327 3950 5365 3933 5329 3901 5357 3857 5257 3800 5215 3756 5221 3745 5213 3718 5217 3671 5200 3677 5177 3634 5134 3607 5113 3567 5157 3548 5195 3559 5221 3520 5267 3530 5289 3515 5295 3485 5315 3475 5308 3457 5319 3419 5358 3389 5353 3373 5387 3317 5391 3302 5384 3293 5409 3268 5428 3211 5456 3182 5457 3145 5487 3124 5508 3083 5533 3080 5544 3064 5580 3068Z","xhungary":"M5623 3020 5580 3068 5544 3064 5533 3080 5508 3083 5487 3124 5457 3145 5456 3182 5428 3211 5409 3268 5384 3293 5391 3302 5387 3317 5353 3373 5358 3389 5319 3419 5308 3457 5315 3475 5295 3485 5289 3515 5271 3529 5226 3519 5195 3559 5157 3548 5113 3567 5085 3554 5025 3561 4978 3551 4922 3605 4888 3594 4869 3623 4827 3635 4804 3628 4756 3677 4717 3665 4648 3669 4609 3646 4596 3619 4549 3613 4522 3565 4501 3562 4477 3537 4450 3485 4387 3449 4359 3411 4365 3394 4345 3368 4351 3350 4305 3341 4340 3299 4381 3300 4369 3293 4383 3285 4375 3276 4385 3259 4367 3244 4378 3217 4371 3181 4411 3164 4420 3139 4409 3113 4366 3102 4397 3074 4441 3097 4452 3086 4496 3088 4482 3041 4517 2994 4547 3000 4593 3051 4642 3075 4811 3067 4835 3050 4822 3039 4821 3009 4839 2988 4954 2974 4971 2939 4992 2932 5052 2961 5092 2926 5129 2916 5160 2842 5221 2829 5282 2853 5343 2832 5376 2852 5409 2900 5508 2879 5505 2893 5527 2929 5549 2927 5574 2971 5601 2965 5617 2978 5623 3020Z","xslovakia":"M5559 2683 5557 2702 5543 2709 5526 2747 5516 2795 5482 2829 5474 2886 5402 2898 5376 2852 5343 2832 5282 2853 5221 2829 5165 2840 5123 2922 5092 2926 5052 2961 4992 2932 4971 2939 4954 2974 4839 2988 4821 3009 4822 3039 4835 3050 4811 3067 4626 3070 4547 3000 4495 2989 4497 2971 4478 2952 4472 2918 4451 2891 4472 2836 4471 2813 4503 2750 4523 2740 4585 2756 4649 2723 4660 2697 4695 2679 4707 2623 4751 2597 4751 2583 4784 2553 4857 2549 4864 2583 4894 2583 4904 2580 4916 2548 4957 2519 4979 2564 4995 2567 4993 2580 5021 2582 5029 2619 5017 2638 5024 2643 5054 2633 5076 2648 5091 2609 5121 2598 5127 2583 5200 2580 5245 2613 5275 2593 5271 2575 5299 2580 5311 2565 5381 2573 5408 2595 5420 2587 5449 2607 5463 2641 5559 2683Z","pl":"M4839 2542 4836 2523 4831 2512 4831 2502 4829 2499 4827 2497 4818 2499 4809 2491 4800 2490 4796 2486 4794 2477 4787 2458 4787 2450 4791 2444 4787 2442 4787 2433 4785 2428 4782 2426 4775 2431 4770 2431 4748 2420 4740 2421 4741 2422 4736 2427 4733 2428 4729 2425 4726 2416 4716 2412 4707 2406 4695 2403 4693 2400 4694 2395 4683 2388 4676 2386 4677 2393 4681 2393 4683 2398 4676 2401 4664 2402 4659 2407 4652 2409 4645 2408 4630 2393 4626 2382 4622 2377 4622 2374 4624 2371 4613 2368 4610 2369 4604 2368 4595 2356 4594 2354 4596 2351 4613 2348 4625 2339 4627 2335 4621 2324 4625 2313 4619 2306 4615 2306 4613 2311 4604 2321 4599 2323 4582 2320 4573 2320 4565 2328 4563 2327 4561 2322 4556 2318 4552 2319 4550 2324 4547 2319 4546 2311 4543 2307 4547 2306 4529 2303 4522 2299 4518 2291 4518 2286 4507 2287 4498 2281 4478 2275 4473 2276 4465 2271 4460 2270 4455 2273 4455 2278 4461 2287 4467 2304 4479 2315 4484 2334 4483 2337 4481 2336 4477 2330 4474 2330 4472 2336 4465 2335 4458 2342 4446 2344 4441 2348 4436 2357 4429 2363 4423 2371 4415 2372 4407 2368 4397 2357 4391 2338 4385 2332 4372 2311 4359 2304 4355 2300 4355 2295 4353 2289 4343 2288 4338 2291 4335 2289 4331 2279 4325 2278 4324 2273 4325 2268 4329 2269 4328 2264 4338 2258 4343 2252 4355 2252 4363 2244 4362 2240 4364 2236 4363 2232 4369 2229 4368 2224 4351 2207 4338 2202 4331 2202 4329 2202 4326 2209 4324 2212 4321 2213 4312 2207 4303 2206 4291 2217 4283 2219 4282 2216 4286 2213 4286 2209 4281 2197 4275 2194 4263 2198 4257 2198 4246 2177 4223 2180 4216 2173 4178 2160 4169 2161 4164 2168 4161 2167 4159 2165 4160 2156 4158 2150 4148 2143 4141 2130 4141 2126 4144 2117 4144 2114 4141 2109 4136 2107 4124 2106 4122 2098 4119 2097 4117 2098 4115 2105 4112 2106 4108 2102 4106 2099 4096 2097 4092 2094 4091 2098 4084 2102 4084 2105 4091 2112 4091 2121 4088 2126 4088 2142 4065 2141 4054 2142 4054 2137 4064 2125 4083 2081 4084 2068 4088 2063 4088 2052 4092 2035 4096 2029 4094 2027 4096 2018 4084 2000 4081 1973 4083 1970 4081 1965 4070 1957 4040 1945 4035 1941 4034 1936 4035 1930 4040 1924 4042 1918 4042 1910 4040 1903 4037 1897 4023 1885 4021 1869 4011 1859 4010 1853 4013 1847 4024 1836 4030 1826 4033 1821 4034 1799 4038 1792 4040 1784 4045 1777 4033 1768 4030 1763 4035 1746 4032 1740 4035 1736 4035 1729 4033 1724 4015 1717 4011 1713 4011 1707 4003 1685 4002 1673 4012 1665 4020 1651 4019 1648 4016 1645 4017 1638 4022 1627 4004 1609 3992 1605 3987 1598 3981 1594 3971 1579 3945 1562 3939 1555 3927 1552 3923 1549 3921 1545 3928 1537 3929 1531 3929 1527 3924 1512 3946 1500 3964 1485 3973 1461 3970 1447 3971 1443 3972 1439 3976 1436 3983 1425 3975 1416 3974 1405 3969 1382 3967 1367 3962 1360 3961 1354 3956 1348 3955 1341 3955 1321 3948 1303 3948 1290 3956 1286 3956 1284 3953 1282 3955 1280 3953 1278 3954 1275 3961 1280 3963 1286 3971 1290 3975 1294 3997 1300 4000 1302 4011 1321 4013 1320 4014 1312 4018 1308 4018 1304 4009 1302 4003 1289 4009 1269 4011 1271 4018 1269 4017 1261 4020 1245 4018 1245 4018 1248 4011 1255 4013 1257 4011 1256 4007 1253 4011 1249 4009 1244 4004 1241 3983 1239 3980 1236 3982 1230 3981 1228 3979 1231 3971 1231 3967 1236 3976 1239 3978 1241 3978 1244 3976 1247 3961 1251 3961 1253 3963 1254 3961 1255 3950 1251 3941 1239 3936 1237 3934 1232 3931 1228 3934 1226 3938 1218 3949 1223 3968 1225 3976 1223 3997 1210 4049 1189 4094 1179 4148 1159 4221 1140 4259 1125 4291 1122 4312 1115 4300 1121 4304 1124 4321 1121 4320 1117 4329 1117 4328 1115 4329 1110 4313 1113 4328 1105 4340 1092 4338 1097 4331 1103 4350 1095 4352 1092 4350 1088 4346 1088 4341 1092 4350 1080 4372 1054 4371 1058 4373 1059 4378 1055 4380 1051 4379 1050 4373 1054 4377 1046 4384 1040 4397 1033 4438 1027 4469 1018 4488 1000 4547 975 4620 963 4654 953 4706 948 4737 948 4742 950 4749 955 4822 993 4835 1007 4838 1015 4838 1019 4836 1021 4832 1015 4829 1013 4827 1007 4814 989 4803 987 4802 984 4773 970 4765 964 4761 964 4756 976 4756 980 4763 984 4768 994 4768 1000 4770 1002 4769 1008 4771 1011 4778 1006 4777 1011 4781 1018 4787 1035 4787 1054 4788 1065 4791 1070 4811 1079 4816 1086 4849 1095 4856 1095 4862 1092 4866 1095 4871 1096 4944 1087 4975 1076 4990 1063 4993 1066 5003 1069 5019 1070 5592 1097 5605 1093 5609 1090 5613 1082 5618 1080 5635 1086 5643 1086 5645 1087 5648 1094 5658 1098 5656 1107 5660 1111 5673 1109 5689 1120 5712 1129 5719 1135 5726 1146 5734 1149 5738 1154 5743 1166 5747 1186 5747 1194 5740 1202 5740 1206 5746 1215 5745 1218 5747 1235 5752 1249 5755 1271 5760 1277 5761 1296 5765 1317 5782 1363 5795 1391 5803 1419 5806 1427 5810 1432 5816 1445 5825 1454 5824 1462 5818 1474 5818 1480 5819 1485 5827 1496 5829 1515 5826 1521 5826 1526 5828 1532 5830 1577 5827 1590 5820 1599 5794 1616 5761 1624 5744 1634 5726 1647 5691 1696 5682 1713 5688 1718 5689 1722 5687 1728 5691 1731 5705 1734 5709 1733 5711 1736 5727 1740 5726 1745 5729 1744 5736 1747 5738 1744 5742 1749 5745 1746 5746 1748 5745 1752 5750 1762 5754 1764 5763 1763 5766 1765 5770 1773 5774 1775 5776 1778 5776 1782 5782 1802 5776 1808 5773 1816 5771 1822 5771 1831 5770 1835 5771 1835 5771 1837 5769 1838 5769 1844 5766 1847 5773 1857 5771 1864 5759 1874 5758 1879 5757 1886 5759 1892 5757 1893 5759 1898 5756 1902 5754 1902 5754 1905 5757 1910 5755 1918 5756 1922 5762 1934 5759 1934 5761 1938 5768 1941 5770 1951 5779 1956 5776 1962 5786 1979 5783 1982 5783 1989 5780 1990 5773 1998 5773 2002 5774 2009 5784 2012 5795 2035 5799 2041 5809 2047 5818 2056 5820 2059 5818 2061 5817 2063 5826 2081 5829 2094 5828 2098 5837 2105 5838 2114 5841 2119 5854 2131 5870 2139 5873 2143 5870 2148 5858 2149 5854 2151 5849 2148 5844 2149 5839 2152 5837 2158 5837 2163 5840 2167 5850 2170 5848 2177 5851 2181 5855 2185 5861 2186 5860 2193 5866 2211 5862 2219 5864 2233 5866 2239 5860 2246 5847 2252 5846 2265 5841 2279 5831 2283 5796 2283 5786 2287 5783 2290 5778 2302 5776 2306 5760 2323 5736 2342 5691 2390 5685 2399 5670 2413 5649 2444 5641 2452 5637 2463 5628 2469 5616 2491 5604 2498 5600 2510 5585 2530 5581 2542 5585 2557 5588 2574 5595 2583 5597 2590 5599 2618 5592 2641 5588 2651 5590 2653 5593 2649 5602 2657 5607 2664 5622 2675 5620 2683 5621 2690 5624 2696 5622 2702 5608 2694 5602 2686 5596 2688 5581 2687 5576 2684 5569 2676 5564 2674 5560 2678 5554 2675 5538 2674 5531 2672 5522 2662 5498 2658 5496 2657 5496 2651 5494 2648 5486 2648 5477 2643 5463 2641 5458 2637 5454 2617 5449 2607 5442 2601 5431 2596 5424 2589 5420 2587 5416 2588 5408 2595 5395 2580 5389 2579 5378 2572 5364 2573 5357 2576 5344 2577 5311 2565 5308 2567 5299 2580 5294 2581 5285 2573 5274 2574 5267 2580 5269 2583 5274 2586 5276 2590 5275 2593 5264 2594 5249 2611 5245 2613 5241 2612 5231 2604 5221 2603 5217 2601 5200 2580 5184 2580 5177 2587 5172 2589 5151 2579 5148 2580 5148 2585 5138 2586 5127 2583 5125 2584 5121 2598 5106 2600 5103 2601 5097 2608 5092 2607 5091 2609 5083 2627 5079 2645 5076 2648 5069 2645 5054 2633 5047 2633 5038 2643 5033 2644 5019 2642 5017 2638 5017 2634 5029 2619 5023 2612 5025 2607 5024 2593 5021 2582 5019 2581 5008 2584 4993 2580 4993 2569 4995 2567 4986 2567 4979 2564 4970 2531 4965 2528 4958 2520 4956 2520 4937 2542 4926 2543 4916 2548 4913 2552 4911 2562 4912 2564 4911 2566 4908 2567 4904 2580 4894 2583 4884 2578 4872 2584 4864 2583 4862 2580 4863 2565 4862 2561 4863 2552 4857 2549 4838 2547 4839 2542Z","xireland":"M0 1510 2 1513 0 1513 0 1510Z","xunitedkingdom":"M2 882 3 905 18 912 39 954 56 965 39 947 49 943 60 962 53 981 21 999 18 1018 49 996 83 996 111 1054 94 1099 82 1079 86 1047 58 1027 56 1039 73 1045 64 1048 73 1068 57 1094 82 1085 87 1110 67 1131 27 1131 20 1169 0 1184 2 882ZM704 1868 612 1936 589 1931 551 1964 549 1981 528 1985 476 1978 441 1953 420 1913 391 1918 394 1931 384 1934 333 1933 333 1915 372 1908 376 1897 328 1897 316 1882 329 1880 319 1863 300 1879 264 1880 251 1905 206 1921 171 1897 225 1886 218 1871 229 1861 208 1867 215 1881 197 1888 159 1893 146 1880 171 1869 173 1852 168 1841 134 1841 138 1825 171 1812 181 1792 226 1795 249 1766 328 1735 363 1701 379 1641 400 1635 380 1637 366 1619 392 1580 380 1584 361 1559 375 1522 307 1534 289 1563 241 1563 274 1521 320 1491 323 1466 327 1470 330 1463 344 1451 355 1435 422 1413 413 1399 467 1413 512 1395 568 1430 548 1382 573 1369 608 1413 643 1395 599 1395 565 1332 604 1279 575 1269 573 1228 612 1210 617 1195 601 1189 624 1163 613 1142 622 1136 624 1125 596 1154 575 1133 556 1181 537 1166 544 1121 539 1139 525 1142 505 1117 504 1096 461 1046 509 935 535 930 523 924 530 917 580 907 474 901 471 935 424 943 425 934 422 954 387 970 377 950 366 968 349 952 351 940 337 948 311 928 311 952 323 962 315 996 222 940 204 957 222 1010 204 1002 204 981 164 936 161 897 173 891 185 924 196 924 185 892 193 858 220 833 227 800 269 751 255 718 211 687 222 673 217 624 234 613 296 622 258 611 229 577 238 602 224 603 221 580 243 538 224 566 211 550 215 603 204 601 212 611 198 639 187 635 171 597 178 630 159 609 147 632 156 650 137 644 129 601 211 517 182 531 123 597 108 592 106 614 133 665 99 707 105 726 81 772 93 792 74 808 42 806 39 786 56 765 62 698 106 646 78 671 66 661 63 646 84 620 64 634 59 625 84 589 57 617 82 571 91 574 86 561 95 544 77 558 99 522 79 525 85 498 107 492 90 492 106 468 154 466 172 448 182 431 156 462 121 463 115 449 103 457 112 439 126 444 147 431 114 437 133 402 196 385 148 385 171 355 63 451 45 439 49 429 28 435 0 415 3 404 32 412 26 402 47 390 69 396 89 391 49 386 0 394 0 368 29 376 22 365 47 365 29 351 52 347 66 338 16 332 29 330 23 323 36 297 73 307 93 301 41 282 54 265 69 261 86 270 117 268 62 253 82 220 116 231 97 217 109 204 82 217 53 211 67 194 75 198 97 189 107 173 85 191 70 188 73 175 37 194 37 167 25 152 32 126 68 146 95 137 66 137 38 107 41 91 63 87 38 77 41 42 63 42 74 69 81 51 67 31 75 21 100 43 114 27 152 46 118 24 124 17 181 50 152 23 155 12 132 0 418 0 389 19 373 11 392 27 388 40 331 41 313 27 330 45 382 55 433 43 392 91 381 79 333 96 306 127 350 97 388 93 369 126 338 134 349 138 341 151 348 153 383 133 373 124 469 107 465 99 505 83 569 99 601 89 794 96 812 116 826 158 783 204 765 254 770 264 743 305 742 327 697 374 679 423 636 460 572 465 521 490 607 463 623 472 616 490 667 517 626 543 591 539 550 583 518 592 422 568 455 596 569 616 596 609 619 582 656 583 666 599 753 626 814 709 851 724 873 853 904 910 920 976 941 989 935 1014 947 1006 1059 1057 1097 1126 1155 1166 1127 1193 1140 1230 1195 1307 1196 1327 1180 1308 1147 1309 1118 1279 1045 1280 1028 1290 1115 1288 1217 1382 1236 1432 1235 1472 1171 1534 1190 1533 1217 1561 1244 1569 1263 1520 1280 1509 1418 1521 1489 1567 1510 1612 1514 1654 1486 1719 1477 1776 1456 1783 1429 1818 1416 1802 1395 1791 1418 1812 1377 1814 1419 1816 1403 1837 1420 1835 1418 1847 1376 1867 1360 1847 1339 1876 1305 1884 1317 1892 1350 1877 1349 1924 1319 1942 1258 1948 1244 1964 1305 1957 1308 1968 1277 1976 1308 1985 1310 1974 1318 1991 1359 1995 1451 1985 1437 2002 1444 2033 1439 2055 1377 2081 1357 2105 1360 2125 1317 2121 1291 2142 1240 2155 1222 2176 1117 2150 1021 2167 1015 2181 991 2167 1001 2158 986 2147 970 2147 958 2166 961 2147 942 2147 950 2155 945 2166 908 2138 883 2125 913 2160 865 2184 839 2178 791 2193 772 2178 763 2190 788 2197 786 2219 702 2206 690 2218 691 2242 685 2223 611 2180 534 2198 513 2215 494 2197 500 2217 486 2244 490 2262 476 2271 490 2279 462 2306 456 2334 431 2336 397 2303 379 2310 369 2289 357 2287 359 2262 351 2262 345 2281 333 2281 352 2287 345 2289 352 2303 324 2289 260 2305 255 2297 241 2303 236 2329 194 2357 185 2341 187 2357 171 2371 184 2382 158 2412 135 2376 103 2361 82 2383 58 2384 61 2352 133 2324 166 2295 165 2280 185 2272 192 2239 205 2232 208 2244 225 2246 211 2223 235 2221 277 2168 287 2096 328 2100 349 2077 340 2055 348 2055 345 2042 431 2026 509 2044 580 2042 580 2003 589 1985 644 1946 704 1868ZM962 2192 941 2219 920 2225 878 2198 864 2203 912 2168 962 2192ZM979 2151 986 2166 970 2164 979 2151ZM1351 1981 1324 1989 1312 1976 1319 1966 1351 1981ZM267 1404 280 1428 255 1407 267 1404ZM376 1407 347 1445 310 1461 314 1445 293 1446 279 1417 279 1382 326 1374 350 1410 376 1407ZM157 688 180 763 172 768 135 761 118 706 137 683 157 688ZM179 636 189 683 173 665 156 627 179 636ZM49 557 60 566 0 661 0 615 22 607 4 609 3 597 49 557ZM54 544 64 546 49 552 54 544ZM65 533 76 525 71 543 65 533ZM69 510 81 502 74 517 69 510ZM86 476 97 474 81 484 86 476ZM69 466 67 480 50 476 42 490 59 487 37 504 23 502 25 492 0 505 0 424 7 442 40 445 69 466ZM8 215 2 202 15 212 8 215ZM0 163 0 147 4 151 0 163ZM0 190 2 196 0 197 0 190ZM6 144 4 130 7 127 6 144ZM3 218 22 228 69 220 60 243 0 291 2 264 30 246 2 247 3 218ZM259 2042 259 2052 258 2042 259 2042Z","at":"M4472 2833 4471 2838 4465 2844 4455 2863 4453 2883 4451 2891 4453 2893 4460 2896 4463 2901 4461 2905 4462 2906 4465 2913 4472 2918 4472 2924 4477 2940 4477 2947 4478 2952 4485 2959 4491 2960 4494 2968 4497 2971 4495 2973 4493 2982 4496 2984 4495 2989 4505 2994 4510 2998 4498 3009 4500 3013 4498 3018 4495 3020 4498 3023 4496 3032 4491 3038 4482 3041 4482 3044 4489 3049 4492 3056 4489 3060 4491 3081 4493 3086 4496 3088 4462 3095 4455 3094 4452 3086 4446 3095 4441 3097 4429 3094 4421 3081 4405 3075 4397 3074 4390 3077 4388 3087 4376 3095 4374 3095 4372 3093 4366 3102 4380 3108 4385 3107 4399 3112 4405 3111 4409 3113 4413 3118 4414 3124 4413 3130 4419 3135 4420 3139 4420 3143 4418 3147 4411 3152 4411 3164 4401 3172 4380 3182 4376 3176 4373 3177 4371 3181 4371 3193 4369 3195 4369 3197 4372 3199 4378 3212 4378 3217 4378 3221 4368 3227 4369 3233 4366 3239 4367 3244 4373 3247 4371 3256 4373 3258 4380 3255 4383 3255 4385 3259 4385 3262 4380 3268 4376 3271 4375 3276 4376 3280 4383 3282 4383 3285 4371 3290 4369 3293 4378 3294 4380 3297 4381 3300 4367 3303 4362 3299 4340 3299 4337 3306 4332 3310 4330 3318 4319 3324 4310 3337 4292 3349 4284 3351 4281 3354 4282 3355 4280 3372 4281 3377 4283 3384 4287 3387 4289 3392 4290 3399 4284 3393 4276 3391 4257 3382 4252 3383 4239 3389 4218 3387 4216 3385 4215 3393 4213 3397 4198 3399 4195 3401 4191 3411 4188 3414 4182 3415 4167 3406 4131 3408 4103 3405 4092 3409 4085 3420 4082 3414 4079 3414 4072 3418 4063 3419 4059 3424 4054 3439 4049 3449 4045 3451 4035 3452 4029 3462 4026 3462 4020 3468 4011 3470 4005 3485 4002 3486 3995 3475 3985 3476 3979 3473 3976 3468 3974 3468 3967 3469 3925 3468 3913 3457 3906 3455 3893 3455 3875 3446 3870 3445 3854 3448 3841 3444 3833 3444 3809 3436 3800 3436 3795 3431 3783 3432 3774 3430 3755 3435 3747 3434 3730 3424 3714 3420 3668 3417 3658 3409 3653 3408 3645 3409 3638 3404 3628 3403 3614 3404 3605 3398 3594 3397 3586 3393 3579 3386 3574 3370 3560 3365 3559 3358 3561 3350 3559 3339 3545 3336 3541 3330 3532 3327 3535 3324 3535 3322 3532 3316 3529 3302 3531 3297 3542 3290 3546 3284 3547 3276 3542 3275 3530 3277 3510 3288 3496 3289 3488 3292 3472 3302 3464 3303 3455 3309 3445 3302 3429 3300 3415 3303 3404 3298 3402 3298 3392 3309 3373 3304 3346 3311 3330 3326 3328 3330 3326 3340 3323 3350 3323 3356 3318 3358 3311 3369 3309 3370 3299 3368 3287 3371 3280 3366 3274 3367 3264 3363 3258 3364 3257 3362 3263 3354 3262 3351 3243 3341 3220 3347 3212 3346 3206 3341 3206 3334 3208 3324 3207 3319 3199 3312 3194 3304 3190 3301 3183 3305 3178 3311 3175 3323 3163 3323 3160 3328 3159 3335 3156 3340 3148 3344 3139 3346 3126 3340 3119 3333 3098 3326 3093 3322 3091 3318 3092 3300 3089 3299 3090 3295 3053 3283 3036 3283 3041 3276 3043 3268 3041 3260 3036 3254 3030 3250 3032 3241 3028 3231 3029 3227 3024 3221 3030 3210 3037 3202 3039 3191 3049 3177 3049 3165 3044 3159 3037 3156 3031 3147 3029 3140 3042 3143 3054 3143 3060 3141 3065 3131 3072 3124 3078 3125 3080 3127 3081 3137 3085 3140 3090 3138 3102 3140 3107 3138 3107 3143 3114 3152 3114 3156 3116 3157 3122 3153 3133 3172 3128 3178 3133 3192 3139 3190 3143 3191 3146 3188 3154 3186 3158 3188 3158 3193 3154 3205 3155 3209 3154 3212 3150 3213 3147 3218 3149 3219 3164 3217 3177 3209 3185 3201 3189 3190 3198 3186 3201 3181 3206 3168 3205 3158 3202 3153 3199 3152 3201 3137 3198 3128 3201 3127 3206 3126 3207 3130 3206 3136 3211 3140 3222 3141 3231 3131 3236 3131 3262 3141 3264 3145 3266 3146 3271 3145 3279 3141 3287 3142 3291 3145 3283 3152 3285 3154 3295 3160 3304 3170 3305 3174 3304 3177 3305 3181 3308 3183 3328 3183 3350 3171 3354 3173 3354 3181 3358 3182 3363 3180 3372 3169 3387 3167 3389 3164 3388 3162 3384 3159 3393 3148 3397 3147 3406 3149 3419 3146 3424 3139 3427 3129 3433 3123 3461 3125 3472 3128 3478 3120 3495 3117 3541 3119 3547 3109 3547 3098 3542 3092 3542 3088 3553 3081 3553 3085 3551 3091 3551 3095 3553 3096 3564 3093 3575 3096 3586 3092 3590 3093 3593 3103 3604 3111 3615 3109 3624 3101 3634 3097 3655 3100 3654 3105 3666 3116 3660 3119 3658 3126 3659 3134 3664 3138 3668 3139 3679 3150 3689 3158 3696 3158 3702 3160 3709 3152 3707 3143 3707 3137 3710 3132 3709 3125 3713 3120 3716 3113 3716 3102 3711 3091 3706 3086 3695 3089 3684 3086 3681 3083 3686 3075 3687 3067 3700 3046 3695 3038 3688 3023 3675 3011 3669 2995 3653 2978 3651 2970 3651 2966 3652 2964 3656 2963 3659 2957 3667 2952 3675 2941 3689 2937 3698 2931 3705 2923 3728 2913 3755 2908 3762 2904 3781 2887 3784 2882 3785 2874 3787 2871 3787 2857 3791 2845 3788 2832 3791 2828 3803 2825 3823 2830 3833 2839 3842 2843 3845 2832 3849 2832 3853 2829 3857 2821 3859 2807 3858 2797 3861 2791 3854 2785 3861 2770 3873 2774 3895 2790 3899 2797 3903 2801 3898 2808 3899 2812 3903 2818 3911 2823 3939 2826 3958 2833 3976 2824 3979 2821 3983 2809 3986 2807 3990 2813 4001 2818 4012 2814 4014 2817 4014 2820 4021 2819 4025 2827 4028 2827 4033 2823 4034 2798 4037 2792 4048 2783 4049 2777 4053 2767 4065 2767 4076 2772 4080 2771 4082 2766 4080 2761 4080 2757 4085 2735 4084 2709 4088 2698 4118 2702 4121 2710 4119 2719 4139 2714 4142 2711 4143 2705 4145 2704 4148 2707 4162 2709 4179 2716 4193 2727 4209 2734 4224 2743 4233 2744 4245 2738 4251 2738 4255 2745 4264 2747 4262 2750 4267 2750 4268 2751 4268 2754 4272 2753 4273 2754 4273 2758 4293 2773 4303 2777 4321 2776 4348 2780 4352 2779 4356 2782 4361 2779 4371 2761 4375 2759 4380 2760 4387 2758 4408 2765 4412 2766 4415 2778 4418 2780 4432 2781 4442 2787 4456 2784 4461 2791 4464 2811 4470 2819 4472 2833Z","it":"M2537 3623 2550 3636 2563 3637 2589 3626 2603 3628 2627 3613 2631 3613 2635 3606 2638 3605 2658 3610 2664 3615 2668 3622 2675 3621 2685 3625 2695 3626 2698 3623 2698 3618 2703 3618 2703 3612 2708 3605 2725 3600 2730 3591 2731 3579 2733 3572 2741 3570 2749 3562 2753 3552 2753 3541 2747 3529 2743 3525 2743 3521 2748 3514 2761 3510 2765 3507 2775 3494 2783 3489 2785 3484 2785 3481 2783 3478 2790 3470 2795 3467 2806 3465 2811 3466 2815 3476 2814 3494 2810 3517 2811 3525 2813 3529 2827 3537 2832 3544 2845 3563 2860 3571 2863 3571 2870 3567 2873 3572 2885 3573 2890 3580 2887 3587 2882 3594 2877 3605 2884 3606 2898 3616 2905 3631 2905 3635 2906 3640 2903 3652 2911 3649 2923 3654 2929 3645 2934 3635 2935 3630 2933 3625 2924 3622 2921 3614 2919 3611 2919 3608 2926 3602 2922 3592 2923 3588 2934 3582 2936 3575 2936 3564 2940 3559 2954 3548 2958 3539 2966 3531 2976 3500 2973 3486 2973 3475 2971 3473 2969 3469 2971 3461 2974 3454 2978 3451 2987 3449 2991 3451 2991 3454 2997 3460 3007 3450 3009 3481 3008 3486 3017 3493 3020 3504 3027 3511 3054 3513 3058 3511 3060 3507 3060 3497 3063 3495 3072 3498 3089 3490 3102 3489 3110 3493 3113 3511 3123 3522 3126 3527 3126 3534 3132 3534 3146 3527 3148 3521 3146 3516 3138 3507 3135 3501 3136 3494 3143 3486 3145 3479 3143 3476 3126 3470 3123 3466 3126 3460 3123 3455 3123 3440 3131 3431 3133 3421 3136 3417 3155 3412 3160 3412 3163 3414 3163 3428 3171 3431 3175 3435 3204 3439 3208 3427 3207 3413 3203 3409 3194 3408 3191 3404 3189 3398 3194 3390 3195 3379 3201 3373 3199 3360 3204 3353 3206 3341 3212 3346 3220 3347 3243 3341 3262 3351 3263 3354 3257 3362 3258 3364 3264 3363 3274 3367 3280 3366 3287 3371 3299 3368 3311 3369 3318 3358 3323 3356 3323 3350 3326 3340 3328 3330 3346 3311 3373 3304 3392 3309 3402 3298 3404 3298 3415 3303 3429 3300 3445 3302 3455 3309 3464 3303 3472 3302 3488 3292 3496 3289 3510 3288 3530 3277 3542 3275 3547 3276 3546 3284 3542 3290 3531 3297 3529 3302 3532 3316 3535 3322 3535 3324 3532 3327 3541 3330 3545 3336 3559 3339 3561 3350 3559 3358 3560 3365 3574 3370 3579 3386 3586 3393 3594 3397 3605 3398 3614 3404 3628 3403 3638 3404 3645 3409 3653 3408 3658 3409 3668 3417 3714 3420 3730 3424 3747 3434 3755 3435 3774 3430 3783 3432 3795 3431 3800 3436 3809 3436 3833 3444 3838 3444 3838 3448 3836 3452 3836 3459 3834 3465 3831 3467 3819 3467 3805 3483 3786 3494 3778 3510 3773 3513 3776 3520 3777 3527 3781 3537 3787 3537 3784 3531 3793 3533 3805 3538 3811 3545 3826 3546 3828 3552 3822 3562 3800 3580 3796 3587 3798 3588 3798 3592 3792 3598 3801 3610 3820 3604 3823 3610 3821 3622 3813 3641 3812 3651 3815 3657 3821 3661 3831 3663 3840 3670 3854 3677 3869 3705 3874 3710 3876 3710 3875 3714 3867 3724 3858 3725 3850 3721 3840 3722 3844 3716 3859 3716 3853 3709 3846 3705 3849 3704 3849 3699 3843 3689 3828 3671 3814 3663 3809 3662 3806 3666 3804 3672 3805 3678 3810 3679 3803 3682 3801 3686 3793 3688 3790 3692 3780 3698 3775 3695 3785 3690 3786 3688 3784 3683 3777 3681 3774 3677 3770 3678 3751 3673 3744 3666 3735 3669 3731 3675 3729 3674 3727 3669 3725 3669 3723 3670 3723 3673 3726 3679 3718 3682 3715 3686 3716 3691 3720 3693 3731 3689 3729 3693 3722 3699 3718 3708 3691 3711 3659 3734 3626 3751 3607 3759 3604 3762 3587 3769 3592 3757 3591 3755 3594 3755 3595 3751 3598 3754 3600 3753 3598 3749 3605 3748 3606 3751 3603 3751 3603 3753 3607 3752 3609 3744 3610 3742 3617 3741 3620 3734 3612 3739 3607 3732 3606 3728 3596 3736 3593 3741 3595 3747 3589 3743 3586 3745 3584 3738 3582 3743 3583 3746 3590 3749 3590 3751 3584 3753 3582 3752 3582 3749 3575 3749 3567 3753 3560 3761 3556 3769 3556 3771 3558 3771 3555 3777 3558 3782 3556 3784 3555 3792 3551 3794 3552 3798 3548 3807 3544 3808 3539 3805 3537 3806 3536 3813 3540 3821 3542 3823 3546 3818 3546 3810 3549 3812 3551 3825 3548 3827 3551 3831 3550 3835 3552 3839 3559 3841 3558 3839 3567 3831 3565 3835 3570 3848 3571 3870 3567 3868 3567 3862 3565 3868 3565 3873 3567 3876 3571 3876 3570 3872 3576 3880 3580 3889 3580 3891 3576 3893 3579 3897 3582 3889 3579 3880 3588 3887 3587 3891 3602 3907 3604 3905 3602 3905 3602 3903 3605 3903 3607 3904 3611 3909 3611 3912 3609 3915 3610 3917 3607 3923 3604 3923 3603 3937 3602 3941 3600 3946 3593 3954 3590 3944 3593 3933 3593 3930 3590 3929 3586 3933 3584 3942 3588 3945 3588 3947 3584 3950 3584 3952 3590 3954 3588 3959 3584 3962 3580 3962 3566 3947 3564 3947 3559 3952 3559 3954 3562 3954 3556 3975 3555 3986 3556 3999 3560 4014 3563 4016 3563 4054 3569 4092 3574 4101 3575 4113 3583 4133 3596 4150 3600 4158 3614 4172 3619 4174 3636 4198 3645 4205 3664 4210 3675 4219 3688 4225 3692 4231 3751 4289 3778 4306 3780 4309 3794 4317 3800 4310 3802 4310 3804 4314 3807 4316 3811 4321 3814 4328 3822 4332 3823 4336 3822 4340 3854 4429 3856 4442 3864 4462 3867 4473 3870 4498 3886 4561 3893 4581 3909 4612 3911 4621 3940 4659 3952 4672 3972 4688 3981 4704 4006 4732 4013 4738 4032 4745 4035 4747 4037 4752 4037 4764 4041 4775 4053 4780 4059 4787 4066 4790 4082 4794 4090 4797 4093 4800 3504 4800 3498 4793 3491 4789 3473 4790 3470 4780 3458 4762 3456 4749 3445 4724 3441 4716 3417 4695 3408 4692 3389 4682 3389 4680 3386 4678 3382 4678 3383 4680 3377 4680 3363 4674 3356 4673 3352 4677 3348 4690 3342 4690 3330 4679 3329 4671 3332 4667 3344 4668 3347 4663 3349 4648 3349 4644 3344 4636 3343 4631 3337 4633 3335 4629 3331 4618 3328 4616 3328 4610 3314 4600 3310 4587 3301 4577 3291 4571 3260 4559 3264 4554 3267 4550 3267 4537 3269 4531 3268 4528 3264 4522 3250 4515 3241 4513 3231 4512 3222 4515 3224 4520 3218 4522 3215 4518 3210 4503 3215 4498 3218 4493 3222 4476 3222 4466 3224 4456 3222 4451 3220 4426 3203 4383 3190 4364 3187 4361 3181 4357 3179 4352 3175 4329 3169 4257 3159 4224 3152 4213 3144 4207 3138 4195 3135 4192 3115 4182 3112 4186 3108 4185 3095 4172 3093 4174 3087 4168 3084 4168 3085 4170 3082 4172 3084 4176 3088 4178 3085 4184 3088 4186 3087 4188 3085 4187 3082 4181 3073 4176 3055 4159 3044 4155 3036 4146 3034 4142 3020 4134 3017 4127 3008 4128 3005 4123 2996 4118 2994 4112 2973 4099 2968 4094 2964 4100 2964 4108 2951 4101 2952 4098 2948 4091 2943 4088 2923 4084 2907 4076 2893 4076 2889 4071 2871 4071 2860 4082 2856 4082 2844 4091 2838 4093 2833 4098 2818 4109 2814 4115 2816 4121 2813 4126 2813 4128 2808 4132 2807 4142 2804 4145 2783 4155 2778 4162 2773 4169 2773 4178 2770 4186 2761 4198 2757 4205 2760 4213 2756 4214 2750 4222 2745 4224 2741 4231 2734 4234 2720 4244 2686 4253 2677 4260 2668 4263 2644 4262 2636 4265 2630 4262 2626 4241 2629 4234 2642 4217 2656 4202 2660 4188 2668 4180 2668 4175 2665 4167 2658 4157 2661 4147 2654 4146 2647 4152 2607 4163 2600 4163 2595 4161 2593 4156 2586 4154 2561 4138 2542 4128 2529 4128 2525 4117 2517 4109 2514 4101 2508 4091 2507 4085 2509 4075 2510 4073 2517 4069 2506 4058 2501 4049 2501 4040 2503 4036 2513 4027 2520 4015 2522 4012 2520 4006 2522 4000 2525 3995 2529 3992 2543 3994 2536 3978 2535 3969 2532 3962 2534 3953 2529 3946 2516 3941 2507 3943 2503 3942 2489 3934 2483 3928 2480 3921 2480 3905 2479 3896 2474 3892 2465 3890 2463 3885 2462 3878 2459 3875 2456 3869 2461 3862 2470 3858 2475 3858 2482 3853 2503 3861 2509 3858 2507 3853 2508 3850 2516 3849 2524 3837 2539 3832 2543 3836 2548 3827 2554 3822 2551 3803 2562 3785 2564 3777 2552 3769 2547 3759 2529 3747 2528 3742 2527 3730 2524 3724 2527 3714 2526 3708 2517 3704 2510 3698 2502 3695 2497 3691 2493 3684 2490 3667 2492 3657 2494 3652 2502 3648 2506 3650 2506 3652 2508 3651 2508 3646 2515 3646 2523 3643 2527 3639 2534 3624 2537 3623ZM3597 4231 3603 4218 3603 4213 3601 4205 3589 4210 3584 4215 3582 4223 3585 4229 3591 4232 3597 4231ZM3579 3773 3583 3770 3586 3771 3591 3776 3580 3773 3570 3796 3571 3788 3579 3773ZM3574 3762 3578 3765 3577 3768 3572 3772 3570 3771 3569 3767 3571 3762 3574 3762ZM3295 4687 3298 4694 3298 4698 3300 4701 3297 4705 3287 4694 3286 4690 3288 4688 3288 4684 3290 4682 3295 4687ZM3202 4549 3201 4555 3203 4559 3201 4564 3199 4567 3193 4571 3197 4573 3200 4578 3201 4584 3199 4588 3197 4585 3192 4583 3188 4575 3183 4570 3181 4570 3178 4577 3177 4572 3169 4576 3165 4573 3163 4579 3146 4579 3138 4573 3137 4565 3139 4560 3148 4555 3152 4554 3165 4559 3169 4559 3169 4557 3168 4556 3170 4554 3170 4552 3181 4552 3180 4557 3187 4558 3187 4555 3192 4550 3195 4539 3198 4538 3203 4544 3203 4547 3202 4549ZM3177 4694 3179 4698 3178 4703 3175 4702 3177 4694ZM3136 4623 3136 4627 3134 4628 3127 4626 3134 4615 3136 4623ZM3084 4478 3089 4487 3083 4497 3079 4497 3075 4491 3080 4480 3084 4478Z","ch":"M3205 3351 3199 3360 3201 3373 3195 3379 3194 3390 3189 3398 3191 3404 3194 3408 3203 3409 3207 3413 3208 3427 3204 3439 3175 3435 3171 3431 3163 3428 3163 3414 3160 3412 3155 3412 3136 3417 3133 3421 3131 3431 3123 3440 3123 3455 3126 3460 3123 3466 3126 3470 3143 3476 3145 3479 3143 3486 3138 3491 3135 3498 3138 3507 3146 3516 3148 3521 3146 3527 3140 3531 3132 3534 3126 3534 3126 3527 3123 3522 3113 3511 3110 3493 3102 3489 3089 3490 3072 3498 3063 3495 3060 3497 3060 3507 3058 3511 3054 3513 3027 3511 3020 3504 3017 3493 3008 3486 3009 3481 3007 3450 2997 3460 2991 3454 2991 3451 2987 3449 2978 3451 2974 3454 2971 3461 2969 3469 2971 3473 2973 3475 2973 3486 2976 3500 2966 3531 2958 3539 2954 3548 2940 3559 2936 3564 2936 3575 2934 3582 2923 3588 2922 3592 2926 3602 2919 3608 2919 3611 2921 3614 2924 3622 2933 3625 2935 3630 2934 3635 2929 3645 2923 3654 2911 3649 2903 3652 2906 3640 2905 3635 2905 3631 2898 3616 2884 3606 2877 3605 2882 3594 2887 3587 2890 3580 2885 3573 2873 3572 2870 3567 2863 3571 2860 3571 2845 3563 2832 3544 2827 3537 2813 3529 2811 3525 2810 3517 2814 3494 2815 3476 2811 3466 2806 3465 2795 3467 2790 3470 2783 3478 2785 3481 2785 3484 2783 3489 2775 3494 2765 3507 2761 3510 2748 3514 2743 3521 2743 3525 2747 3529 2753 3541 2753 3552 2749 3562 2741 3570 2733 3572 2731 3579 2730 3591 2725 3600 2708 3605 2703 3612 2703 3618 2698 3618 2698 3623 2695 3626 2685 3625 2675 3621 2668 3622 2664 3615 2658 3610 2638 3605 2635 3606 2631 3613 2627 3613 2603 3628 2589 3626 2563 3637 2550 3636 2537 3623 2530 3602 2516 3586 2512 3584 2506 3587 2503 3584 2503 3574 2508 3566 2504 3563 2489 3560 2487 3555 2489 3544 2492 3533 2499 3519 2485 3496 2485 3493 2490 3486 2492 3476 2487 3471 2458 3463 2445 3463 2432 3466 2416 3478 2397 3482 2391 3487 2381 3501 2380 3506 2384 3520 2387 3522 2391 3520 2392 3521 2393 3528 2388 3534 2375 3543 2365 3555 2359 3558 2353 3555 2344 3556 2334 3558 2330 3561 2334 3551 2334 3549 2329 3540 2330 3536 2347 3527 2355 3526 2358 3510 2365 3492 2365 3489 2362 3484 2348 3474 2351 3470 2350 3463 2351 3458 2367 3435 2362 3429 2361 3425 2390 3396 2404 3388 2411 3380 2419 3375 2421 3372 2422 3364 2419 3358 2426 3338 2421 3327 2424 3317 2434 3311 2454 3304 2468 3294 2472 3287 2470 3281 2474 3275 2483 3269 2483 3264 2489 3261 2502 3249 2506 3243 2511 3237 2524 3226 2524 3213 2540 3201 2541 3198 2534 3189 2530 3191 2507 3194 2508 3190 2513 3181 2518 3178 2518 3173 2527 3170 2531 3164 2528 3153 2535 3150 2543 3153 2553 3151 2563 3154 2568 3153 2564 3162 2566 3167 2581 3175 2588 3171 2607 3171 2612 3169 2616 3161 2614 3153 2624 3156 2628 3152 2625 3145 2630 3145 2631 3140 2627 3137 2640 3127 2657 3122 2661 3121 2659 3129 2657 3131 2651 3131 2666 3137 2682 3133 2686 3131 2693 3122 2708 3124 2710 3132 2736 3132 2747 3129 2750 3124 2759 3119 2762 3115 2773 3113 2784 3115 2788 3123 2797 3126 2815 3125 2818 3118 2823 3114 2830 3113 2837 3123 2841 3120 2842 3113 2840 3110 2844 3107 2845 3110 2846 3103 2839 3101 2829 3103 2820 3108 2817 3108 2804 3100 2805 3097 2804 3092 2804 3090 2813 3083 2814 3077 2818 3071 2835 3066 2833 3061 2837 3060 2845 3062 2846 3071 2848 3073 2851 3071 2851 3065 2853 3063 2858 3066 2860 3072 2867 3073 2868 3076 2864 3083 2867 3088 2867 3092 2878 3092 2876 3090 2878 3084 2883 3084 2894 3093 2891 3094 2891 3096 2893 3099 2904 3104 2919 3101 2926 3096 2958 3099 2961 3103 2975 3105 3029 3140 3031 3147 3037 3156 3044 3159 3049 3165 3049 3177 3039 3191 3037 3202 3030 3210 3024 3221 3018 3237 3017 3247 3022 3261 3022 3267 3015 3278 3015 3281 3032 3284 3053 3283 3090 3295 3089 3299 3092 3300 3091 3318 3093 3322 3098 3326 3119 3333 3126 3340 3139 3346 3148 3344 3156 3340 3159 3335 3160 3328 3163 3323 3175 3323 3178 3311 3183 3305 3192 3301 3199 3312 3207 3319 3208 3324 3206 3334 3205 3351Z","nl":"M2571 1427 2571 1444 2567 1456 2571 1490 2569 1510 2564 1520 2548 1544 2545 1553 2540 1606 2536 1612 2527 1609 2517 1610 2507 1607 2482 1609 2475 1615 2476 1618 2475 1625 2483 1632 2469 1637 2471 1642 2473 1658 2477 1662 2482 1664 2513 1670 2523 1669 2528 1665 2539 1683 2542 1690 2541 1702 2535 1714 2535 1720 2539 1729 2538 1731 2529 1736 2519 1748 2510 1752 2500 1766 2484 1769 2480 1774 2478 1778 2470 1782 2469 1785 2470 1790 2473 1792 2489 1799 2496 1806 2496 1812 2492 1815 2483 1827 2477 1830 2461 1831 2441 1837 2428 1846 2412 1842 2414 1849 2412 1852 2405 1854 2405 1849 2394 1846 2390 1840 2382 1841 2362 1831 2356 1834 2369 1848 2354 1844 2325 1855 2324 1858 2328 1861 2331 1867 2331 1873 2327 1876 2326 1880 2334 1881 2341 1885 2342 1887 2340 1896 2344 1901 2358 1907 2355 1913 2355 1921 2376 1947 2378 1963 2376 1980 2379 1984 2377 1986 2376 1996 2367 2005 2357 2022 2351 2030 2349 2036 2348 2043 2350 2049 2355 2051 2364 2045 2369 2046 2362 2051 2367 2054 2364 2058 2353 2064 2334 2078 2326 2091 2322 2091 2318 2086 2315 2085 2309 2087 2313 2103 2313 2110 2324 2107 2332 2109 2339 2108 2339 2109 2337 2114 2338 2121 2351 2128 2348 2133 2351 2139 2349 2144 2347 2147 2340 2148 2338 2151 2338 2160 2335 2162 2332 2162 2334 2168 2337 2169 2337 2175 2298 2174 2290 2168 2285 2174 2281 2174 2278 2172 2280 2161 2268 2156 2265 2151 2264 2144 2278 2129 2284 2127 2292 2112 2284 2112 2292 2100 2294 2093 2292 2090 2294 2083 2295 2082 2297 2084 2300 2080 2301 2075 2300 2071 2308 2069 2304 2064 2304 2061 2307 2058 2305 2053 2295 2054 2289 2047 2285 2045 2271 2046 2265 2041 2254 2037 2250 2034 2247 2021 2244 2017 2239 2014 2235 2014 2219 2022 2185 2022 2185 2012 2181 2008 2170 2008 2167 2006 2163 1995 2156 1988 2156 1978 2159 1969 2155 1962 2149 1957 2146 1957 2142 1966 2134 1977 2130 1981 2125 1982 2115 1978 2097 1976 2098 1972 2109 1976 2107 1971 2109 1962 2109 1957 2107 1955 2100 1951 2091 1954 2076 1972 2071 1975 2062 1973 2054 1974 2050 1972 2052 1959 2048 1957 2043 1957 2022 1967 2024 1970 2022 1977 2029 1985 2029 1988 2029 1993 2025 1995 2016 1994 2005 1989 1999 1989 1997 1985 1996 1976 1994 1974 1992 1977 1987 1978 1970 1978 1962 1974 1951 1966 1940 1963 1937 1965 1929 1979 1915 1983 1907 1976 1895 1971 1888 1964 1872 1967 1862 1964 1858 1962 1850 1950 1841 1941 1841 1936 1843 1934 1862 1921 1919 1917 1925 1921 1930 1929 1923 1933 1923 1935 1942 1937 1951 1941 1959 1947 1969 1966 1973 1968 1984 1966 1987 1968 2003 1966 2006 1959 2005 1952 2001 1947 1978 1940 1966 1940 1946 1923 1961 1917 1979 1917 1984 1919 1989 1923 1988 1917 1985 1915 1975 1914 1971 1911 1970 1905 1970 1899 1973 1896 1983 1894 1976 1889 1962 1885 1959 1881 1958 1871 1955 1865 1950 1861 1944 1857 1941 1860 1923 1864 1921 1855 1927 1852 1940 1848 1941 1846 1945 1846 1958 1850 1963 1847 1954 1833 1957 1827 1950 1806 1951 1803 1953 1802 1962 1803 1970 1802 1976 1798 2004 1766 2028 1733 2048 1699 2059 1666 2061 1656 2064 1648 2073 1590 2079 1561 2087 1541 2091 1512 2094 1510 2106 1512 2108 1510 2109 1512 2106 1521 2111 1526 2118 1529 2126 1528 2139 1519 2158 1514 2200 1478 2217 1471 2221 1464 2226 1443 2231 1434 2241 1423 2249 1420 2259 1409 2272 1406 2278 1401 2310 1390 2317 1385 2321 1385 2334 1378 2391 1376 2399 1380 2405 1376 2434 1368 2480 1362 2499 1365 2507 1370 2513 1395 2523 1402 2536 1408 2540 1407 2544 1409 2550 1407 2550 1409 2547 1411 2548 1415 2548 1420 2571 1427ZM1853 1978 1856 1975 1859 1975 1871 1983 1890 1988 1897 1993 1916 1997 1921 1996 1940 1988 1942 1985 1945 1977 1957 1980 1962 1989 1972 1992 1979 1993 1984 1987 1991 1989 1991 1991 1989 2001 1981 2011 1972 2018 1947 2030 1939 2037 1934 2038 1911 2039 1906 2034 1906 2027 1904 2024 1901 2021 1872 2013 1854 2016 1852 2018 1851 2028 1842 2029 1836 2028 1830 2026 1825 2021 1822 2013 1823 1999 1822 1987 1853 1978ZM1954 1893 1968 1899 1968 1904 1965 1907 1959 1910 1941 1913 1929 1907 1926 1900 1911 1890 1909 1890 1902 1897 1890 1896 1888 1892 1888 1882 1895 1878 1912 1875 1937 1877 1944 1881 1954 1893ZM2123 1469 2126 1469 2123 1477 2117 1485 2108 1492 2104 1500 2097 1502 2090 1499 2086 1491 2091 1475 2096 1468 2105 1460 2115 1444 2121 1444 2122 1446 2121 1450 2125 1459 2125 1465 2123 1467 2123 1469ZM2127 1424 2141 1413 2154 1406 2163 1407 2163 1409 2151 1412 2125 1436 2120 1434 2127 1424ZM2228 1369 2257 1364 2252 1370 2236 1372 2237 1376 2235 1377 2226 1378 2184 1394 2178 1394 2176 1390 2178 1385 2189 1381 2192 1378 2222 1373 2228 1369ZM2321 1358 2329 1362 2310 1366 2290 1366 2275 1371 2271 1370 2267 1365 2268 1361 2271 1359 2321 1358ZM2398 1346 2404 1348 2404 1350 2368 1359 2364 1364 2362 1361 2364 1360 2362 1356 2367 1352 2379 1348 2398 1346ZM2427 1332 2438 1337 2435 1339 2424 1335 2424 1333 2427 1332Z","li":"M3024 3221 3029 3227 3028 3231 3032 3241 3030 3250 3036 3254 3041 3260 3043 3268 3041 3276 3036 3283 3032 3284 3015 3281 3015 3278 3022 3267 3022 3261 3017 3247 3018 3237 3024 3221Z","xserbia":"M5099 3556 5134 3607 5177 3634 5202 3679 5217 3671 5213 3718 5221 3745 5215 3756 5257 3800 5357 3857 5329 3901 5365 3933 5332 3941 5327 3950 5338 3963 5373 3967 5388 3994 5454 4002 5480 4049 5538 3980 5604 4025 5592 4037 5569 4030 5550 4050 5557 4088 5588 4108 5590 4132 5574 4148 5571 4181 5536 4198 5524 4258 5548 4309 5557 4358 5597 4384 5647 4448 5597 4534 5554 4539 5538 4556 5550 4579 5538 4628 5560 4656 5538 4702 5515 4704 5508 4689 5474 4708 5442 4700 5393 4729 5370 4726 5361 4698 5381 4684 5409 4599 5334 4577 5339 4544 5311 4534 5301 4501 5289 4502 5278 4473 5229 4449 5234 4435 5226 4423 5184 4441 5196 4467 5191 4484 5158 4510 5158 4544 5133 4552 5132 4528 5088 4507 5052 4466 5028 4473 5010 4450 4987 4447 4944 4385 4905 4356 4922 4323 4938 4318 4951 4338 4966 4331 4970 4306 4960 4271 4917 4202 4974 4207 4991 4189 4942 4143 4931 4118 4902 4112 4892 4091 4896 4045 4933 3985 4944 3938 4907 3922 4874 3940 4869 3925 4897 3914 4888 3907 4880 3859 4897 3856 4895 3841 4915 3852 4951 3839 4869 3786 4878 3774 4873 3750 4892 3747 4852 3728 4864 3700 4841 3655 4843 3643 4852 3640 4846 3632 4852 3621 4869 3623 4883 3596 4922 3605 4978 3551 5099 3556Z","xcroatia":"M4353 3436 4450 3485 4491 3554 4522 3565 4543 3601 4538 3605 4596 3619 4609 3646 4648 3669 4717 3665 4756 3677 4804 3628 4827 3635 4852 3621 4846 3632 4852 3640 4841 3655 4864 3700 4852 3728 4892 3747 4873 3750 4878 3774 4866 3782 4951 3839 4915 3852 4895 3841 4897 3856 4880 3862 4888 3907 4897 3914 4869 3925 4874 3940 4850 3942 4829 3926 4830 3898 4808 3874 4783 3872 4777 3883 4723 3853 4706 3871 4676 3855 4644 3881 4615 3851 4575 3866 4568 3852 4556 3858 4533 3843 4518 3856 4471 3829 4467 3815 4444 3845 4390 3833 4348 3900 4310 3871 4291 3836 4246 3843 4234 3922 4242 3946 4233 3969 4249 3991 4265 3983 4292 4013 4288 4038 4309 4044 4313 4087 4326 4095 4329 4138 4350 4175 4384 4202 4425 4268 4493 4342 4534 4361 4538 4409 4603 4486 4605 4515 4582 4512 4573 4496 4579 4491 4566 4495 4571 4491 4564 4481 4503 4436 4458 4378 4363 4347 4376 4336 4310 4342 4320 4353 4308 4356 4279 4349 4284 4336 4272 4332 4270 4312 4280 4307 4267 4305 4277 4305 4277 4293 4229 4271 4119 4141 4119 4115 4130 4123 4130 4109 4149 4125 4143 4100 4174 4120 4195 4118 4152 4094 4093 4029 4069 3983 4076 3912 4063 3872 4001 3806 4002 3815 3957 3797 3943 3854 3924 3882 3929 3901 3910 3915 3913 3904 3905 3889 3911 3905 3892 3930 3896 3956 3875 3950 3881 3967 3878 3968 3855 3938 3866 3934 3856 3932 3853 3911 3823 3878 3821 3865 3843 3860 3818 3857 3814 3808 3821 3804 3807 3796 3800 3747 3875 3773 3894 3757 3892 3746 3969 3757 4010 3700 4027 3740 4052 3760 4077 3746 4119 3771 4155 3764 4162 3755 4144 3719 4164 3708 4141 3683 4179 3655 4223 3647 4228 3589 4206 3566 4216 3537 4294 3508 4298 3487 4341 3487 4332 3452 4353 3436ZM4762 4637 4773 4675 4655 4563 4622 4552 4627 4559 4628 4569 4523 4505 4490 4501 4481 4485 4528 4493 4626 4548 4608 4533 4639 4527 4650 4557 4762 4637ZM4558 4560 4627 4592 4545 4563 4554 4559 4558 4560ZM4409 4505 4520 4523 4452 4530 4414 4522 4424 4509 4409 4505ZM4417 4462 4359 4441 4400 4443 4387 4431 4396 4431 4428 4451 4519 4462 4417 4462ZM4466 4567 4462 4580 4443 4571 4453 4565 4466 4567ZM4368 4405 4373 4381 4460 4406 4445 4420 4408 4421 4368 4405ZM4359 4400 4326 4384 4326 4378 4351 4383 4359 4400ZM4338 4346 4359 4353 4328 4353 4338 4346ZM4334 4477 4330 4488 4310 4496 4298 4495 4303 4488 4296 4481 4334 4477ZM4236 4312 4223 4309 4209 4298 4218 4298 4236 4312ZM4178 4234 4143 4197 4166 4209 4178 4234ZM4136 4238 4158 4256 4167 4267 4136 4238ZM4138 4191 4115 4172 4103 4151 4136 4180 4138 4191ZM4072 4053 4040 3989 4061 4020 4100 4042 4106 4055 4074 4034 4101 4068 4110 4075 4100 4057 4141 4098 4124 4090 4134 4106 4117 4106 4109 4088 4115 4084 4072 4053ZM4134 4226 4117 4224 4129 4238 4115 4226 4062 4147 4134 4226ZM4057 4149 4066 4158 4059 4158 4056 4154 4057 4149ZM4064 3985 4025 3960 4038 3960 4030 3946 4044 3946 4064 3985ZM4035 3916 4019 3907 4018 3886 3996 3891 3979 3874 4000 3860 4004 3825 4013 3829 4013 3850 4026 3852 4026 3874 4041 3878 4056 3907 4035 3916ZM4054 4090 4044 4091 4045 4075 4051 4075 4054 4090ZM4044 4112 4051 4120 4040 4118 4044 4112ZM4016 4098 4025 4108 4013 4096 4016 4098ZM3985 3960 3998 4014 3980 4003 3954 3928 3955 3917 3972 3928 3977 3913 3951 3866 3957 3848 3966 3849 3972 3889 3989 3909 3985 3960ZM4000 4049 3967 4028 3962 3985 3974 3994 3976 4020 4000 4049ZM3942 4012 3951 3997 3948 4017 3942 4012Z","si":"M3816 3753 3816 3750 3818 3745 3814 3743 3813 3738 3816 3739 3849 3734 3847 3729 3840 3722 3850 3721 3858 3725 3867 3724 3875 3714 3876 3710 3874 3710 3869 3705 3854 3677 3840 3670 3831 3663 3821 3661 3814 3654 3812 3651 3813 3641 3821 3622 3823 3610 3820 3604 3801 3610 3792 3598 3798 3592 3798 3588 3796 3587 3800 3580 3822 3562 3828 3552 3826 3546 3811 3545 3805 3538 3793 3533 3784 3531 3787 3537 3781 3537 3777 3527 3776 3520 3773 3513 3778 3510 3786 3494 3805 3483 3819 3467 3831 3467 3834 3465 3836 3459 3836 3452 3838 3448 3838 3444 3854 3448 3870 3445 3875 3446 3893 3455 3903 3454 3910 3456 3925 3468 3976 3468 3979 3473 3985 3476 3995 3475 4002 3486 4005 3485 4011 3470 4020 3468 4026 3462 4029 3462 4035 3452 4045 3451 4049 3449 4054 3439 4059 3424 4065 3418 4072 3418 4079 3414 4082 3414 4085 3420 4092 3409 4103 3405 4131 3408 4167 3406 4182 3415 4188 3414 4192 3410 4195 3401 4198 3399 4213 3397 4215 3393 4216 3385 4218 3387 4239 3389 4252 3383 4257 3382 4276 3391 4284 3393 4290 3399 4289 3392 4287 3387 4283 3384 4281 3377 4280 3372 4282 3357 4281 3354 4305 3341 4313 3343 4339 3341 4345 3347 4351 3350 4345 3366 4347 3377 4353 3386 4356 3385 4356 3390 4365 3394 4366 3400 4358 3407 4359 3411 4370 3419 4378 3431 4384 3437 4387 3449 4380 3444 4372 3444 4366 3438 4356 3436 4355 3438 4353 3436 4351 3439 4337 3446 4332 3452 4332 3456 4335 3469 4336 3479 4340 3482 4341 3487 4327 3490 4321 3487 4314 3482 4312 3482 4307 3488 4298 3487 4298 3500 4294 3508 4286 3513 4277 3515 4264 3522 4251 3523 4245 3527 4242 3534 4237 3537 4220 3535 4216 3537 4213 3543 4206 3558 4206 3566 4209 3573 4213 3577 4223 3583 4228 3589 4223 3602 4223 3623 4220 3633 4223 3643 4223 3647 4221 3650 4213 3654 4206 3654 4194 3652 4186 3657 4179 3655 4177 3657 4176 3660 4178 3665 4175 3668 4151 3676 4141 3683 4140 3686 4144 3690 4145 3694 4151 3699 4152 3697 4156 3694 4160 3700 4164 3708 4160 3708 4150 3712 4148 3717 4144 3719 4150 3743 4152 3748 4162 3755 4155 3764 4146 3765 4127 3773 4119 3771 4103 3756 4093 3756 4089 3753 4084 3752 4077 3746 4073 3746 4072 3752 4068 3759 4060 3762 4052 3760 4049 3752 4031 3744 4027 3740 4028 3733 4026 3729 4016 3722 4012 3715 4012 3701 4010 3700 4007 3701 3995 3718 3993 3725 3992 3733 3988 3742 3977 3752 3969 3757 3951 3756 3939 3751 3925 3757 3915 3758 3899 3748 3892 3746 3889 3749 3889 3752 3894 3757 3891 3761 3882 3765 3875 3773 3861 3770 3849 3761 3824 3762 3816 3753Z","xbulgaria":"M5620 4798 5559 4761 5522 4706 5538 4702 5560 4656 5538 4628 5550 4581 5538 4556 5554 4539 5597 4534 5647 4448 5597 4384 5557 4358 5548 4309 5524 4258 5534 4202 5571 4181 5582 4136 5656 4172 5655 4190 5628 4202 5621 4231 5628 4248 5745 4236 5876 4274 5936 4259 5992 4279 6033 4275 6119 4305 6192 4281 6264 4197 6435 4147 6478 4163 6504 4195 6553 4191 6570 4215 6607 4202 6624 4249 6624 4433 6606 4439 6614 4453 6602 4491 6604 4585 6572 4586 6574 4602 6552 4611 6556 4633 6535 4630 6518 4656 6520 4672 6522 4662 6552 4663 6570 4676 6569 4695 6583 4707 6577 4722 6621 4779 6624 4800 6505 4800 6476 4770 6464 4783 6438 4775 6419 4800 5620 4798Z","xsanmarino":"M3585 4229 3584 4215 3601 4205 3597 4231 3585 4229Z","xmonaco":"M2612 4271 2611 4285 2604 4283 2612 4271Z","xandorra":"M1500 4651 1451 4670 1443 4654 1451 4644 1443 4641 1455 4607 1470 4605 1505 4617 1513 4631 1500 4651Z","xmontenegro":"M4780 4680 4761 4632 4772 4631 4783 4600 4763 4555 4768 4541 4761 4514 4770 4495 4801 4494 4797 4462 4805 4430 4836 4398 4856 4396 4869 4420 4885 4407 4852 4353 4866 4336 4882 4348 4909 4340 4909 4364 4944 4385 4987 4447 5010 4450 5028 4473 5052 4466 5088 4507 5134 4533 5133 4552 5108 4559 5101 4577 5080 4568 5071 4577 5086 4604 5078 4636 5062 4647 5027 4660 5014 4643 5012 4606 4992 4618 4925 4743 4944 4769 4941 4800 4899 4800 4888 4767 4854 4733 4849 4715 4828 4719 4808 4684 4796 4689 4782 4673 4812 4682 4810 4655 4774 4663 4780 4680Z","xbosniaandherz":"M4589 4520 4601 4523 4594 4517 4610 4502 4538 4409 4534 4361 4493 4342 4425 4268 4384 4202 4350 4175 4329 4138 4326 4095 4313 4087 4309 4044 4288 4038 4292 4013 4265 3983 4249 3991 4233 3969 4242 3946 4234 3922 4246 3843 4291 3836 4310 3871 4348 3900 4390 3833 4444 3845 4467 3815 4471 3829 4518 3856 4533 3843 4556 3858 4568 3852 4575 3866 4615 3851 4644 3881 4676 3855 4706 3871 4723 3853 4777 3883 4783 3872 4808 3874 4830 3898 4829 3926 4850 3942 4907 3922 4943 3934 4933 3985 4896 4045 4892 4091 4902 4112 4931 4118 4945 4147 4990 4184 4974 4207 4917 4202 4965 4281 4966 4331 4951 4338 4938 4318 4920 4324 4913 4340 4882 4348 4866 4336 4854 4348 4885 4407 4869 4420 4856 4396 4836 4398 4805 4430 4797 4462 4801 4494 4764 4502 4763 4555 4783 4600 4772 4631 4751 4630 4675 4578 4648 4555 4639 4527 4608 4533 4589 4520Z","xmoldova":"M6355 2920 6367 2901 6386 2914 6386 2890 6397 2882 6419 2895 6436 2892 6437 2880 6470 2892 6543 2854 6583 2868 6624 2902 6624 3291 6586 3257 6572 3217 6541 3187 6541 3162 6522 3152 6489 3100 6472 3056 6479 3052 6461 3023 6462 3005 6447 2997 6439 2964 6423 2957 6429 2950 6391 2922 6355 2920Z","xjersey":"M732 2622 778 2636 774 2648 734 2645 732 2622Z","xguernsey":"M648 2570 682 2548 673 2571 648 2570ZM706 2568 711 2571 706 2576 706 2568ZM737 2484 743 2487 735 2488 737 2484ZM691 2555 692 2558 691 2561 691 2555Z","xisleofman":"M269 1179 236 1181 251 1134 286 1090 321 1076 316 1095 329 1114 269 1179Z","states":"M3972 2096 3966 2090 3959 2088 3953 2089 3948 2094 3943 2105 3956 2109 3954 2111 3954 2114 3959 2119 3971 2124 3970 2131 3964 2136 3949 2135 3942 2136 3934 2146 3903 2159 3889 2159 3882 2166 3876 2166 3873 2171 3874 2177 3864 2183 3852 2183 3837 2186 3810 2188 3802 2193 3805 2197 3804 2201 3798 2207 3799 2211 3789 2221 3786 2222 3781 2220 3776 2212 3774 2212 3765 2219 3761 2227 3757 2229 3747 2225 3741 2242 3738 2247 3733 2251 3723 2250 3714 2253 3707 2251 3704 2252 3701 2270 3693 2279 3686 2278 3666 2267 3661 2270 3651 2271 3642 2282 3629 2280 3606 2283 3600 2289 3598 2297 3585 2305 3579 2316 3573 2322 3572 2327 3567 2335 3567 2340 3568 2350 3566 2352 3562 2351 3560 2348 3557 2335 3552 2330 3554 2325 3554 2323 3547 2322 3542 2319 3540 2309 3536 2306 3527 2306 3525 2303 3515 2302 3505 2295 3503 2284 3499 2282 3495 2276 3489 2275 3487 2273 3489 2270 3494 2267 3497 2261 3496 2257 3493 2253 3494 2248 3505 2236 3509 2236 3513 2240 3516 2241 3523 2232 3530 2233 3535 2231 3538 2225 3538 2219 3543 2212 3556 2212 3566 2205 3570 2198 3561 2196 3559 2190 3559 2185 3554 2183 3556 2177 3560 2175 3563 2171 3557 2165 3557 2162 3571 2158 3579 2152 3590 2153 3597 2143 3605 2139 3606 2136 3610 2137 3623 2137 3626 2139 3633 2132 3633 2130 3629 2121 3624 2114 3611 2106 3603 2091 3601 2083 3571 2074 3559 2075 3550 2073 3549 2072 3548 2067 3542 2059 3543 2051 3537 2049 3537 2047 3540 2041 3539 2032 3535 2024 3533 2012 3535 2006 3542 2003 3543 1997 3540 1987 3540 1976 3538 1972 3537 1966 3544 1959 3545 1941 3551 1937 3553 1931 3565 1935 3576 1930 3591 1928 3592 1926 3593 1920 3595 1919 3611 1919 3613 1921 3632 1918 3636 1920 3640 1916 3644 1910 3646 1909 3659 1912 3675 1900 3681 1899 3683 1903 3685 1905 3695 1909 3698 1912 3705 1909 3710 1915 3716 1916 3724 1924 3729 1924 3735 1929 3734 1936 3740 1941 3743 1951 3742 1954 3739 1957 3741 1963 3740 1973 3736 1978 3738 1984 3745 1979 3748 1980 3751 1984 3782 1974 3791 1978 3806 1991 3851 1996 3891 1992 3905 1972 3910 1958 3917 1948 3928 1942 3940 1939 3949 1940 3963 1947 3970 1945 3996 1933 4004 1931 4013 1931 4026 1937 4034 1938 4035 1941 4039 1945 4074 1959 4081 1965 4083 1969 4081 1973 4084 1999 4095 2018 4094 2027 4096 2029 4090 2043 4088 2063 4084 2069 4083 2081 4064 2125 4055 2137 4055 2142 4050 2154 4045 2157 4033 2155 4023 2148 4016 2146 4015 2144 4016 2139 4020 2127 4019 2124 4006 2128 4004 2126 4009 2115 4009 2107 4002 2100 3995 2097 3991 2089 3989 2093 3987 2094 3980 2094 3972 2096ZM3522 2305 3528 2313 3529 2317 3528 2321 3523 2327 3525 2331 3534 2337 3541 2345 3543 2353 3542 2365 3544 2369 3552 2376 3554 2379 3555 2387 3588 2405 3595 2406 3598 2409 3599 2413 3597 2421 3608 2426 3609 2429 3607 2439 3601 2452 3597 2451 3595 2466 3592 2469 3584 2473 3582 2477 3589 2490 3604 2499 3605 2502 3605 2506 3604 2510 3606 2511 3605 2514 3614 2521 3617 2535 3621 2543 3628 2547 3629 2562 3632 2571 3645 2579 3649 2583 3656 2597 3659 2600 3674 2603 3678 2603 3677 2599 3679 2598 3690 2602 3702 2612 3704 2620 3713 2629 3731 2654 3737 2664 3742 2668 3754 2668 3760 2672 3774 2688 3777 2694 3777 2702 3780 2707 3791 2716 3796 2719 3800 2710 3802 2709 3807 2710 3817 2717 3820 2716 3821 2722 3826 2732 3833 2737 3843 2740 3857 2766 3861 2770 3855 2785 3861 2791 3858 2794 3858 2797 3859 2807 3858 2816 3853 2829 3845 2832 3841 2843 3833 2839 3830 2835 3824 2830 3803 2825 3790 2828 3788 2832 3791 2845 3787 2856 3787 2871 3784 2882 3781 2887 3762 2904 3755 2908 3728 2913 3708 2921 3689 2937 3675 2941 3667 2952 3651 2966 3652 2974 3655 2981 3669 2995 3675 3011 3688 3023 3695 3038 3700 3046 3688 3067 3686 3075 3681 3083 3684 3086 3695 3088 3706 3086 3711 3091 3714 3098 3716 3106 3716 3113 3713 3121 3709 3125 3710 3131 3707 3138 3709 3152 3702 3160 3696 3157 3691 3159 3679 3150 3668 3139 3664 3138 3659 3134 3658 3126 3660 3119 3665 3116 3653 3105 3655 3100 3634 3097 3624 3101 3612 3111 3604 3111 3594 3103 3590 3093 3586 3092 3575 3095 3564 3093 3554 3096 3551 3091 3554 3080 3541 3088 3542 3092 3547 3098 3547 3106 3546 3111 3541 3118 3495 3117 3478 3120 3476 3122 3474 3127 3472 3127 3433 3123 3427 3129 3423 3142 3420 3146 3406 3149 3397 3147 3393 3148 3383 3159 3388 3161 3389 3164 3387 3167 3372 3169 3363 3180 3358 3182 3354 3181 3354 3173 3350 3171 3345 3173 3329 3183 3308 3183 3305 3181 3303 3177 3305 3174 3304 3170 3295 3159 3285 3154 3283 3152 3291 3146 3285 3141 3266 3146 3262 3141 3236 3131 3231 3131 3222 3141 3211 3140 3206 3136 3205 3134 3207 3129 3206 3126 3201 3127 3198 3128 3201 3137 3199 3152 3202 3154 3205 3158 3205 3168 3201 3181 3198 3186 3190 3190 3184 3201 3177 3209 3164 3217 3148 3219 3148 3218 3150 3213 3155 3211 3154 3205 3158 3194 3158 3188 3155 3186 3146 3188 3143 3191 3139 3190 3133 3192 3132 3190 3130 3181 3128 3179 3132 3175 3133 3172 3131 3168 3122 3154 3116 3157 3114 3156 3112 3148 3107 3143 3107 3138 3102 3140 3090 3138 3085 3140 3081 3137 3080 3127 3075 3123 3069 3125 3060 3141 3054 3143 3042 3143 3030 3140 3042 3123 3050 3121 3055 3117 3062 3119 3071 3114 3085 3100 3091 3098 3099 3101 3108 3102 3119 3097 3128 3096 3132 3105 3134 3103 3135 3096 3142 3097 3143 3093 3141 3087 3140 3071 3137 3069 3133 3063 3134 3060 3139 3059 3143 3055 3138 3042 3134 3040 3136 3037 3138 3031 3139 3020 3134 3010 3137 3006 3143 2990 3144 2983 3144 2972 3139 2956 3128 2909 3118 2889 3115 2889 3114 2886 3126 2869 3125 2865 3130 2859 3143 2854 3144 2855 3145 2859 3147 2860 3166 2848 3167 2845 3170 2842 3180 2840 3178 2838 3180 2831 3180 2826 3178 2819 3182 2815 3182 2813 3173 2806 3170 2799 3170 2795 3175 2789 3180 2793 3186 2793 3190 2801 3201 2788 3204 2790 3202 2797 3203 2800 3214 2790 3209 2780 3203 2777 3201 2773 3203 2768 3203 2760 3206 2756 3207 2751 3205 2745 3206 2730 3204 2728 3208 2726 3208 2724 3203 2712 3198 2705 3190 2698 3187 2691 3171 2685 3172 2680 3168 2676 3168 2673 3162 2669 3167 2667 3169 2662 3169 2656 3164 2652 3160 2653 3146 2639 3149 2636 3146 2631 3145 2625 3142 2620 3143 2618 3147 2620 3148 2619 3146 2610 3147 2605 3141 2600 3141 2589 3145 2585 3151 2585 3145 2570 3139 2567 3143 2558 3141 2552 3142 2547 3137 2544 3137 2539 3134 2537 3129 2542 3130 2544 3130 2547 3123 2555 3105 2555 3104 2535 3100 2531 3102 2528 3100 2526 3093 2532 3091 2536 3088 2537 3086 2536 3090 2530 3090 2524 3094 2517 3085 2505 3085 2493 3077 2484 3071 2486 3064 2494 3060 2484 3055 2488 3055 2493 3050 2494 3045 2490 3047 2483 3049 2481 3049 2470 3050 2468 3049 2465 3040 2469 3034 2465 3029 2466 3015 2461 3001 2465 2989 2465 2983 2470 2985 2475 2984 2480 2994 2484 2995 2485 2994 2490 2997 2490 3000 2485 3005 2487 3003 2501 3005 2505 3001 2508 2996 2505 2980 2510 2978 2512 2979 2517 2973 2526 2957 2526 2946 2529 2944 2527 2937 2517 2944 2508 2942 2494 2949 2491 2948 2485 2952 2477 2946 2474 2946 2471 2950 2464 2948 2461 2945 2462 2942 2460 2940 2456 2940 2447 2936 2451 2928 2428 2928 2404 2933 2406 2930 2400 2931 2396 2929 2394 2928 2387 2925 2385 2921 2386 2918 2384 2924 2380 2925 2370 2944 2362 2953 2367 2952 2371 2959 2364 2960 2359 2968 2357 2987 2358 2996 2363 3002 2372 3009 2373 3021 2368 3023 2365 3022 2357 3026 2350 3020 2346 3022 2338 3021 2329 3028 2329 3031 2332 3036 2331 3039 2333 3051 2330 3052 2328 3051 2324 3054 2317 3068 2308 3067 2296 3072 2279 3074 2276 3079 2274 3084 2280 3090 2280 3114 2269 3120 2262 3128 2245 3142 2231 3143 2236 3156 2236 3160 2239 3162 2246 3181 2253 3183 2257 3184 2262 3195 2273 3194 2277 3195 2281 3205 2280 3208 2286 3213 2290 3215 2294 3225 2292 3228 2298 3233 2302 3234 2312 3233 2319 3236 2325 3235 2329 3236 2331 3238 2333 3251 2334 3258 2338 3259 2337 3260 2327 3261 2326 3265 2327 3273 2326 3279 2328 3282 2326 3281 2319 3276 2317 3273 2313 3267 2312 3257 2303 3258 2293 3265 2293 3271 2284 3275 2285 3288 2282 3292 2285 3301 2284 3310 2295 3312 2291 3317 2292 3322 2296 3334 2290 3336 2294 3339 2295 3343 2301 3339 2307 3340 2310 3350 2319 3353 2314 3355 2317 3362 2318 3362 2313 3364 2308 3363 2304 3365 2298 3365 2294 3367 2292 3363 2279 3363 2272 3361 2258 3374 2252 3375 2248 3380 2244 3395 2246 3398 2251 3394 2254 3394 2267 3401 2272 3405 2272 3407 2281 3415 2286 3421 2285 3423 2282 3433 2284 3465 2276 3473 2280 3473 2283 3474 2283 3489 2275 3494 2275 3503 2284 3505 2295 3515 2302 3525 2303 3527 2306 3522 2305ZM2357 2381 2360 2368 2363 2360 2361 2356 2362 2352 2369 2348 2370 2345 2369 2339 2367 2336 2375 2327 2387 2323 2391 2320 2391 2314 2394 2309 2396 2307 2409 2308 2411 2305 2411 2303 2416 2303 2421 2300 2414 2288 2415 2285 2417 2285 2425 2292 2427 2298 2441 2289 2452 2287 2459 2290 2458 2294 2460 2295 2469 2291 2475 2297 2478 2298 2493 2293 2494 2291 2490 2282 2490 2273 2485 2269 2486 2264 2486 2259 2498 2254 2502 2260 2508 2261 2511 2257 2510 2243 2516 2241 2521 2234 2533 2230 2545 2222 2551 2224 2553 2223 2556 2219 2563 2220 2569 2214 2572 2209 2575 2210 2577 2214 2588 2214 2599 2211 2606 2207 2608 2199 2607 2190 2608 2189 2620 2188 2637 2184 2644 2180 2650 2180 2653 2174 2662 2171 2665 2166 2668 2167 2669 2162 2664 2157 2677 2148 2683 2148 2683 2144 2681 2137 2680 2127 2689 2120 2700 2123 2698 2136 2705 2140 2716 2150 2722 2149 2725 2159 2724 2168 2734 2182 2739 2193 2746 2191 2754 2195 2751 2205 2756 2219 2760 2224 2754 2238 2750 2241 2746 2242 2741 2237 2738 2236 2729 2244 2728 2260 2731 2264 2728 2268 2725 2276 2722 2280 2733 2284 2734 2287 2737 2289 2743 2301 2749 2307 2751 2316 2751 2319 2746 2321 2737 2321 2734 2326 2736 2329 2732 2335 2726 2331 2713 2340 2707 2351 2709 2355 2714 2359 2712 2367 2707 2364 2700 2364 2698 2368 2696 2375 2683 2384 2698 2397 2700 2403 2704 2408 2720 2405 2737 2394 2762 2386 2769 2387 2793 2412 2797 2422 2794 2433 2802 2447 2804 2455 2809 2467 2810 2470 2821 2470 2820 2473 2813 2482 2807 2483 2802 2487 2798 2493 2798 2501 2809 2526 2807 2533 2811 2540 2818 2558 2818 2560 2814 2562 2814 2564 2824 2567 2826 2571 2823 2577 2825 2587 2817 2605 2822 2607 2821 2611 2803 2630 2797 2667 2783 2697 2773 2710 2767 2713 2764 2710 2745 2706 2714 2690 2700 2690 2684 2686 2674 2689 2666 2687 2657 2689 2651 2681 2634 2675 2625 2662 2627 2659 2626 2655 2614 2653 2613 2649 2601 2649 2590 2638 2589 2628 2590 2625 2595 2624 2597 2621 2599 2614 2602 2611 2603 2605 2608 2599 2608 2596 2609 2592 2606 2588 2590 2583 2590 2580 2582 2571 2581 2566 2592 2555 2593 2553 2592 2549 2590 2548 2590 2540 2586 2531 2586 2527 2579 2530 2573 2531 2560 2520 2546 2519 2533 2511 2527 2514 2522 2512 2506 2522 2477 2535 2469 2535 2456 2541 2433 2540 2406 2542 2406 2530 2407 2527 2419 2508 2416 2503 2420 2499 2434 2490 2432 2488 2433 2486 2435 2486 2433 2480 2433 2477 2435 2476 2434 2471 2436 2461 2428 2458 2415 2457 2403 2448 2397 2450 2394 2442 2381 2434 2375 2419 2372 2413 2370 2417 2362 2401 2360 2389 2357 2385 2359 2381 2357 2381ZM2405 2563 2405 2552 2406 2542 2433 2540 2456 2541 2469 2535 2477 2535 2506 2522 2522 2512 2527 2514 2533 2511 2546 2519 2560 2520 2573 2531 2579 2530 2586 2527 2586 2531 2590 2540 2590 2548 2592 2549 2593 2553 2592 2555 2581 2566 2582 2571 2590 2580 2590 2583 2606 2588 2609 2592 2608 2596 2608 2599 2603 2605 2602 2611 2599 2614 2597 2621 2595 2624 2590 2625 2589 2631 2590 2638 2601 2649 2605 2650 2601 2652 2598 2660 2591 2662 2586 2668 2580 2666 2563 2666 2548 2657 2547 2659 2547 2664 2541 2668 2537 2664 2535 2656 2535 2645 2530 2645 2516 2638 2500 2637 2499 2641 2501 2651 2498 2656 2477 2652 2475 2648 2476 2641 2475 2636 2471 2638 2467 2627 2463 2624 2463 2619 2446 2602 2445 2599 2446 2596 2450 2596 2451 2593 2439 2579 2438 2573 2434 2569 2416 2560 2407 2564 2405 2563ZM2904 931 2919 936 2960 945 2964 947 2967 958 2970 959 2987 959 2998 954 3001 957 3010 957 3022 952 3026 948 3031 946 3036 940 3036 951 3046 954 3058 955 3066 958 3079 965 3083 973 3097 969 3096 963 3101 963 3107 966 3112 971 3115 984 3121 990 3118 991 3112 990 3104 994 3104 998 3117 996 3120 1000 3124 998 3125 1000 3124 1004 3125 1014 3123 1032 3119 1040 3111 1048 3103 1052 3086 1055 3086 1057 3095 1061 3142 1051 3145 1052 3157 1062 3153 1065 3156 1077 3155 1081 3148 1087 3145 1088 3146 1090 3145 1092 3148 1097 3145 1103 3149 1101 3152 1098 3161 1076 3170 1074 3179 1067 3188 1068 3204 1078 3234 1090 3252 1105 3260 1107 3269 1105 3286 1092 3300 1086 3316 1084 3316 1086 3307 1086 3314 1087 3319 1090 3332 1082 3339 1084 3329 1094 3325 1092 3327 1097 3331 1115 3329 1119 3331 1132 3330 1138 3325 1145 3303 1158 3291 1169 3280 1173 3278 1171 3274 1172 3264 1185 3267 1193 3273 1200 3288 1201 3290 1211 3294 1212 3294 1221 3295 1223 3305 1226 3295 1229 3294 1228 3294 1225 3290 1224 3276 1235 3267 1240 3264 1248 3268 1262 3265 1276 3274 1278 3284 1289 3296 1291 3302 1297 3304 1305 3303 1310 3300 1311 3303 1327 3301 1329 3303 1330 3298 1335 3296 1330 3294 1328 3279 1329 3280 1336 3278 1345 3265 1354 3255 1357 3252 1363 3248 1362 3242 1365 3239 1383 3234 1388 3228 1391 3220 1388 3193 1373 3181 1370 3180 1363 3166 1353 3159 1344 3154 1342 3151 1328 3158 1325 3161 1310 3158 1307 3157 1301 3149 1295 3155 1285 3155 1282 3152 1282 3146 1286 3135 1284 3133 1286 3129 1297 3120 1298 3114 1306 3108 1305 3103 1306 3082 1322 3080 1320 3080 1315 3072 1311 3069 1318 3067 1328 3057 1327 3036 1316 3030 1310 3026 1287 3007 1275 3003 1266 3000 1257 3000 1251 2992 1248 2973 1234 2941 1232 2928 1228 2924 1232 2913 1226 2906 1219 2890 1189 2901 1186 2918 1193 2922 1191 2925 1182 2926 1171 2918 1162 2918 1156 2913 1155 2907 1156 2895 1162 2886 1146 2893 1130 2891 1123 2907 1118 2915 1105 2911 1105 2899 1113 2901 1109 2879 1113 2872 1112 2860 1119 2855 1118 2849 1113 2845 1106 2845 1099 2853 1093 2863 1092 2863 1090 2854 1087 2851 1090 2850 1087 2850 1084 2854 1078 2858 1080 2874 1076 2900 1075 2923 1060 2925 1048 2920 1041 2904 1026 2899 1018 2889 1021 2887 1018 2894 1014 2887 998 2885 994 2862 979 2863 972 2854 955 2853 947 2856 931 2870 933 2888 928 2904 931ZM2915 1043 2914 1047 2905 1057 2901 1059 2892 1060 2888 1059 2886 1055 2889 1053 2886 1049 2892 1044 2899 1041 2907 1041 2915 1043ZM3373 1076 3349 1072 3345 1074 3347 1076 3334 1075 3332 1073 3331 1065 3324 1063 3319 1066 3317 1062 3314 1064 3313 1059 3319 1047 3326 1041 3336 1039 3352 1046 3357 1050 3373 1076ZM2802 1008 2806 1010 2797 1014 2792 1011 2784 1000 2790 990 2798 986 2798 987 2792 992 2802 1008ZM2835 974 2840 976 2843 981 2838 994 2832 994 2827 992 2822 994 2805 986 2808 979 2813 975 2818 974 2835 974ZM2797 926 2803 932 2813 934 2855 932 2850 935 2826 934 2815 940 2801 940 2798 937 2795 936 2788 940 2785 951 2785 972 2783 977 2782 965 2784 933 2786 926 2800 890 2809 880 2818 885 2806 885 2805 887 2810 887 2812 891 2810 895 2802 899 2798 904 2796 910 2798 916 2797 926ZM2864 1032 2863 1043 2858 1049 2853 1052 2848 1052 2844 1046 2845 1041 2849 1039 2864 1032ZM2709 1146 2708 1145 2704 1142 2708 1143 2709 1146ZM2714 1141 2715 1143 2712 1144 2711 1142 2714 1141ZM4103 2701 4118 2702 4121 2710 4119 2719 4138 2715 4142 2711 4144 2704 4145 2704 4148 2707 4161 2709 4179 2717 4193 2727 4209 2734 4224 2742 4233 2744 4243 2739 4251 2738 4254 2744 4264 2747 4262 2750 4267 2750 4268 2751 4268 2754 4273 2755 4273 2758 4293 2773 4303 2777 4321 2776 4348 2780 4353 2779 4356 2782 4361 2779 4371 2762 4375 2759 4382 2760 4388 2758 4412 2767 4415 2778 4418 2780 4428 2780 4442 2787 4456 2784 4461 2791 4464 2811 4470 2819 4472 2833 4471 2838 4464 2844 4462 2851 4455 2863 4451 2890 4451 2892 4457 2893 4462 2898 4463 2901 4461 2905 4465 2913 4472 2918 4472 2924 4475 2935 4478 2952 4483 2957 4490 2961 4493 2966 4488 2970 4480 2968 4478 2971 4478 2982 4474 2986 4462 2978 4458 2979 4437 2991 4428 2993 4424 2997 4419 3009 4406 3020 4398 3024 4384 3019 4378 3020 4372 3022 4359 3033 4357 3038 4356 3050 4354 3056 4350 3061 4343 3062 4343 3080 4347 3089 4360 3107 4349 3128 4348 3135 4350 3143 4350 3150 4339 3161 4331 3166 4315 3167 4308 3161 4304 3148 4302 3145 4294 3148 4286 3143 4270 3140 4265 3128 4260 3124 4253 3123 4254 3113 4251 3107 4247 3106 4240 3110 4236 3109 4233 3093 4231 3089 4219 3087 4210 3077 4196 3076 4173 3062 4162 3053 4146 3055 4136 3054 4126 3067 4102 3075 4090 3075 4073 3083 4069 3083 4060 3075 4040 3075 4033 3069 4036 3062 4037 3051 4039 3040 4043 3035 4043 3029 4042 3027 4031 3019 4015 3012 3983 2987 3980 2983 3983 2979 3987 2970 3990 2966 3988 2953 3992 2933 3998 2927 4010 2928 4016 2933 4021 2941 4028 2945 4056 2938 4065 2929 4068 2927 4080 2927 4085 2932 4087 2900 4084 2885 4080 2879 4079 2870 4074 2868 4069 2859 4069 2850 4075 2850 4075 2845 4071 2840 4035 2828 4031 2824 4033 2815 4034 2798 4038 2792 4048 2783 4053 2767 4056 2766 4066 2767 4076 2772 4080 2771 4082 2766 4079 2759 4085 2734 4085 2708 4087 2702 4087 2698 4092 2697 4103 2701ZM4381 2913 4373 2902 4367 2901 4365 2905 4355 2909 4337 2923 4332 2924 4327 2921 4323 2928 4323 2931 4327 2939 4326 2948 4329 2954 4332 2955 4354 2955 4362 2959 4366 2959 4372 2953 4375 2952 4384 2952 4398 2954 4392 2941 4395 2925 4392 2922 4391 2916 4386 2909 4382 2910 4381 2913ZM4031 2824 4035 2828 4071 2840 4075 2845 4075 2850 4069 2850 4069 2859 4074 2868 4079 2870 4080 2879 4084 2885 4087 2900 4085 2932 4080 2927 4068 2927 4065 2929 4056 2938 4028 2945 4021 2941 4016 2933 4010 2928 3998 2927 3992 2931 3988 2953 3990 2966 3987 2970 3983 2979 3980 2983 3983 2987 4015 3012 4031 3019 4040 3025 4043 3029 4043 3035 4039 3040 4037 3051 4036 3062 4033 3069 4021 3080 3992 3091 3987 3099 3978 3102 3964 3112 3960 3114 3950 3113 3933 3102 3908 3112 3905 3101 3896 3090 3887 3092 3874 3088 3866 3084 3862 3084 3841 3095 3836 3101 3834 3118 3836 3124 3844 3136 3845 3145 3844 3150 3837 3156 3833 3158 3815 3154 3804 3147 3797 3139 3796 3135 3796 3127 3801 3116 3797 3108 3804 3085 3802 3079 3793 3077 3788 3072 3790 3069 3801 3068 3803 3065 3799 3061 3764 3052 3761 3050 3758 3045 3755 3030 3756 3012 3759 3009 3770 3010 3772 3006 3771 3004 3761 2997 3748 3003 3729 3004 3720 3001 3709 2991 3704 2990 3692 2992 3690 2994 3688 2999 3672 3005 3669 2995 3655 2981 3651 2970 3652 2964 3656 2963 3659 2957 3667 2952 3675 2941 3689 2937 3708 2921 3728 2913 3755 2908 3762 2904 3781 2887 3784 2882 3787 2871 3787 2856 3791 2845 3788 2832 3790 2828 3803 2825 3824 2830 3830 2835 3833 2839 3841 2843 3845 2832 3853 2829 3858 2816 3859 2807 3858 2797 3858 2794 3861 2791 3855 2785 3861 2770 3869 2772 3893 2788 3903 2802 3898 2808 3900 2814 3905 2820 3911 2822 3939 2826 3960 2832 3976 2824 3979 2821 3983 2809 3986 2807 3991 2813 4001 2817 4012 2814 4015 2820 4020 2819 4025 2827 4028 2827 4031 2824ZM4498 3009 4500 3013 4498 3018 4496 3020 4498 3023 4496 3032 4491 3038 4482 3041 4482 3044 4489 3049 4492 3056 4489 3060 4491 3081 4492 3084 4496 3087 4462 3095 4455 3094 4452 3086 4446 3095 4442 3097 4429 3094 4426 3092 4423 3083 4421 3081 4405 3075 4397 3074 4390 3077 4389 3080 4389 3084 4386 3088 4375 3095 4372 3093 4366 3102 4380 3108 4386 3107 4398 3113 4405 3111 4409 3113 4413 3118 4414 3124 4413 3130 4419 3135 4421 3139 4420 3143 4418 3147 4410 3152 4411 3164 4401 3172 4380 3182 4375 3176 4373 3177 4371 3181 4371 3192 4369 3196 4372 3199 4378 3212 4379 3217 4377 3221 4368 3227 4369 3232 4366 3239 4367 3244 4372 3247 4371 3256 4373 3258 4380 3255 4383 3255 4386 3259 4380 3268 4376 3271 4375 3275 4376 3279 4383 3282 4382 3285 4369 3293 4377 3294 4380 3297 4381 3300 4367 3303 4362 3299 4340 3299 4337 3307 4332 3310 4330 3318 4320 3324 4308 3340 4292 3349 4291 3344 4287 3339 4289 3326 4306 3304 4312 3296 4313 3290 4304 3275 4303 3268 4305 3259 4305 3250 4300 3229 4296 3204 4290 3186 4296 3177 4298 3177 4300 3182 4315 3167 4326 3167 4336 3164 4350 3150 4350 3143 4348 3135 4349 3128 4360 3107 4347 3089 4343 3080 4343 3062 4350 3061 4354 3056 4356 3050 4357 3038 4359 3033 4372 3022 4378 3020 4384 3019 4398 3024 4406 3020 4419 3009 4424 2997 4428 2993 4437 2991 4458 2979 4462 2978 4474 2986 4478 2982 4478 2971 4482 2967 4488 2970 4493 2966 4497 2971 4495 2973 4493 2982 4496 2984 4495 2989 4506 2994 4510 2998 4498 3009ZM3207 3434 3208 3419 3207 3413 3203 3409 3194 3408 3191 3404 3189 3398 3194 3390 3195 3379 3201 3373 3199 3360 3204 3353 3206 3341 3212 3346 3220 3347 3243 3341 3261 3351 3263 3354 3257 3361 3258 3364 3264 3363 3272 3367 3280 3366 3287 3371 3299 3368 3312 3369 3319 3358 3322 3356 3323 3350 3330 3326 3346 3311 3373 3304 3386 3309 3392 3309 3400 3300 3404 3298 3414 3303 3428 3300 3445 3302 3455 3309 3464 3304 3472 3302 3487 3292 3496 3289 3510 3288 3530 3277 3542 3274 3547 3276 3547 3284 3543 3290 3531 3297 3529 3302 3535 3322 3535 3324 3532 3327 3541 3330 3545 3336 3556 3337 3559 3340 3561 3346 3559 3358 3559 3363 3574 3370 3579 3387 3586 3393 3599 3397 3585 3408 3583 3414 3573 3412 3566 3416 3556 3417 3548 3422 3541 3409 3536 3408 3526 3400 3524 3400 3521 3416 3515 3429 3511 3438 3478 3446 3474 3449 3473 3443 3470 3441 3464 3447 3452 3446 3445 3448 3441 3452 3437 3458 3428 3484 3425 3490 3417 3494 3405 3492 3401 3500 3392 3503 3390 3505 3388 3516 3384 3519 3376 3512 3368 3522 3359 3531 3355 3533 3349 3532 3346 3529 3342 3520 3343 3515 3351 3498 3354 3459 3352 3449 3350 3448 3343 3453 3338 3453 3335 3452 3329 3443 3323 3445 3325 3463 3322 3466 3312 3456 3281 3471 3273 3466 3266 3455 3263 3455 3245 3465 3239 3464 3223 3453 3214 3452 3209 3444 3205 3436 3207 3434ZM3089 3299 3090 3295 3053 3283 3036 3283 3041 3276 3042 3268 3041 3260 3036 3254 3030 3250 3032 3241 3028 3231 3029 3227 3024 3221 3037 3202 3040 3192 3047 3182 3049 3177 3049 3164 3044 3159 3036 3156 3031 3147 3029 3140 3042 3143 3054 3143 3060 3141 3069 3125 3075 3123 3078 3125 3080 3127 3081 3137 3085 3140 3090 3138 3102 3140 3107 3138 3107 3143 3112 3148 3114 3156 3116 3157 3122 3154 3133 3172 3132 3175 3128 3179 3130 3181 3132 3190 3133 3192 3139 3190 3143 3191 3146 3188 3155 3186 3158 3188 3158 3194 3154 3205 3155 3211 3150 3213 3148 3218 3151 3218 3155 3227 3157 3240 3157 3252 3144 3277 3142 3293 3142 3310 3133 3325 3142 3346 3131 3343 3119 3333 3098 3326 3093 3322 3090 3315 3092 3300 3089 3299ZM3142 3346 3133 3325 3142 3310 3142 3293 3144 3277 3157 3252 3157 3240 3155 3227 3151 3218 3164 3217 3177 3209 3184 3201 3190 3190 3198 3186 3201 3181 3205 3168 3205 3158 3202 3154 3199 3152 3201 3137 3198 3128 3201 3127 3206 3126 3207 3129 3205 3134 3206 3136 3211 3140 3222 3141 3231 3131 3236 3131 3262 3141 3266 3146 3285 3141 3291 3146 3283 3152 3285 3154 3295 3159 3304 3170 3305 3174 3303 3177 3305 3181 3308 3183 3329 3183 3345 3173 3350 3171 3354 3173 3354 3181 3358 3182 3363 3180 3372 3169 3387 3167 3389 3164 3388 3161 3383 3159 3393 3148 3397 3147 3406 3149 3420 3146 3423 3142 3427 3129 3433 3123 3472 3127 3474 3127 3476 3122 3478 3120 3495 3117 3541 3118 3546 3111 3547 3106 3547 3098 3542 3092 3541 3088 3554 3080 3551 3091 3554 3096 3564 3093 3575 3095 3586 3092 3590 3093 3594 3103 3601 3110 3608 3111 3617 3107 3622 3117 3634 3127 3634 3135 3639 3150 3624 3178 3618 3182 3605 3184 3600 3194 3596 3200 3584 3204 3568 3200 3562 3205 3540 3213 3531 3213 3526 3216 3526 3222 3523 3234 3523 3244 3524 3250 3530 3256 3532 3261 3533 3276 3510 3288 3496 3289 3487 3292 3472 3302 3464 3304 3455 3309 3445 3302 3428 3300 3414 3303 3404 3298 3400 3300 3392 3309 3386 3309 3373 3304 3346 3311 3330 3326 3323 3350 3322 3356 3319 3358 3312 3369 3299 3368 3287 3371 3280 3366 3272 3367 3264 3363 3258 3364 3257 3361 3263 3354 3261 3351 3243 3341 3220 3347 3212 3346 3206 3341 3205 3334 3208 3324 3207 3319 3190 3301 3183 3305 3178 3311 3175 3318 3175 3323 3163 3323 3160 3328 3159 3337 3157 3340 3142 3346ZM3604 3398 3586 3393 3579 3387 3574 3370 3559 3363 3559 3358 3561 3346 3559 3340 3556 3337 3545 3336 3541 3330 3532 3327 3535 3324 3535 3322 3529 3302 3531 3297 3543 3290 3547 3284 3547 3280 3569 3269 3581 3257 3584 3255 3605 3253 3620 3257 3631 3266 3631 3272 3635 3277 3652 3283 3654 3285 3650 3297 3651 3304 3656 3313 3664 3321 3668 3337 3679 3350 3692 3370 3691 3373 3689 3373 3680 3366 3648 3375 3645 3388 3638 3404 3628 3403 3614 3404 3604 3398ZM2548 1544 2564 1520 2569 1510 2570 1501 2571 1490 2569 1468 2566 1459 2571 1445 2571 1426 2575 1423 2578 1418 2579 1414 2578 1411 2582 1404 2590 1403 2604 1409 2600 1403 2592 1400 2548 1399 2540 1395 2537 1387 2537 1365 2543 1346 2544 1343 2556 1345 2560 1339 2560 1335 2558 1333 2550 1328 2550 1324 2553 1321 2577 1300 2592 1295 2622 1291 2626 1295 2631 1296 2660 1291 2718 1283 2734 1288 2733 1298 2738 1309 2746 1319 2753 1323 2751 1328 2758 1331 2760 1334 2760 1339 2758 1342 2750 1347 2739 1349 2744 1363 2747 1366 2752 1364 2757 1365 2764 1371 2768 1377 2774 1378 2778 1376 2785 1368 2789 1358 2790 1347 2784 1341 2773 1342 2776 1323 2780 1316 2792 1315 2796 1316 2803 1327 2811 1331 2828 1334 2835 1337 2835 1339 2826 1348 2823 1354 2822 1363 2822 1380 2823 1387 2826 1393 2827 1385 2825 1358 2828 1351 2836 1344 2839 1349 2845 1353 2852 1345 2853 1340 2849 1324 2851 1319 2837 1318 2828 1315 2823 1300 2822 1290 2831 1269 2839 1243 2846 1236 2855 1232 2861 1233 2873 1244 2880 1247 2895 1251 2918 1247 2926 1248 2929 1244 2945 1240 2960 1241 2964 1238 2966 1240 2976 1240 2982 1247 3001 1277 3017 1293 3020 1302 3033 1320 3040 1324 3047 1326 3058 1333 3071 1336 3072 1348 3077 1354 3082 1363 3090 1370 3097 1365 3099 1368 3100 1375 3107 1373 3113 1376 3123 1372 3124 1368 3134 1365 3139 1370 3143 1371 3147 1376 3154 1379 3164 1378 3169 1372 3173 1370 3186 1370 3220 1388 3228 1391 3234 1388 3249 1388 3256 1389 3260 1394 3261 1407 3268 1410 3281 1422 3299 1431 3330 1457 3340 1448 3343 1448 3350 1458 3356 1454 3362 1459 3369 1470 3379 1480 3387 1480 3398 1475 3402 1476 3408 1482 3425 1487 3422 1497 3413 1498 3411 1500 3409 1509 3410 1517 3404 1518 3392 1528 3362 1537 3354 1531 3344 1529 3333 1530 3322 1526 3315 1526 3312 1528 3310 1535 3301 1542 3290 1546 3272 1546 3265 1549 3265 1564 3268 1571 3272 1576 3273 1583 3280 1587 3290 1605 3298 1616 3304 1613 3308 1615 3307 1618 3302 1623 3302 1631 3303 1636 3313 1651 3303 1652 3300 1661 3314 1679 3320 1682 3326 1688 3325 1694 3316 1695 3312 1698 3313 1701 3317 1704 3319 1708 3315 1714 3321 1721 3324 1722 3325 1727 3327 1725 3329 1731 3327 1734 3319 1737 3316 1742 3317 1747 3323 1749 3323 1754 3322 1758 3315 1764 3302 1770 3302 1772 3306 1775 3306 1779 3305 1782 3246 1787 3244 1787 3244 1791 3238 1797 3228 1798 3232 1807 3240 1813 3243 1813 3238 1817 3237 1823 3241 1827 3242 1835 3235 1843 3231 1846 3230 1858 3231 1867 3238 1872 3243 1884 3247 1888 3248 1899 3253 1909 3244 1914 3240 1918 3240 1920 3245 1927 3244 1931 3238 1928 3226 1933 3218 1933 3201 1923 3190 1924 3191 1930 3187 1939 3177 1947 3174 1953 3164 1958 3154 1957 3151 1965 3146 1968 3147 1970 3134 1971 3131 1974 3125 1970 3107 1985 3099 1979 3099 1975 3097 1974 3091 1977 3093 1985 3090 1988 3088 1987 3085 1981 3078 1977 3079 1981 3077 1983 3061 1991 3063 1995 3069 2001 3074 1997 3075 1998 3072 2006 3063 2013 3061 2013 3053 2004 3033 1997 3027 1990 3034 1992 3032 1986 3035 1981 3046 1979 3047 1966 3045 1962 3047 1959 3043 1955 3038 1945 3042 1943 3043 1934 3048 1935 3046 1930 3047 1928 3053 1932 3056 1928 3052 1925 3050 1918 3045 1915 3043 1911 3037 1912 3030 1908 3025 1911 3020 1911 3017 1904 3013 1903 3010 1907 3008 1905 2999 1908 2996 1908 2995 1906 2996 1900 2999 1897 2999 1880 3002 1874 3007 1870 3011 1861 3011 1854 3013 1851 3008 1848 3012 1840 2985 1843 2988 1832 2986 1825 2981 1823 2972 1823 2976 1819 2978 1808 2970 1805 2967 1806 2965 1809 2956 1804 2961 1795 2957 1783 2959 1776 2957 1772 2950 1768 2950 1761 2935 1759 2922 1760 2924 1753 2920 1743 2931 1742 2930 1734 2937 1728 2920 1722 2919 1720 2922 1703 2924 1698 2932 1698 2937 1695 2948 1677 2944 1665 2948 1661 2948 1657 2938 1651 2928 1656 2922 1661 2915 1677 2889 1683 2866 1680 2865 1656 2859 1647 2853 1643 2838 1648 2824 1648 2818 1653 2815 1664 2810 1666 2799 1668 2786 1665 2790 1677 2793 1680 2805 1686 2811 1690 2814 1694 2817 1709 2817 1736 2818 1739 2825 1743 2824 1747 2820 1751 2811 1758 2806 1766 2780 1760 2763 1775 2749 1780 2742 1778 2735 1779 2722 1788 2711 1783 2707 1773 2713 1767 2726 1763 2731 1749 2726 1745 2717 1746 2715 1742 2710 1741 2708 1739 2713 1731 2711 1725 2717 1718 2714 1709 2722 1706 2709 1687 2693 1691 2689 1687 2671 1678 2670 1676 2668 1664 2665 1661 2650 1658 2646 1669 2650 1675 2648 1677 2645 1685 2642 1688 2633 1689 2614 1706 2605 1709 2591 1718 2557 1721 2543 1729 2538 1728 2535 1720 2535 1715 2541 1701 2542 1690 2540 1683 2528 1665 2523 1669 2513 1670 2482 1664 2477 1662 2473 1657 2471 1642 2469 1637 2483 1632 2475 1625 2476 1617 2475 1614 2482 1610 2488 1608 2507 1607 2517 1610 2527 1609 2536 1612 2540 1606 2543 1563 2545 1553 2548 1544ZM2837 1436 2831 1433 2824 1433 2828 1440 2840 1446 2848 1447 2851 1452 2852 1461 2864 1475 2865 1485 2878 1484 2892 1490 2896 1489 2896 1486 2906 1493 2917 1484 2918 1475 2921 1472 2914 1463 2918 1459 2910 1451 2908 1452 2906 1458 2904 1459 2895 1455 2888 1450 2879 1449 2874 1446 2873 1443 2862 1443 2843 1435 2837 1436ZM2494 1319 2479 1323 2479 1325 2483 1326 2485 1331 2479 1327 2473 1329 2470 1327 2467 1320 2484 1314 2491 1314 2494 1319ZM2515 1295 2542 1292 2549 1294 2508 1298 2515 1295ZM2568 1283 2578 1281 2600 1282 2600 1283 2590 1287 2567 1290 2559 1288 2568 1283ZM2604 1282 2611 1279 2618 1282 2615 1284 2604 1282ZM2754 1280 2757 1278 2766 1282 2761 1282 2757 1286 2753 1284 2751 1286 2754 1280ZM2651 1271 2655 1275 2633 1276 2632 1282 2627 1282 2625 1280 2624 1276 2625 1273 2628 1272 2651 1271ZM2667 1266 2675 1264 2691 1265 2691 1267 2679 1272 2673 1272 2668 1269 2665 1273 2662 1271 2667 1266ZM2699 1265 2700 1263 2708 1261 2719 1265 2703 1263 2703 1267 2699 1265ZM2500 1766 2510 1752 2523 1745 2529 1736 2538 1731 2538 1728 2543 1729 2557 1721 2591 1718 2605 1709 2614 1706 2633 1689 2642 1688 2645 1685 2648 1677 2650 1675 2646 1669 2649 1660 2652 1657 2666 1662 2670 1677 2689 1687 2692 1690 2694 1691 2709 1687 2722 1705 2722 1707 2714 1709 2717 1718 2711 1725 2713 1731 2708 1739 2710 1741 2715 1742 2717 1746 2726 1745 2731 1749 2726 1763 2713 1767 2707 1773 2711 1783 2723 1788 2735 1779 2742 1778 2749 1780 2763 1775 2780 1760 2806 1766 2811 1758 2820 1751 2824 1747 2825 1743 2818 1739 2817 1736 2817 1709 2814 1694 2811 1690 2805 1686 2793 1680 2790 1677 2786 1665 2799 1668 2810 1666 2815 1664 2818 1653 2824 1648 2838 1648 2853 1643 2859 1647 2865 1656 2866 1680 2889 1683 2915 1677 2922 1661 2928 1656 2940 1651 2949 1658 2947 1662 2944 1665 2948 1677 2937 1695 2932 1698 2924 1698 2922 1703 2919 1720 2920 1722 2937 1728 2930 1734 2931 1742 2920 1743 2924 1753 2922 1760 2935 1759 2950 1761 2950 1768 2957 1772 2959 1776 2957 1783 2961 1795 2956 1804 2965 1809 2967 1806 2970 1805 2978 1808 2976 1819 2972 1823 2981 1823 2986 1825 2988 1832 2985 1843 3012 1840 3008 1848 3013 1851 3011 1854 3011 1861 3007 1870 3002 1874 2999 1880 2999 1897 2995 1903 2996 1908 3008 1905 3004 1912 2987 1918 2992 1922 2988 1934 2980 1945 2966 1954 2964 1963 2960 1963 2952 1969 2944 1967 2939 1963 2939 1958 2938 1953 2926 1947 2914 1951 2903 1957 2903 1960 2906 1965 2906 1974 2913 1976 2910 1983 2902 1983 2894 1988 2885 1985 2869 1988 2860 1991 2855 1997 2843 2011 2840 2019 2843 2023 2845 2027 2848 2028 2852 2024 2868 2019 2868 2023 2870 2025 2874 2047 2863 2061 2865 2068 2856 2074 2850 2072 2830 2072 2829 2075 2832 2081 2832 2085 2834 2094 2827 2106 2823 2108 2819 2117 2819 2125 2811 2127 2805 2133 2805 2137 2799 2142 2790 2141 2787 2136 2783 2136 2766 2152 2764 2157 2754 2166 2756 2171 2762 2177 2760 2188 2756 2190 2754 2195 2746 2191 2739 2193 2734 2182 2724 2168 2725 2159 2722 2149 2716 2150 2705 2140 2698 2136 2700 2123 2686 2121 2680 2127 2680 2130 2681 2139 2683 2144 2682 2149 2677 2148 2664 2157 2669 2162 2668 2167 2665 2166 2662 2171 2653 2174 2650 2180 2644 2180 2637 2184 2620 2188 2608 2189 2607 2190 2608 2199 2606 2207 2599 2211 2588 2214 2577 2214 2575 2210 2572 2209 2569 2214 2563 2220 2556 2219 2553 2223 2551 2224 2545 2222 2533 2230 2521 2234 2516 2241 2510 2243 2511 2257 2508 2261 2502 2260 2498 2254 2486 2259 2486 2264 2485 2269 2490 2273 2490 2282 2494 2289 2493 2293 2478 2298 2475 2297 2469 2291 2460 2295 2458 2294 2459 2290 2452 2287 2441 2289 2427 2298 2425 2292 2415 2285 2414 2288 2421 2300 2416 2303 2411 2303 2404 2290 2406 2270 2403 2266 2401 2260 2404 2256 2388 2252 2378 2254 2374 2248 2375 2245 2371 2245 2373 2241 2369 2237 2373 2231 2383 2224 2387 2217 2387 2216 2373 2215 2369 2213 2367 2209 2369 2207 2354 2186 2340 2187 2340 2179 2337 2177 2337 2171 2333 2165 2332 2162 2335 2162 2338 2160 2339 2156 2338 2151 2340 2148 2347 2147 2349 2144 2350 2139 2349 2133 2350 2128 2338 2121 2337 2114 2339 2108 2332 2109 2324 2107 2314 2110 2313 2103 2310 2094 2309 2087 2315 2084 2322 2091 2326 2091 2335 2078 2353 2064 2364 2058 2367 2054 2363 2051 2369 2046 2364 2045 2354 2051 2350 2049 2348 2043 2349 2036 2351 2031 2367 2005 2376 1997 2379 1984 2376 1980 2378 1962 2376 1947 2355 1921 2354 1918 2357 1907 2344 1901 2340 1896 2342 1887 2340 1885 2334 1881 2326 1880 2326 1877 2331 1873 2331 1867 2328 1861 2324 1858 2325 1855 2328 1853 2336 1852 2346 1846 2354 1844 2368 1847 2356 1834 2363 1831 2382 1841 2390 1840 2394 1846 2405 1849 2405 1854 2413 1852 2413 1849 2412 1842 2428 1845 2441 1837 2460 1831 2478 1830 2483 1828 2492 1815 2496 1812 2496 1806 2490 1800 2470 1790 2469 1785 2470 1782 2477 1780 2484 1769 2500 1766ZM3547 3276 3542 3274 3533 3276 3532 3261 3530 3256 3524 3250 3523 3244 3523 3234 3526 3222 3526 3216 3531 3213 3540 3213 3562 3205 3568 3200 3574 3200 3581 3204 3590 3203 3599 3197 3605 3184 3618 3182 3624 3178 3639 3150 3634 3135 3634 3127 3622 3117 3617 3107 3624 3101 3634 3097 3655 3100 3653 3105 3665 3116 3660 3119 3658 3126 3659 3134 3664 3138 3668 3139 3679 3150 3691 3159 3696 3157 3702 3160 3709 3152 3707 3138 3710 3131 3709 3125 3713 3121 3716 3113 3716 3102 3711 3091 3706 3086 3695 3088 3684 3086 3681 3083 3686 3075 3688 3067 3700 3046 3695 3038 3688 3023 3675 3011 3672 3005 3685 3001 3688 2999 3690 2994 3696 2991 3709 2991 3720 3001 3729 3004 3748 3003 3761 2997 3772 3006 3770 3010 3759 3009 3756 3012 3755 3030 3758 3045 3761 3050 3764 3052 3799 3061 3803 3065 3801 3068 3790 3069 3788 3072 3793 3077 3802 3079 3804 3085 3797 3108 3801 3116 3796 3127 3796 3135 3797 3139 3804 3147 3815 3154 3812 3166 3820 3197 3825 3208 3834 3217 3837 3218 3857 3209 3860 3211 3867 3225 3871 3236 3885 3252 3884 3255 3873 3268 3873 3278 3870 3287 3862 3304 3854 3314 3849 3306 3832 3292 3820 3287 3788 3281 3762 3274 3755 3275 3746 3284 3736 3289 3728 3290 3708 3291 3685 3277 3658 3270 3638 3259 3636 3260 3634 3264 3631 3266 3620 3257 3605 3253 3584 3255 3581 3257 3569 3269 3547 3280 3547 3276ZM3604 3398 3614 3404 3628 3403 3637 3404 3645 3409 3653 3408 3655 3438 3655 3440 3640 3443 3633 3449 3632 3453 3638 3457 3638 3462 3623 3461 3610 3465 3598 3493 3592 3500 3579 3508 3573 3518 3574 3523 3582 3531 3589 3532 3591 3536 3596 3538 3597 3546 3603 3552 3604 3556 3605 3565 3603 3569 3594 3575 3589 3585 3589 3587 3571 3575 3566 3578 3553 3593 3544 3599 3528 3599 3522 3609 3519 3611 3505 3610 3502 3611 3498 3617 3495 3633 3492 3635 3480 3635 3472 3630 3468 3636 3465 3635 3464 3632 3465 3624 3454 3618 3452 3610 3446 3605 3446 3591 3449 3584 3448 3574 3450 3570 3470 3568 3484 3562 3488 3559 3495 3548 3501 3543 3500 3540 3492 3533 3492 3524 3489 3522 3486 3518 3478 3518 3477 3508 3468 3494 3469 3490 3477 3486 3480 3472 3487 3464 3484 3459 3475 3455 3474 3449 3478 3446 3511 3438 3515 3429 3519 3420 3523 3404 3525 3400 3534 3407 3542 3410 3548 3422 3556 3417 3566 3416 3573 3412 3583 3414 3584 3409 3594 3400 3599 3397 3604 3398ZM3643 3408 3638 3404 3645 3388 3648 3375 3680 3366 3689 3373 3691 3373 3692 3370 3679 3350 3668 3337 3664 3321 3656 3313 3651 3304 3650 3297 3654 3285 3652 3283 3635 3277 3631 3272 3631 3266 3637 3259 3658 3270 3685 3277 3708 3291 3728 3290 3736 3289 3746 3284 3755 3275 3762 3274 3788 3281 3820 3287 3832 3292 3849 3306 3854 3314 3866 3323 3873 3322 3885 3312 3893 3308 3897 3299 3902 3295 3923 3284 3929 3283 3936 3283 3949 3291 3963 3296 3968 3300 3974 3301 3993 3293 4011 3293 4017 3295 4041 3293 4065 3288 4070 3292 4078 3302 4093 3327 4093 3336 4089 3347 4095 3372 4096 3382 4098 3389 4112 3406 4104 3405 4092 3409 4085 3420 4081 3414 4079 3414 4072 3418 4062 3420 4057 3430 4050 3448 4045 3451 4035 3452 4029 3462 4026 3462 4020 3468 4012 3470 4009 3474 4005 3485 4002 3486 3995 3474 3985 3476 3979 3473 3976 3468 3974 3468 3967 3469 3926 3468 3910 3456 3893 3455 3875 3446 3870 3445 3854 3448 3841 3444 3832 3444 3809 3436 3801 3436 3795 3431 3783 3432 3775 3430 3755 3435 3747 3434 3730 3425 3714 3421 3669 3417 3658 3409 3651 3407 3643 3408ZM3653 3408 3669 3417 3714 3421 3730 3425 3747 3434 3755 3435 3775 3430 3783 3432 3795 3431 3801 3436 3809 3436 3832 3444 3838 3444 3838 3449 3836 3452 3836 3460 3834 3464 3830 3466 3819 3467 3805 3484 3786 3494 3778 3510 3773 3513 3777 3527 3782 3538 3787 3537 3784 3531 3793 3533 3801 3536 3811 3545 3826 3546 3828 3551 3822 3562 3800 3580 3796 3587 3797 3588 3797 3592 3792 3598 3792 3603 3787 3610 3781 3625 3780 3633 3786 3666 3786 3674 3784 3683 3776 3681 3774 3677 3770 3678 3752 3673 3744 3666 3735 3669 3731 3675 3729 3674 3727 3669 3725 3668 3723 3673 3724 3675 3726 3677 3726 3679 3718 3682 3715 3686 3716 3691 3720 3693 3731 3689 3729 3693 3722 3699 3720 3704 3718 3700 3712 3684 3707 3677 3707 3672 3702 3665 3702 3652 3697 3647 3697 3639 3686 3626 3684 3619 3683 3611 3691 3553 3693 3546 3691 3539 3698 3523 3695 3501 3692 3499 3679 3500 3675 3495 3663 3493 3653 3498 3641 3500 3632 3498 3623 3491 3612 3491 3607 3481 3604 3479 3608 3467 3614 3463 3623 3461 3638 3462 3638 3457 3633 3453 3632 3451 3636 3445 3640 3443 3655 3439 3655 3428 3653 3408ZM3030 3140 2976 3105 2961 3103 2958 3099 2926 3096 2919 3101 2904 3104 2899 3103 2894 3099 2891 3096 2891 3094 2894 3093 2883 3084 2878 3084 2876 3090 2878 3091 2867 3092 2864 3083 2868 3076 2867 3073 2861 3072 2856 3064 2853 3063 2851 3065 2850 3071 2848 3073 2846 3071 2845 3062 2841 3060 2836 3060 2833 3061 2835 3066 2832 3068 2818 3071 2814 3077 2813 3083 2806 3088 2804 3092 2805 3097 2804 3100 2817 3108 2820 3108 2829 3103 2838 3101 2846 3103 2845 3110 2843 3107 2841 3108 2841 3120 2837 3123 2829 3113 2824 3114 2818 3118 2815 3125 2797 3126 2787 3122 2784 3115 2773 3113 2763 3115 2759 3119 2750 3124 2745 3130 2736 3132 2711 3132 2708 3124 2693 3121 2686 3131 2682 3133 2666 3137 2652 3131 2657 3131 2659 3129 2661 3121 2647 3125 2648 3118 2637 3100 2634 3097 2633 3088 2638 3080 2638 3076 2635 3065 2636 3061 2639 3051 2642 3048 2642 3036 2646 3028 2647 3018 2654 3009 2653 2999 2645 2984 2644 2972 2652 2946 2667 2924 2670 2907 2676 2902 2679 2898 2677 2878 2679 2867 2683 2859 2684 2851 2691 2844 2689 2836 2689 2825 2691 2815 2699 2802 2707 2797 2720 2784 2722 2773 2731 2771 2735 2763 2745 2758 2757 2729 2763 2717 2767 2713 2773 2710 2779 2703 2797 2667 2803 2630 2821 2611 2822 2607 2817 2605 2825 2587 2823 2577 2826 2571 2824 2567 2814 2564 2814 2562 2818 2560 2818 2558 2811 2540 2807 2533 2809 2526 2815 2524 2820 2524 2838 2542 2848 2536 2844 2517 2859 2513 2862 2519 2862 2524 2862 2528 2868 2537 2877 2543 2885 2543 2889 2549 2901 2548 2902 2552 2899 2557 2894 2555 2889 2560 2890 2569 2886 2573 2886 2578 2893 2581 2901 2572 2903 2566 2906 2569 2911 2566 2911 2561 2908 2556 2913 2549 2929 2550 2937 2544 2942 2544 2947 2548 2937 2528 2942 2531 2944 2527 2946 2529 2957 2526 2972 2527 2974 2526 2976 2520 2979 2517 2978 2512 2980 2510 2996 2505 3001 2508 3005 2505 3003 2501 3005 2487 3000 2485 2997 2490 2994 2490 2995 2485 2994 2484 2984 2480 2985 2475 2983 2470 2986 2466 2991 2464 3001 2465 3015 2461 3029 2466 3034 2465 3040 2469 3049 2465 3050 2468 3049 2470 3049 2481 3047 2483 3046 2491 3054 2494 3055 2488 3060 2484 3061 2489 3064 2494 3071 2486 3078 2484 3085 2493 3085 2505 3094 2517 3090 2524 3090 2530 3086 2536 3088 2537 3091 2536 3093 2532 3100 2526 3102 2528 3100 2531 3104 2535 3105 2555 3123 2555 3130 2547 3130 2544 3129 2542 3134 2537 3137 2539 3137 2544 3142 2547 3141 2552 3143 2558 3139 2567 3145 2570 3151 2585 3145 2585 3141 2589 3141 2600 3147 2605 3146 2610 3148 2619 3147 2620 3143 2618 3142 2620 3145 2625 3146 2631 3149 2636 3146 2639 3160 2653 3164 2652 3169 2656 3169 2662 3167 2667 3162 2669 3168 2673 3168 2676 3172 2680 3171 2685 3186 2690 3189 2697 3198 2705 3207 2718 3208 2726 3204 2728 3206 2730 3205 2745 3207 2751 3206 2756 3203 2760 3203 2768 3201 2773 3203 2777 3209 2780 3214 2790 3203 2800 3202 2797 3204 2790 3201 2788 3190 2801 3186 2793 3180 2793 3175 2789 3170 2795 3170 2799 3173 2806 3182 2813 3182 2815 3178 2819 3180 2826 3180 2831 3178 2838 3180 2840 3170 2842 3167 2845 3166 2848 3147 2860 3145 2859 3144 2855 3143 2854 3130 2859 3125 2865 3126 2869 3114 2886 3115 2889 3118 2889 3128 2909 3139 2956 3144 2972 3144 2983 3143 2990 3137 3006 3134 3010 3139 3020 3138 3031 3136 3037 3134 3040 3138 3042 3143 3055 3139 3059 3134 3060 3133 3063 3137 3069 3140 3071 3141 3087 3143 3093 3142 3097 3135 3096 3134 3103 3132 3105 3128 3096 3119 3097 3108 3102 3099 3101 3091 3098 3085 3100 3071 3114 3062 3119 3055 3117 3050 3121 3042 3123 3030 3140ZM4284 3351 4281 3354 4282 3357 4281 3377 4283 3384 4287 3387 4289 3392 4290 3399 4284 3392 4276 3391 4263 3384 4257 3383 4233 3389 4219 3387 4215 3385 4214 3396 4209 3398 4198 3398 4195 3401 4191 3411 4188 3415 4182 3416 4173 3409 4167 3406 4131 3408 4112 3406 4098 3389 4096 3382 4095 3372 4089 3347 4093 3336 4093 3327 4078 3302 4070 3292 4065 3288 4041 3293 4017 3295 4011 3293 3993 3293 3974 3301 3968 3300 3963 3296 3949 3291 3936 3283 3929 3283 3923 3284 3902 3295 3897 3299 3893 3308 3885 3312 3873 3322 3866 3323 3854 3314 3862 3304 3870 3287 3873 3278 3873 3268 3884 3255 3885 3252 3871 3236 3867 3225 3860 3211 3857 3209 3837 3218 3831 3214 3825 3208 3820 3197 3814 3177 3812 3164 3815 3154 3833 3158 3837 3156 3844 3150 3845 3145 3844 3136 3836 3124 3834 3118 3836 3101 3841 3095 3862 3084 3866 3084 3874 3088 3887 3092 3896 3090 3905 3101 3908 3112 3933 3102 3950 3113 3960 3114 3964 3112 3978 3102 3987 3099 3992 3091 4021 3080 4033 3069 4040 3075 4060 3075 4069 3083 4073 3083 4090 3075 4102 3075 4126 3067 4136 3054 4146 3055 4162 3053 4173 3062 4196 3076 4210 3077 4219 3087 4231 3089 4233 3093 4236 3109 4240 3110 4247 3106 4251 3107 4254 3113 4253 3123 4260 3124 4265 3128 4270 3140 4286 3143 4294 3148 4303 3145 4308 3161 4315 3167 4300 3182 4298 3177 4296 3177 4290 3186 4296 3204 4300 3229 4305 3250 4305 3259 4303 3268 4304 3275 4313 3290 4312 3296 4306 3304 4289 3326 4287 3339 4291 3344 4292 3349 4284 3351ZM4004 1609 4022 1627 4017 1638 4015 1645 4019 1648 4020 1651 4012 1665 4002 1673 4003 1685 4012 1707 4011 1713 4015 1717 4032 1724 4035 1729 4035 1735 4032 1740 4034 1746 4030 1764 4032 1768 4045 1777 4040 1784 4038 1792 4033 1802 4032 1821 4031 1826 4024 1836 4013 1847 4010 1852 4011 1859 4020 1869 4023 1885 4037 1897 4039 1902 4041 1910 4042 1918 4036 1930 4034 1938 4026 1937 4008 1930 3996 1933 3970 1945 3963 1947 3949 1940 3940 1939 3928 1942 3917 1948 3910 1958 3905 1972 3891 1992 3889 1993 3885 1992 3851 1996 3806 1991 3791 1978 3782 1974 3751 1984 3748 1980 3745 1979 3738 1984 3736 1978 3740 1970 3741 1963 3739 1957 3743 1953 3741 1943 3734 1936 3735 1930 3734 1928 3729 1924 3724 1924 3714 1915 3718 1908 3731 1898 3737 1891 3737 1887 3733 1878 3733 1865 3748 1843 3737 1842 3733 1847 3728 1843 3715 1844 3700 1836 3694 1829 3678 1827 3674 1819 3671 1817 3662 1816 3637 1802 3635 1802 3633 1805 3625 1810 3613 1807 3598 1794 3595 1797 3589 1797 3578 1788 3577 1783 3565 1767 3557 1761 3555 1756 3547 1747 3546 1741 3550 1730 3555 1724 3552 1720 3548 1716 3547 1708 3553 1695 3552 1690 3552 1684 3557 1672 3555 1667 3559 1663 3563 1655 3563 1648 3565 1645 3557 1646 3552 1639 3548 1637 3545 1644 3537 1645 3536 1640 3539 1635 3531 1634 3536 1626 3539 1609 3547 1608 3551 1598 3551 1593 3548 1589 3544 1579 3548 1574 3545 1566 3552 1560 3553 1557 3548 1541 3541 1538 3529 1540 3529 1536 3525 1533 3504 1535 3487 1529 3474 1522 3478 1513 3469 1512 3461 1501 3451 1505 3447 1505 3445 1496 3433 1493 3436 1489 3436 1486 3434 1485 3425 1487 3408 1482 3402 1476 3398 1475 3387 1480 3379 1480 3369 1470 3366 1465 3381 1465 3389 1468 3390 1460 3393 1459 3399 1459 3410 1464 3415 1464 3419 1461 3420 1456 3418 1447 3415 1441 3417 1438 3429 1429 3446 1425 3455 1430 3457 1435 3465 1432 3476 1432 3475 1428 3471 1425 3475 1423 3480 1425 3484 1419 3495 1415 3499 1417 3506 1411 3509 1410 3511 1401 3517 1398 3519 1393 3531 1390 3536 1394 3544 1389 3547 1390 3551 1397 3565 1401 3573 1405 3588 1416 3591 1419 3607 1418 3629 1423 3636 1429 3651 1433 3652 1440 3654 1442 3667 1441 3676 1444 3693 1441 3694 1443 3691 1448 3697 1451 3702 1450 3710 1442 3722 1433 3724 1428 3730 1423 3735 1423 3739 1429 3747 1430 3750 1419 3757 1414 3766 1414 3777 1419 3793 1409 3798 1404 3804 1390 3807 1381 3810 1379 3820 1377 3825 1373 3828 1367 3840 1357 3854 1357 3859 1355 3854 1342 3854 1337 3857 1337 3862 1344 3871 1348 3872 1354 3881 1372 3906 1372 3915 1374 3919 1369 3924 1368 3931 1371 3944 1372 3943 1385 3940 1392 3933 1402 3917 1412 3917 1418 3945 1422 3948 1420 3949 1416 3954 1414 3960 1407 3973 1400 3975 1416 3983 1424 3971 1443 3970 1447 3973 1460 3966 1480 3964 1485 3958 1491 3925 1512 3929 1531 3928 1537 3926 1541 3921 1545 3923 1549 3926 1552 3939 1555 3945 1562 3971 1579 3981 1594 3987 1598 3992 1605 4004 1609ZM3823 1653 3828 1641 3828 1638 3821 1636 3813 1631 3800 1617 3800 1607 3794 1601 3787 1608 3782 1605 3776 1612 3773 1613 3762 1611 3761 1609 3761 1603 3758 1603 3753 1610 3745 1612 3743 1619 3744 1624 3732 1621 3730 1624 3731 1627 3729 1643 3732 1650 3724 1658 3723 1663 3725 1668 3720 1675 3725 1679 3732 1681 3744 1675 3751 1679 3759 1675 3762 1680 3769 1678 3775 1684 3785 1686 3785 1678 3791 1675 3796 1680 3805 1679 3816 1683 3824 1685 3826 1687 3827 1697 3829 1697 3832 1692 3839 1688 3839 1681 3845 1674 3846 1668 3848 1665 3838 1659 3831 1653 3823 1653ZM3948 1290 3948 1303 3955 1321 3955 1341 3956 1347 3967 1367 3969 1382 3973 1400 3960 1407 3954 1414 3949 1416 3948 1420 3945 1422 3917 1418 3917 1412 3933 1402 3940 1392 3943 1385 3944 1372 3931 1371 3924 1368 3919 1369 3915 1374 3906 1372 3881 1372 3872 1354 3871 1348 3862 1344 3857 1337 3854 1337 3854 1342 3859 1355 3854 1357 3840 1357 3828 1367 3825 1373 3820 1377 3810 1379 3807 1381 3804 1390 3798 1404 3793 1409 3777 1419 3766 1414 3757 1414 3750 1419 3747 1430 3739 1429 3735 1423 3730 1423 3724 1428 3722 1433 3710 1442 3702 1450 3697 1451 3691 1448 3694 1443 3693 1441 3676 1444 3667 1441 3654 1442 3652 1440 3651 1433 3636 1429 3629 1423 3607 1418 3591 1419 3588 1416 3573 1405 3565 1401 3551 1397 3547 1390 3544 1389 3536 1394 3531 1390 3519 1393 3517 1398 3511 1401 3509 1410 3506 1411 3499 1417 3495 1415 3484 1419 3480 1425 3475 1423 3471 1425 3475 1428 3476 1432 3465 1432 3457 1435 3455 1430 3446 1425 3429 1429 3417 1438 3415 1441 3418 1447 3420 1456 3419 1461 3415 1464 3410 1464 3399 1459 3393 1459 3390 1460 3389 1468 3381 1465 3366 1465 3362 1459 3356 1454 3350 1458 3343 1448 3340 1448 3330 1457 3299 1431 3281 1422 3268 1410 3261 1407 3260 1394 3256 1389 3249 1388 3234 1388 3239 1381 3242 1365 3248 1362 3252 1363 3255 1357 3265 1354 3278 1345 3280 1336 3279 1329 3294 1328 3296 1330 3298 1335 3303 1330 3301 1329 3303 1327 3300 1311 3303 1310 3304 1305 3301 1296 3296 1291 3284 1289 3274 1278 3265 1275 3268 1262 3264 1248 3266 1240 3290 1224 3294 1225 3294 1228 3295 1229 3305 1226 3295 1223 3294 1221 3294 1212 3297 1212 3305 1204 3323 1197 3346 1195 3349 1197 3352 1203 3360 1206 3360 1216 3369 1218 3377 1212 3382 1218 3390 1218 3398 1227 3401 1228 3405 1214 3404 1209 3409 1205 3408 1199 3415 1193 3413 1189 3420 1191 3424 1188 3427 1180 3434 1175 3435 1171 3433 1170 3434 1167 3440 1157 3447 1153 3454 1152 3470 1155 3517 1146 3524 1142 3525 1166 3529 1171 3528 1167 3526 1156 3528 1153 3533 1150 3535 1146 3527 1148 3528 1145 3543 1127 3563 1117 3574 1109 3581 1097 3592 1081 3602 1066 3605 1058 3611 1054 3611 1055 3610 1055 3614 1061 3622 1064 3667 1064 3674 1068 3678 1065 3684 1067 3686 1070 3682 1074 3677 1075 3656 1073 3642 1070 3638 1074 3629 1073 3627 1074 3626 1078 3624 1076 3620 1078 3622 1082 3624 1082 3623 1084 3615 1083 3611 1085 3610 1088 3603 1083 3592 1084 3589 1092 3590 1097 3584 1094 3583 1097 3584 1100 3583 1104 3578 1107 3581 1117 3579 1119 3587 1125 3592 1126 3596 1123 3593 1123 3587 1119 3590 1113 3599 1107 3600 1100 3616 1092 3612 1090 3612 1088 3616 1087 3619 1088 3619 1086 3623 1089 3639 1082 3638 1078 3640 1077 3647 1076 3647 1078 3642 1081 3640 1088 3644 1080 3650 1087 3652 1084 3657 1086 3660 1082 3662 1087 3666 1093 3674 1093 3678 1090 3683 1080 3688 1076 3704 1069 3709 1070 3706 1072 3707 1079 3710 1082 3720 1088 3717 1094 3718 1099 3723 1107 3724 1116 3735 1117 3735 1119 3730 1121 3736 1121 3758 1130 3765 1142 3770 1146 3765 1150 3769 1150 3777 1147 3780 1148 3776 1154 3779 1155 3783 1154 3790 1167 3796 1173 3801 1173 3801 1171 3795 1164 3795 1162 3819 1158 3841 1148 3841 1151 3838 1152 3838 1154 3859 1169 3853 1186 3847 1189 3857 1200 3865 1204 3867 1210 3867 1213 3878 1217 3879 1220 3875 1226 3861 1237 3859 1240 3861 1244 3870 1248 3871 1251 3877 1257 3879 1257 3894 1268 3900 1269 3904 1273 3910 1273 3917 1277 3933 1278 3939 1277 3942 1271 3945 1272 3948 1275 3949 1279 3938 1288 3948 1290ZM3934 1227 3931 1228 3934 1232 3936 1237 3914 1239 3906 1236 3896 1244 3885 1247 3872 1247 3866 1245 3862 1240 3883 1230 3885 1222 3878 1209 3878 1201 3891 1203 3890 1205 3889 1218 3892 1213 3894 1212 3902 1212 3899 1216 3906 1218 3905 1214 3907 1206 3907 1198 3904 1193 3899 1195 3893 1183 3886 1180 3880 1183 3882 1189 3875 1197 3869 1199 3869 1195 3873 1189 3872 1185 3870 1185 3862 1189 3857 1195 3853 1193 3854 1187 3860 1177 3861 1170 3859 1165 3849 1154 3853 1148 3857 1147 3861 1148 3869 1164 3874 1169 3900 1182 3938 1218 3934 1227ZM3388 1199 3395 1193 3403 1191 3409 1193 3401 1212 3399 1212 3400 1204 3399 1201 3398 1201 3397 1203 3397 1207 3395 1210 3391 1210 3385 1205 3388 1199ZM3415 1177 3416 1175 3432 1166 3420 1178 3417 1183 3416 1183 3415 1177ZM3725 1024 3722 1041 3716 1047 3715 1059 3714 1059 3714 1048 3722 1021 3726 1018 3731 1019 3732 1020 3732 1024 3731 1023 3731 1027 3730 1027 3730 1021 3725 1024ZM3838 1082 3846 1095 3851 1097 3846 1101 3844 1105 3843 1116 3836 1115 3841 1114 3841 1112 3841 1109 3834 1112 3829 1111 3829 1109 3836 1106 3841 1100 3830 1101 3822 1105 3836 1097 3836 1094 3829 1094 3824 1098 3819 1094 3799 1097 3785 1107 3781 1114 3772 1117 3771 1125 3774 1123 3773 1121 3783 1120 3784 1130 3781 1132 3769 1129 3763 1125 3767 1115 3762 1119 3763 1121 3757 1121 3754 1123 3743 1117 3741 1115 3742 1111 3739 1110 3731 1113 3730 1111 3731 1109 3736 1109 3736 1107 3724 1099 3731 1087 3736 1085 3742 1088 3743 1086 3745 1088 3754 1084 3748 1082 3748 1079 3748 1074 3746 1074 3743 1071 3732 1072 3737 1064 3752 1059 3752 1057 3755 1055 3747 1052 3746 1049 3747 1047 3747 1045 3738 1048 3734 1044 3733 1038 3730 1037 3734 1035 3752 1034 3758 1038 3760 1044 3762 1040 3761 1035 3767 1028 3774 1024 3768 1035 3773 1037 3770 1043 3775 1042 3777 1040 3778 1037 3773 1035 3773 1033 3775 1031 3783 1043 3782 1047 3786 1052 3801 1054 3799 1051 3803 1045 3803 1043 3799 1033 3803 1031 3803 1029 3801 1029 3797 1033 3788 1033 3784 1028 3780 1026 3774 1016 3755 1032 3751 1031 3751 1027 3752 1022 3757 1014 3759 1007 3758 1006 3746 1010 3747 1004 3751 1000 3778 994 3783 993 3789 996 3789 998 3778 1005 3776 1009 3779 1019 3785 1024 3793 1027 3818 1023 3827 1024 3833 1030 3834 1038 3829 1045 3816 1054 3814 1058 3815 1063 3821 1076 3838 1082ZM2838 1336 2832 1323 2828 1315 2837 1318 2851 1319 2849 1324 2853 1340 2852 1345 2849 1349 2844 1353 2842 1350 2839 1349 2836 1344 2838 1336ZM2831 1433 2837 1436 2843 1435 2860 1443 2873 1443 2874 1446 2879 1449 2888 1450 2902 1458 2905 1458 2908 1452 2910 1451 2918 1459 2914 1463 2921 1472 2918 1475 2917 1484 2906 1493 2896 1486 2896 1489 2892 1490 2878 1484 2865 1485 2864 1475 2852 1461 2851 1452 2848 1447 2840 1446 2828 1440 2824 1433 2831 1433ZM3082 1338 3085 1337 3082 1333 3075 1329 3067 1328 3069 1318 3072 1311 3080 1315 3080 1320 3082 1322 3103 1306 3108 1305 3114 1306 3120 1298 3129 1297 3134 1284 3146 1286 3154 1282 3155 1282 3155 1285 3149 1295 3157 1301 3158 1307 3161 1310 3158 1325 3151 1328 3153 1341 3159 1344 3166 1353 3180 1363 3181 1370 3171 1371 3164 1378 3154 1379 3147 1376 3143 1371 3139 1370 3134 1365 3124 1368 3123 1372 3114 1375 3107 1373 3100 1375 3098 1366 3095 1366 3090 1370 3082 1363 3077 1354 3072 1348 3071 1336 3082 1338ZM3104 1988 3102 1993 3104 1998 3106 2001 3107 2009 3110 2010 3114 2014 3127 2017 3128 2019 3127 2023 3131 2027 3132 2033 3151 2038 3163 2046 3158 2055 3156 2065 3151 2057 3142 2059 3145 2064 3150 2065 3146 2076 3145 2082 3155 2087 3157 2090 3158 2094 3155 2101 3143 2102 3141 2100 3141 2097 3127 2098 3122 2101 3122 2105 3126 2112 3125 2118 3120 2119 3110 2117 3108 2119 3109 2123 3111 2121 3112 2128 3116 2124 3119 2124 3124 2127 3128 2135 3122 2142 3122 2150 3107 2155 3106 2161 3107 2167 3103 2168 3102 2171 3105 2175 3104 2180 3100 2189 3100 2192 3094 2200 3094 2207 3094 2210 3099 2209 3107 2212 3110 2208 3107 2204 3108 2201 3118 2197 3129 2200 3132 2206 3132 2213 3126 2218 3127 2229 3128 2234 3126 2243 3128 2245 3118 2265 3101 2276 3088 2281 3084 2280 3079 2274 3074 2276 3072 2279 3067 2296 3068 2308 3054 2317 3051 2324 3052 2328 3051 2330 3039 2333 3036 2331 3031 2332 3028 2329 3021 2329 3022 2338 3020 2346 3026 2350 3022 2357 3023 2365 3021 2368 3009 2373 3002 2372 2996 2363 2987 2358 2968 2357 2960 2359 2959 2364 2952 2371 2953 2367 2944 2362 2925 2370 2924 2380 2918 2384 2921 2386 2925 2385 2928 2387 2929 2394 2931 2396 2930 2400 2933 2406 2928 2404 2928 2428 2936 2451 2940 2447 2940 2456 2942 2460 2945 2462 2948 2461 2950 2464 2946 2471 2946 2474 2952 2477 2948 2485 2949 2491 2942 2494 2944 2508 2937 2517 2944 2527 2942 2530 2938 2528 2937 2530 2942 2536 2947 2548 2942 2544 2937 2544 2929 2550 2913 2549 2908 2556 2911 2561 2911 2566 2906 2569 2903 2566 2901 2572 2894 2581 2886 2579 2886 2573 2890 2569 2890 2559 2894 2555 2899 2557 2902 2552 2901 2548 2889 2549 2885 2543 2877 2543 2868 2537 2862 2528 2862 2524 2862 2519 2859 2513 2844 2517 2848 2536 2838 2542 2820 2524 2815 2524 2809 2526 2798 2501 2798 2493 2802 2487 2807 2483 2813 2482 2820 2473 2821 2470 2810 2470 2804 2455 2802 2447 2794 2433 2797 2422 2793 2412 2772 2389 2767 2386 2762 2386 2737 2394 2720 2405 2704 2408 2700 2403 2698 2397 2683 2384 2696 2375 2698 2368 2700 2364 2707 2364 2712 2367 2714 2359 2709 2355 2707 2351 2713 2340 2726 2331 2732 2335 2736 2329 2734 2326 2736 2321 2746 2321 2751 2319 2749 2307 2743 2301 2737 2289 2734 2287 2733 2284 2722 2280 2725 2276 2728 2268 2731 2264 2728 2260 2729 2244 2738 2236 2741 2237 2746 2242 2750 2241 2754 2238 2760 2224 2756 2219 2751 2205 2756 2191 2760 2188 2762 2177 2756 2171 2754 2166 2783 2136 2787 2136 2790 2141 2799 2142 2805 2137 2805 2133 2811 2127 2814 2125 2818 2126 2819 2117 2823 2108 2827 2106 2834 2094 2832 2085 2832 2081 2829 2075 2830 2072 2850 2072 2856 2074 2865 2068 2863 2061 2874 2047 2870 2025 2868 2023 2868 2019 2852 2024 2848 2028 2845 2027 2843 2023 2840 2019 2843 2011 2860 1991 2885 1985 2894 1988 2902 1983 2910 1983 2913 1976 2906 1974 2906 1965 2903 1960 2903 1957 2914 1951 2926 1947 2938 1953 2939 1958 2939 1963 2944 1967 2952 1969 2960 1963 2964 1963 2966 1954 2980 1945 2988 1934 2992 1922 2987 1918 3004 1912 3008 1905 3010 1907 3013 1903 3017 1904 3018 1910 3021 1911 3025 1911 3030 1908 3037 1912 3043 1911 3045 1915 3050 1918 3052 1925 3056 1928 3053 1932 3047 1928 3046 1930 3048 1935 3043 1934 3042 1943 3038 1945 3043 1955 3047 1959 3045 1962 3047 1966 3046 1979 3035 1981 3032 1986 3034 1992 3027 1990 3028 1993 3033 1997 3056 2006 3061 2013 3063 2013 3072 2006 3075 1998 3074 1997 3069 2001 3063 1995 3061 1991 3077 1983 3079 1981 3078 1977 3085 1981 3088 1987 3090 1988 3093 1985 3091 1977 3098 1974 3099 1979 3107 1985 3104 1988ZM3107 2009 3106 2001 3104 1998 3102 1993 3104 1988 3125 1970 3131 1974 3134 1971 3147 1970 3146 1968 3151 1965 3154 1957 3158 1956 3160 1959 3163 1959 3174 1953 3176 1948 3183 1944 3188 1937 3191 1928 3190 1924 3201 1923 3218 1933 3226 1933 3238 1928 3243 1932 3245 1930 3245 1927 3240 1920 3244 1914 3253 1909 3256 1911 3274 1910 3283 1915 3288 1915 3302 1922 3303 1927 3300 1928 3296 1927 3295 1930 3298 1938 3302 1943 3302 1950 3307 1960 3305 1972 3307 1975 3312 1977 3368 1983 3374 1985 3384 1993 3400 2019 3394 2027 3380 2031 3377 2035 3379 2039 3388 2043 3394 2052 3395 2061 3393 2063 3397 2071 3411 2073 3416 2070 3434 2071 3442 2070 3447 2074 3448 2081 3454 2093 3456 2096 3480 2093 3494 2101 3499 2109 3506 2112 3507 2115 3520 2113 3532 2117 3537 2114 3546 2122 3550 2119 3549 2114 3561 2097 3560 2093 3555 2089 3556 2083 3559 2077 3559 2075 3571 2074 3601 2083 3603 2091 3611 2106 3624 2114 3629 2121 3633 2130 3633 2132 3626 2139 3623 2137 3610 2137 3606 2136 3605 2139 3597 2143 3590 2153 3579 2152 3571 2158 3557 2162 3557 2165 3563 2171 3560 2175 3556 2177 3554 2183 3559 2185 3559 2190 3561 2196 3570 2198 3566 2205 3556 2212 3543 2212 3538 2219 3538 2225 3535 2231 3530 2233 3523 2232 3516 2241 3513 2240 3509 2236 3505 2236 3493 2251 3493 2254 3497 2259 3494 2267 3487 2271 3487 2273 3489 2275 3482 2279 3473 2283 3473 2280 3465 2276 3433 2284 3423 2282 3421 2285 3415 2286 3407 2281 3405 2272 3401 2272 3394 2267 3394 2254 3398 2251 3395 2246 3380 2244 3375 2248 3374 2252 3361 2258 3363 2272 3363 2279 3367 2292 3365 2294 3365 2298 3363 2304 3364 2308 3362 2313 3362 2318 3355 2317 3353 2314 3350 2319 3340 2310 3339 2307 3343 2301 3339 2295 3336 2294 3334 2290 3322 2296 3317 2292 3312 2291 3310 2295 3301 2284 3292 2285 3288 2282 3275 2285 3271 2284 3265 2293 3258 2293 3257 2303 3267 2312 3273 2313 3276 2317 3281 2319 3282 2326 3279 2328 3273 2326 3265 2327 3261 2326 3260 2327 3259 2337 3258 2338 3246 2333 3238 2333 3235 2329 3236 2325 3233 2320 3234 2312 3233 2302 3228 2298 3225 2292 3220 2294 3214 2294 3213 2290 3208 2286 3205 2280 3200 2282 3195 2280 3194 2277 3195 2273 3184 2262 3183 2257 3181 2253 3162 2246 3160 2239 3156 2236 3143 2236 3142 2231 3128 2245 3127 2245 3126 2242 3128 2234 3127 2229 3126 2218 3132 2213 3132 2206 3128 2200 3117 2197 3108 2201 3107 2204 3110 2208 3107 2212 3099 2209 3095 2210 3094 2209 3094 2200 3100 2192 3100 2189 3104 2180 3105 2175 3102 2171 3103 2168 3107 2167 3106 2161 3107 2155 3122 2150 3122 2142 3128 2135 3124 2127 3119 2124 3116 2124 3112 2128 3111 2121 3108 2122 3108 2118 3125 2118 3126 2112 3122 2105 3122 2101 3127 2098 3141 2097 3141 2100 3143 2102 3155 2101 3158 2094 3157 2090 3155 2087 3145 2082 3146 2076 3150 2065 3145 2064 3142 2059 3151 2057 3156 2065 3158 2055 3163 2046 3151 2038 3132 2033 3131 2027 3127 2023 3128 2019 3127 2017 3114 2014 3110 2010 3107 2009ZM3253 1909 3248 1899 3248 1891 3246 1887 3243 1884 3238 1872 3231 1866 3230 1858 3230 1847 3240 1839 3242 1835 3241 1827 3237 1823 3238 1817 3243 1813 3240 1813 3232 1807 3228 1798 3238 1797 3244 1791 3244 1787 3246 1787 3305 1782 3306 1779 3306 1775 3302 1772 3302 1770 3315 1764 3322 1758 3323 1754 3323 1749 3317 1747 3316 1742 3319 1737 3327 1734 3329 1731 3327 1725 3325 1727 3324 1722 3321 1721 3315 1714 3319 1708 3317 1704 3313 1701 3312 1698 3316 1695 3325 1694 3326 1688 3320 1682 3314 1679 3300 1661 3303 1652 3313 1651 3303 1636 3302 1631 3302 1623 3307 1618 3308 1615 3304 1613 3298 1616 3290 1605 3280 1587 3273 1583 3272 1576 3268 1571 3265 1564 3265 1549 3272 1546 3290 1546 3301 1542 3310 1535 3312 1528 3315 1526 3322 1526 3333 1530 3344 1529 3354 1531 3362 1537 3392 1528 3404 1518 3410 1517 3409 1509 3412 1499 3420 1498 3422 1497 3425 1487 3434 1485 3436 1486 3436 1489 3433 1493 3445 1496 3447 1505 3451 1505 3461 1501 3469 1512 3478 1513 3474 1522 3487 1529 3504 1535 3526 1533 3529 1537 3529 1540 3541 1538 3547 1540 3549 1544 3553 1557 3552 1560 3545 1566 3548 1574 3544 1579 3548 1589 3551 1593 3551 1598 3547 1608 3539 1609 3536 1626 3531 1634 3539 1635 3536 1640 3537 1645 3545 1644 3548 1637 3552 1639 3557 1646 3565 1645 3563 1648 3563 1655 3559 1663 3555 1667 3557 1672 3552 1684 3552 1690 3553 1695 3547 1709 3548 1716 3552 1720 3555 1724 3550 1730 3546 1742 3549 1750 3555 1756 3557 1761 3565 1767 3577 1783 3578 1788 3590 1797 3595 1797 3597 1794 3599 1794 3604 1800 3616 1808 3625 1810 3633 1805 3635 1802 3637 1802 3662 1816 3671 1817 3674 1819 3678 1827 3694 1829 3700 1836 3715 1844 3728 1843 3733 1847 3737 1842 3748 1843 3733 1865 3733 1878 3737 1887 3737 1891 3731 1898 3718 1908 3714 1915 3710 1915 3704 1909 3698 1912 3695 1909 3683 1903 3681 1899 3675 1900 3659 1912 3646 1909 3644 1910 3640 1916 3636 1920 3632 1918 3613 1921 3611 1919 3595 1919 3593 1920 3592 1926 3591 1928 3576 1930 3565 1935 3553 1931 3551 1937 3545 1941 3544 1959 3537 1966 3538 1972 3540 1976 3540 1987 3543 1995 3543 2001 3542 2003 3535 2006 3533 2013 3535 2024 3539 2032 3540 2041 3537 2047 3537 2049 3543 2051 3542 2059 3548 2067 3550 2073 3559 2075 3559 2077 3556 2083 3555 2089 3559 2092 3561 2096 3556 2105 3549 2114 3550 2119 3546 2122 3537 2114 3532 2117 3520 2113 3507 2115 3506 2112 3499 2109 3494 2101 3480 2093 3456 2096 3454 2093 3448 2081 3447 2074 3442 2070 3434 2071 3416 2070 3411 2073 3400 2073 3396 2071 3393 2063 3395 2061 3394 2052 3388 2043 3379 2039 3377 2035 3380 2031 3394 2027 3400 2019 3384 1993 3374 1985 3368 1983 3312 1977 3307 1975 3305 1972 3307 1960 3302 1950 3302 1943 3298 1938 3295 1930 3296 1927 3300 1928 3303 1927 3301 1920 3274 1910 3256 1911 3253 1909ZM3793 1601 3800 1607 3800 1617 3813 1631 3821 1636 3828 1638 3828 1641 3824 1651 3824 1654 3831 1653 3838 1659 3848 1665 3846 1668 3845 1674 3840 1679 3839 1689 3833 1691 3829 1697 3827 1697 3826 1687 3824 1685 3816 1683 3805 1679 3796 1680 3791 1675 3785 1678 3785 1686 3775 1684 3769 1678 3762 1680 3759 1675 3751 1679 3744 1675 3732 1681 3725 1679 3720 1676 3725 1668 3723 1663 3724 1658 3732 1650 3729 1643 3731 1627 3730 1624 3732 1620 3744 1624 3743 1619 3745 1612 3753 1610 3758 1603 3761 1603 3761 1609 3762 1611 3773 1613 3776 1612 3782 1605 3787 1608 3793 1601ZM4373 2902 4380 2913 4382 2910 4386 2909 4391 2916 4392 2922 4395 2925 4392 2941 4398 2954 4384 2952 4375 2952 4372 2953 4366 2959 4362 2959 4354 2955 4332 2955 4329 2954 4326 2948 4327 2939 4323 2931 4323 2928 4327 2921 4332 2924 4337 2923 4355 2909 4365 2905 4367 2901 4373 2902ZM3473 3443 3475 3455 3484 3459 3487 3464 3480 3472 3477 3486 3469 3490 3468 3494 3477 3508 3478 3518 3486 3518 3493 3525 3492 3533 3500 3540 3501 3542 3501 3544 3495 3548 3488 3559 3484 3562 3470 3568 3450 3570 3448 3574 3449 3584 3446 3591 3446 3605 3440 3607 3432 3607 3428 3606 3425 3598 3422 3596 3409 3596 3398 3604 3388 3606 3386 3610 3387 3617 3382 3623 3379 3623 3375 3618 3373 3619 3366 3626 3362 3635 3351 3657 3352 3663 3348 3666 3348 3674 3341 3687 3338 3690 3325 3686 3314 3686 3309 3692 3304 3692 3299 3695 3292 3686 3287 3683 3289 3672 3293 3665 3292 3658 3290 3655 3276 3647 3266 3647 3260 3645 3251 3646 3249 3648 3248 3655 3246 3657 3237 3658 3232 3662 3227 3660 3226 3658 3226 3653 3220 3649 3216 3637 3219 3625 3216 3618 3215 3610 3207 3606 3209 3596 3213 3592 3218 3575 3226 3566 3228 3543 3232 3530 3230 3515 3230 3506 3220 3497 3225 3491 3236 3489 3241 3484 3242 3477 3239 3464 3245 3465 3263 3455 3266 3455 3273 3466 3281 3471 3312 3456 3322 3466 3325 3463 3323 3445 3329 3443 3335 3452 3341 3454 3350 3448 3352 3449 3354 3459 3351 3498 3343 3515 3342 3520 3346 3529 3349 3532 3355 3533 3359 3531 3368 3522 3376 3512 3384 3519 3388 3516 3390 3505 3392 3503 3401 3500 3405 3492 3417 3494 3425 3490 3428 3484 3437 3458 3441 3452 3445 3448 3452 3446 3464 3447 3470 3441 3473 3443Z"};
  const K = 300, LON0 = -6.0, LAT0 = 58.0, CS = Math.cos(49.5 * Math.PI / 180);
  const P = (lat, lon) => [(lon - LON0) * CS * K, (LAT0 - lat) * K];
  const FULL = { w: 6620, h: 4800 };

  const svg = document.getElementById("map");
  const info = document.getElementById("mapInfo");
  const legend = document.getElementById("mapLegend");
  const scaleEl = document.getElementById("mapScale");
  const mk = (n, attrs, parent) => { const e = document.createElementNS(NS, n); for (const k in attrs) e.setAttribute(k, attrs[k]); if (parent) parent.appendChild(e); return e; };

  /* ---- Basis: zee, landen, deelstaten, grenzen ---- */
  mk("rect", { x: -3000, y: -3000, width: 9000, height: 9000, fill: "#0c141d" }, svg);
  const FILL = { nl: "#1a2431", de: "#171f2a", at: "#1f3047", it: "#1b2531", ch: "#141b24", be: "#161e28", cz: "#141b24", fr: "#141b24", lu: "#161e28", pl: "#141b24", si: "#141b24", li: "#141b24", dk: "#141b24", hr: "#141b24", hu: "#141b24" };
  const land = mk("g", {}, svg);
  Object.keys(GEO).forEach(k => { if (k !== "states") mk("path", { d: GEO[k], fill: FILL[k] || "#141b24", stroke: "rgba(160,180,210,.55)", "stroke-width": 1.2, "stroke-linejoin": "round" }, land); });
  mk("path", { d: GEO.states, fill: "none", stroke: "rgba(160,180,210,.16)", "stroke-width": .8, "stroke-linejoin": "round" }, svg);

  /* ---- Routes (lat, lon). Schematisch: via de belangrijkste plaatsen ---- */
  const HOTEL = [46.9167, 12.3167], BRUNN = [46.9205, 12.3330], ALMELO = [52.357, 6.6625];
  const ALPS_IN = [[47.583, 12.168], [47.485, 12.065], [47.4527, 12.158], [47.4435, 12.2575], [47.4506, 12.3125], [47.446, 12.392], [47.3245, 12.4], [47.2855, 12.4845], [47.2, 12.505], [47.105, 12.515], [47.03, 12.527], [46.934, 12.538], [46.917, 12.54], [46.915, 12.49], [46.914, 12.44], [46.919, 12.39], [46.92, 12.35], HOTEL];
  const heenDE = [ALMELO, [52.314, 6.93], [52.304, 7.158], [52.285, 7.44], [52.28, 8.04], [52.02, 8.53], [51.72, 8.75], [51.31, 9.5], [50.55, 9.67], [49.79, 9.93], [49.45, 11.08], [48.76, 11.42], [48.14, 11.58], [47.857, 12.128]];
  const terugDE = [[47.857, 12.128], [48.14, 11.58], [48.76, 11.42], [49.45, 11.08], [49.79, 9.93], [49.97, 9.15], [50.11, 8.68], [50.39, 8.06], [50.94, 6.96], [51.23, 6.78], [51.43, 6.76], [51.83, 6.24], [51.985, 5.899], [52.21, 5.97], [52.25, 6.16], [52.31, 6.52], ALMELO];
  const KUF_HOTEL = ALPS_IN.slice().reverse();
  const GERLOS_DIR = [HOTEL, [46.92, 12.35], [46.919, 12.39], [46.914, 12.44], [46.915, 12.49], [46.917, 12.54], [46.934, 12.538], [47.03, 12.527], [47.105, 12.515], [47.2, 12.505], [47.2855, 12.4845], [47.28, 12.4], [47.263, 12.287], [47.248, 12.18], [47.242, 12.078], [47.225, 12.035]];
  const SKIW_DIR = [HOTEL, [46.92, 12.35], [46.919, 12.39], [46.914, 12.44], [46.915, 12.49], [46.917, 12.54], [46.934, 12.538], [47.03, 12.527], [47.105, 12.515], [47.2, 12.505], [47.2855, 12.4845], [47.3245, 12.4], [47.446, 12.392], [47.4506, 12.3125], [47.4435, 12.2575]];
  const ZINNEN_DIR = [HOTEL, [46.92, 12.35], [46.919, 12.39], [46.914, 12.44], [46.915, 12.49], [46.917, 12.54], [46.88, 12.65], [46.829, 12.769], [46.80, 12.70], [46.77, 12.57], [46.752, 12.512], [46.7455, 12.4235], [46.7335, 12.281], [46.70, 12.35]];

  const ROUTES = {
    heen: { name: "Heen: Almelo → St. Jakob", color: "#6ea8fe", w: 5, pts: heenDE.concat(ALPS_IN), est: "ca. 1050 km · ca. 11 uur", via: ["52.357,6.6625", "52.314,6.93", "52.28,8.04", "51.31,9.5", "49.79,9.93", "48.14,11.58", "47.583,12.168", "47.446,12.392", "47.2855,12.4845", "46.9167,12.3167"] },
    terug: { name: "Terug: St. Jakob → Arnhem → Almelo", color: "#e8e1a0", w: 3, dash: "9 7", pts: KUF_HOTEL.concat(terugDE), est: "ca. 1100 km · ca. 12 uur", via: ["46.9167,12.3167", "47.2855,12.4845", "47.446,12.392", "47.583,12.168", "48.14,11.58", "49.79,9.93", "50.11,8.68", "50.94,6.96", "51.985,5.899", "52.357,6.6625"] },
    brunn: { name: "Brunnalm", color: "#ff8fb1", w: 4, pts: [HOTEL, [46.9265, 12.325], BRUNN], est: "ca. 10 minuten", via: ["46.9167,12.3167", "46.9205,12.333"] },
    gerlos: { name: "Gerlos", color: "#c58bff", w: 4, pts: GERLOS_DIR, est: "ca. 2 uur", via: ["46.9167,12.3167", "47.2855,12.4845", "47.225,12.035"] },
    zinnen: { name: "Drei Zinnen", color: "#3cc7c0", w: 4, pts: ZINNEN_DIR, est: "ca. 2 uur", via: ["46.9167,12.3167", "46.829,12.769", "46.7455,12.4235", "46.70,12.35"] },
    skiwelt: { name: "SkiWelt", color: "#f5c451", w: 4, pts: SKIW_DIR, est: "ca. 2 uur 10", via: ["46.9167,12.3167", "47.2855,12.4845", "47.446,12.392", "47.4435,12.2575"] }
  };
  const SETS = {
    reis: ["heen", "terug"], heen: ["heen"], terug: ["terug"], dag: ["brunn", "gerlos", "zinnen", "skiwelt"],
    brunn: ["brunn"], gerlos: ["gerlos"], zinnen: ["zinnen"], skiwelt: ["skiwelt"], meer: []
  };
  const gmap = k => { const a = document.querySelector('[data-gmap="' + k + '"]'); return a ? a.href : ""; };

  const smooth = pts => {
    const q = pts.map(p => P(p[0], p[1]));
    if (q.length < 3) return "M" + q.map(p => p.map(Math.round).join(" ")).join("L");
    const mid = (a, b) => [(a[0] + b[0]) / 2, (a[1] + b[1]) / 2];
    let d = "M" + q[0].map(Math.round).join(" ");
    let m = mid(q[0], q[1]); d += "L" + m.map(Math.round).join(" ");
    for (let i = 1; i < q.length - 1; i++) { m = mid(q[i], q[i + 1]); d += "Q" + q[i].map(Math.round).join(" ") + " " + m.map(Math.round).join(" "); }
    d += "L" + q[q.length - 1].map(Math.round).join(" ");
    return d;
  };
  const exact = coords => "M" + coords.map(c => { const p = P(c[1], c[0]); return Math.round(p[0]) + " " + Math.round(p[1]); }).join("L");

  const routeLayer = mk("g", {}, svg);
  Object.keys(ROUTES).forEach(k => {
    const r = ROUTES[k];
    r.g = mk("g", { style: "display:none" }, routeLayer);
    r.casing = mk("path", { d: smooth(r.pts), fill: "none", stroke: "#0b0e13", "stroke-opacity": .75, "stroke-width": r.w + 4, "stroke-linecap": "round", "stroke-linejoin": "round" }, r.g);
    r.line = mk("path", { d: smooth(r.pts), fill: "none", stroke: r.color, "stroke-width": r.w, "stroke-linecap": r.dash ? "butt" : "round", "stroke-linejoin": "round" }, r.g);
    if (r.dash) r.line.setAttribute("stroke-dasharray", r.dash);
    r.status = "schatting"; r.km = null; r.sec = null;
  });

  /* ---- Plaatsen ---- */
  const markers = [];
  const addPlace = (name, lat, lon, o) => {
    o = o || {};
    const xy = P(lat, lon);
    const g = mk("g", {}, svg);
    if (o.type === "hotel") { mk("circle", { r: 13, fill: "rgba(229,72,77,.28)" }, g); mk("circle", { r: 6.5, fill: "#e5484d", stroke: "#fff", "stroke-width": 2.2 }, g); }
    else if (o.type === "ski") { mk("path", { d: "M0 -8L7 5H-7Z", fill: o.color || "#fff", stroke: "#0b0e13", "stroke-width": 1.5, "stroke-linejoin": "round" }, g); }
    else if (o.type === "sug") { mk("path", { d: "M0 -7L7 5H-7Z", fill: "#0b0e13", stroke: "#9aa7b8", "stroke-width": 1.6, "stroke-dasharray": "3 2" }, g); }
    else if (o.type === "toll") { mk("rect", { x: -5, y: -5, width: 10, height: 10, transform: "rotate(45)", fill: "#f0a030", stroke: "#0b0e13", "stroke-width": 1.5 }, g); }
    else { mk("circle", { r: o.big ? 5 : 3.6, fill: o.big ? "#fff" : "#cdd6e2", stroke: "#0b0e13", "stroke-width": 1.5 }, g); }
    const side = o.side || "e";
    const dx = side === "e" ? 11 : side === "w" ? -11 : 0, dy = side === "s" ? 22 : side === "n" ? -14 : 4;
    const t = mk("text", { x: dx, y: dy, class: "lbl" + (o.cls ? " " + o.cls : ""), "text-anchor": side === "w" ? "end" : side === "e" ? "start" : "middle" }, g);
    t.textContent = name;
    if (o.sub) { const t2 = mk("text", { x: dx, y: dy + 13, class: "lbl sub", "text-anchor": t.getAttribute("text-anchor") }, g); t2.textContent = o.sub; }
    markers.push({ g, xy, z: o.z == null ? 99 : o.z, kind: o.kind || "base", hotel: o.type === "hotel", texts: g.querySelectorAll("text") });
    return g;
  };
  // landen
  const ctr = [["NEDERLAND", 52.65, 5.7, ""], ["DUITSLAND", 50.9, 10.6, ""], ["OOSTENRIJK", 47.28, 13.55, "at"], ["ITALIË", 46.45, 11.0, ""], ["ZWITSERLAND", 46.85, 8.6, ""], ["TSJECHIË", 49.65, 14.6, ""], ["BELGIË", 50.8, 4.3, ""]];
  const ctrs = ctr.map(c => { const xy = P(c[1], c[2]); const g = mk("g", {}, svg); const t = mk("text", { class: "ctr " + c[3] }, g); t.textContent = c[0]; return { g, xy }; });

  addPlace("Almelo", 52.357, 6.6625, { big: 1, side: "n", sub: "Start" });
  addPlace("Oldenzaal", 52.314, 6.93, { side: "s", z: 1.4, cls: "sm" });
  addPlace("Arnhem", 51.985, 5.899, { big: 1, side: "w", z: 4 });
  addPlace("Osnabrück", 52.28, 8.04, { side: "n", z: 2.6, cls: "sm" });
  addPlace("Kassel", 51.31, 9.5, { side: "e", z: 2.6, cls: "sm" });
  addPlace("Frankfurt", 50.11, 8.68, { side: "w", z: 2.6, cls: "sm" });
  addPlace("Keulen", 50.94, 6.96, { side: "w", z: 2.6, cls: "sm" });
  addPlace("Würzburg", 49.79, 9.93, { side: "e", z: 2.6, cls: "sm" });
  addPlace("Nürnberg", 49.45, 11.08, { side: "e", z: 4, cls: "sm" });
  addPlace("München", 48.14, 11.58, { big: 1, side: "w" });
  addPlace("Kufstein", 47.583, 12.168, { side: "e", z: 2.4, cls: "sm" });
  addPlace("Kitzbühel", 47.446, 12.392, { side: "n", z: 1.1, cls: "sm" });
  addPlace("Mittersill", 47.2855, 12.4845, { side: "e", z: 1.1, cls: "sm" });
  addPlace("Felbertauern (tol)", 47.16, 12.512, { type: "toll", side: "e", z: 1.1, cls: "sm" });
  addPlace("Lienz", 46.829, 12.769, { side: "e", z: 1.1, cls: "sm" });
  addPlace("Sillian", 46.7455, 12.4235, { side: "s", z: .55, cls: "sm" });
  addPlace("Matrei", 46.934, 12.538, { side: "e", z: .55, cls: "sm" });
  addPlace("Salzburg", 47.8095, 13.055, { big: 1, side: "e", z: 3 });
  addPlace("Innsbruck", 47.2692, 11.4041, { big: 1, side: "w", z: 3 });
  addPlace("Bozen", 46.498, 11.355, { big: 1, side: "w", z: 3 });
  addPlace("Hotel Mühlenhof, St. Jakob", HOTEL[0], HOTEL[1], { type: "hotel", side: "s", z: 99 });
  addPlace("Brunnalm", BRUNN[0], BRUNN[1], { type: "ski", color: "#ff8fb1", side: "e", z: 99, kind: "ski-brunn" });
  addPlace("Gerlos", 47.225, 12.035, { type: "ski", color: "#c58bff", side: "w", z: 99, kind: "ski-gerlos" });
  addPlace("Drei Zinnen (Sexten)", 46.70, 12.35, { type: "ski", color: "#3cc7c0", side: "s", z: 99, kind: "ski-zinnen" });
  addPlace("SkiWelt (Brixen)", 47.4435, 12.2575, { type: "ski", color: "#f5c451", side: "w", z: 99, kind: "ski-skiwelt" });
  // suggesties
  [["Zell am See-Kaprun", 47.3, 12.79, "e"], ["Saalbach", 47.391, 12.636, "n"], ["Kronplatz", 46.7406, 11.9548, "w"], ["Kals-Matrei", 47.0, 12.64, "e"], ["Lienz (ski)", 46.8576, 12.7569, "n"]].forEach(a => addPlace(a[0], a[1], a[2], { type: "sug", side: a[3], z: 99, kind: "sug", cls: "sm" }));
  addPlace("KitzSki", 47.4, 12.4, { type: "sug", side: "s", z: 99, kind: "sug", cls: "sm" });

  /* ---- Weergave: viewBox, zoom en slepen ---- */
  let vb = { x: 0, y: 0, w: FULL.w, h: FULL.h };
  let selected = "reis";
  const size = () => { const r = svg.getBoundingClientRect(); return { w: r.width || 700, h: r.height || 520 }; };
  const norm = b => { const sz = size(), asp = sz.w / sz.h; let w = b.w, h = b.h; if (w / h < asp) w = h * asp; else h = w / asp; return { x: b.cx - w / 2, y: b.cy - h / 2, w, h }; };
  function apply() {
    svg.setAttribute("viewBox", [vb.x, vb.y, vb.w, vb.h].map(n => n.toFixed(1)).join(" "));
    const s = vb.w / size().w;
    const showSug = selected === "meer";
    markers.forEach(m => {
      let vis = s <= m.z;
      if (m.kind === "sug") vis = showSug || (s < .75 && selected !== "reis" && selected !== "heen" && selected !== "terug");
      if (m.kind.startsWith("ski-")) vis = true;
      m.g.setAttribute("transform", "translate(" + m.xy[0].toFixed(1) + " " + m.xy[1].toFixed(1) + ") scale(" + s.toFixed(4) + ")");
      m.g.style.display = vis ? "" : "none";
      if (m.kind.startsWith("ski-") || m.hotel) m.texts.forEach(t => { t.style.display = s > 1.6 ? "none" : ""; });
    });
    ctrs.forEach(c => { c.g.setAttribute("transform", "translate(" + c.xy[0].toFixed(1) + " " + c.xy[1].toFixed(1) + ") scale(" + s.toFixed(4) + ")"); c.g.style.display = s > .7 ? "" : "none"; });
    // schaalbalk: 1 eenheid = 111.2 km / K
    const kmPerUnit = 111.2 / K, kmPerPx = kmPerUnit * s;
    const nice = [1, 2, 5, 10, 20, 50, 100, 200, 500].filter(n => n / kmPerPx >= 50 && n / kmPerPx <= 140)[0] || 100;
    scaleEl.innerHTML = '<i style="width:' + Math.round(nice / kmPerPx) + 'px"></i>' + nice + " km";
  }
  let anim = 0;
  function go(target, instant) {
    cancelAnimationFrame(anim);
    if (instant) { vb = target; apply(); return; }
    const from = Object.assign({}, vb), t0 = performance.now(), D = 450;
    const step = now => {
      const t = Math.min(1, (now - t0) / D), e = t < .5 ? 2 * t * t : 1 - Math.pow(-2 * t + 2, 2) / 2;
      vb = { x: from.x + (target.x - from.x) * e, y: from.y + (target.y - from.y) * e, w: from.w + (target.w - from.w) * e, h: from.h + (target.h - from.h) * e };
      apply();
      if (t < 1) anim = requestAnimationFrame(step);
    };
    anim = requestAnimationFrame(step);
  }
  const fitPts = (pts, pad) => {
    let x0 = 1e9, y0 = 1e9, x1 = -1e9, y1 = -1e9;
    pts.forEach(p => { const q = P(p[0], p[1]); x0 = Math.min(x0, q[0]); x1 = Math.max(x1, q[0]); y0 = Math.min(y0, q[1]); y1 = Math.max(y1, q[1]); });
    pad = pad == null ? 60 : pad;
    return norm({ cx: (x0 + x1) / 2, cy: (y0 + y1) / 2, w: Math.max(x1 - x0, 60) + pad * 2, h: Math.max(y1 - y0, 60) + pad * 2 });
  };
  const ALPS_BOX = [[46.55, 11.7], [47.6, 12.95]];
  const MEER_BOX = [[46.5, 11.5], [47.55, 13.0]];
  function targetFor(sel) {
    if (sel === "meer") return fitPts(MEER_BOX, 10);
    const keys = SETS[sel];
    let pts = []; keys.forEach(k => { pts = pts.concat(ROUTES[k].pts); });
    if (sel === "reis" || sel === "heen" || sel === "terug") return fitPts(pts.concat([[53.35, 5.4], [46.6, 12.5]]), 120);
    if (sel === "dag") return fitPts(pts.concat([[46.62, 12.3]]), 50);
    return fitPts(pts, 60);
  }

  function renderInfo() {
    info.replaceChildren();
    const keys = selected === "meer" ? ["skiwelt"] : SETS[selected];
    keys.forEach(k => {
      const r = ROUTES[k];
      const row = document.createElement("div"); row.className = "mrow";
      const dot = document.createElement("i"); dot.style.background = r.color;
      const b = document.createElement("b"); b.textContent = r.name;
      const sp = document.createElement("span");
      const txt = r.status === "live" ? Math.round(r.km) + " km · " + hm(r.sec) : r.est;
      sp.textContent = txt;
      const tag = document.createElement("em"); tag.textContent = r.status === "live" ? "live" : "schatting"; if (r.status === "live") tag.className = "live";
      const a = document.createElement("a"); a.href = gmap(k); a.target = "_blank"; a.rel = "noopener"; a.textContent = "Google Maps";
      row.append(dot, b, sp, tag, a); info.appendChild(row);
    });
    legend.innerHTML = selected === "meer"
      ? "<b>Extra gebieden</b> (gestippeld). Zie ook het kopje Skigebieden."
      : "<b>▲</b> skigebied · <b style='color:#e5484d'>●</b> hotel · <b style='color:#f0a030'>◆</b> tol" + (selected === "reis" || selected === "terug" ? " · <b style='color:#e8e1a0'>- -</b> terug" : "");
  }
  const hm = sec => { const m = Math.round(sec / 60); return Math.floor(m / 60) + " u " + String(m % 60).padStart(2, "0") + " min"; };

  function show(sel, instant) {
    selected = sel;
    document.querySelectorAll("#mapChips button").forEach(b => b.setAttribute("aria-pressed", b.dataset.r === sel));
    const on = sel === "meer" ? [] : SETS[sel];
    Object.keys(ROUTES).forEach(k => { ROUTES[k].g.style.display = on.includes(k) ? "" : "none"; });
    // terug onderop, heen erboven bij "Hele reis"
    if (on.includes("terug") && on.includes("heen")) routeLayer.insertBefore(ROUTES.terug.g, ROUTES.heen.g);
    renderInfo();
    go(targetFor(sel), instant);
  }
  document.getElementById("mapChips").addEventListener("click", e => { const b = e.target.closest("button"); if (b) show(b.dataset.r); });

  const zoomBy = (f, cx, cy) => {
    const nw = Math.min(FULL.w * 1.2, Math.max(70, vb.w * f)), k = nw / vb.w;
    const px = cx == null ? vb.x + vb.w / 2 : cx, py = cy == null ? vb.y + vb.h / 2 : cy;
    go({ x: px - (px - vb.x) * k, y: py - (py - vb.y) * k, w: nw, h: vb.h * k }, true);
  };
  document.getElementById("mZin").onclick = () => zoomBy(.6);
  document.getElementById("mZout").onclick = () => zoomBy(1 / .6);
  document.getElementById("mFit").onclick = () => show(selected);
  const toUser = (ev) => { const r = svg.getBoundingClientRect(); return [vb.x + (ev.clientX - r.left) / r.width * vb.w, vb.y + (ev.clientY - r.top) / r.height * vb.h]; };
  svg.addEventListener("wheel", ev => { ev.preventDefault(); const u = toUser(ev); zoomBy(ev.deltaY < 0 ? .8 : 1.25, u[0], u[1]); }, { passive: false });
  const ptrs = new Map(); let lastDist = 0;
  svg.addEventListener("pointerdown", ev => { svg.setPointerCapture(ev.pointerId); ptrs.set(ev.pointerId, [ev.clientX, ev.clientY]); cancelAnimationFrame(anim); lastDist = 0; });
  svg.addEventListener("pointermove", ev => {
    if (!ptrs.has(ev.pointerId)) return;
    const prev = ptrs.get(ev.pointerId), r = svg.getBoundingClientRect(), s = vb.w / r.width;
    ptrs.set(ev.pointerId, [ev.clientX, ev.clientY]);
    if (ptrs.size === 1) { vb = { x: vb.x - (ev.clientX - prev[0]) * s, y: vb.y - (ev.clientY - prev[1]) * s, w: vb.w, h: vb.h }; apply(); }
    else if (ptrs.size === 2) {
      const [a, b] = [...ptrs.values()], d = Math.hypot(a[0] - b[0], a[1] - b[1]);
      if (lastDist) { const mx = (a[0] + b[0]) / 2, my = (a[1] + b[1]) / 2; const u = toUser({ clientX: mx, clientY: my }); zoomBy(lastDist / d, u[0], u[1]); }
      lastDist = d;
    }
  });
  const up = ev => { ptrs.delete(ev.pointerId); lastDist = 0; };
  svg.addEventListener("pointerup", up); svg.addEventListener("pointercancel", up);
  window.addEventListener("resize", () => { go(norm({ cx: vb.x + vb.w / 2, cy: vb.y + vb.h / 2, w: vb.w, h: vb.h }), true); });

  /* ---- Tijden in de kaarten ---- */
  function setTimes(k) {
    const r = ROUTES[k];
    document.querySelectorAll('[data-time="' + k + '"]').forEach(e => {
      if (r.status === "live") e.textContent = Math.round(r.km) + " km · " + hm(r.sec) + " rijden (live)";
    });
  }

  /* ---- Echte route erbij als er internet is ---- */
  async function load(k) {
    const r = ROUTES[k];
    const ctl = new AbortController(), to = setTimeout(() => ctl.abort(), 9000);
    try {
      const coords = r.via.map(s => s.split(",").reverse().join(",")).join(";");
      const res = await fetch("https://router.project-osrm.org/route/v1/driving/" + coords + "?overview=simplified&geometries=geojson", { signal: ctl.signal });
      if (!res.ok) throw new Error("http " + res.status);
      const j = await res.json();
      const rt = j.routes && j.routes[0];
      if (!rt || !rt.geometry || !rt.geometry.coordinates.length) throw new Error("leeg");
      const d = exact(rt.geometry.coordinates);
      r.casing.setAttribute("d", d); r.line.setAttribute("d", d);
      r.km = rt.distance / 1000; r.sec = rt.duration; r.status = "live";
    } catch (e) { r.status = "schatting"; } finally { clearTimeout(to); }
    setTimes(k);
    if (r.status === "live") window.dispatchEvent(new CustomEvent("route-km", { detail: { key: k, km: r.km } }));
    renderInfo();
  }

  show("reis", true);
  requestAnimationFrame(() => show(selected, true));
  Object.keys(ROUTES).forEach(load);
})();


/* ------------------------------ Der Winterabgang: tabs, pagina's en sneeuw ------------------------------ */
(function shell() {
  const $ = (s, r) => (r || document).querySelector(s), $$ = (s, r) => [...(r || document).querySelectorAll(s)];
  const NSV = "http://www.w3.org/2000/svg";
  const ICONS = {
    overzicht: '<path d="M3 11l9-8 9 8v9a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z"/>',
    planner: '<rect x="3.5" y="3.5" width="17" height="17" rx="4"/><path d="M8 12.5l3 3 5-6"/>',
    inpakken: '<path d="M8.5 7V5.5a3.5 3.5 0 0 1 7 0V7"/><rect x="4" y="7" width="16" height="14" rx="4"/><path d="M9 14h6"/>',
    kaart: '<path d="M9 4L3 6v14l6-2 6 2 6-2V4l-6 2z"/><path d="M9 4v14M15 6v14"/>',
    gebieden: '<path d="M2 20l6.5-11 4 6.5L15 12l7 8z"/><path d="M6.5 11.5l2 1.5 1.5-1.5"/>',
    kosten: '<circle cx="12" cy="12" r="9"/><path d="M15.5 8.7a4 4 0 1 0 0 6.6M7.5 10.8h6M7.5 13.2h6"/>',
    routes: '<circle cx="6" cy="18" r="2.5"/><circle cx="18" cy="6" r="2.5"/><path d="M8.5 18H15a3 3 0 0 0 0-6H9a3 3 0 0 1 0-6h6.5"/>'
  };
  const TABS = [["overzicht", "Start"], ["planner", "Taken"], ["inpakken", "Inpakken"], ["kaart", "Kaart"], ["gebieden", "Gebieden"], ["kosten", "Kosten"], ["routes", "Routes"]];
  const CFG = { overzicht: {}, planner: { keep: [".progress", ".tools"] }, inpakken: { keep: [".progress"] }, kaart: { nopage: true }, gebieden: {}, kosten: {}, routes: {} };
  const pagers = {};
  let current = null;

  function build(sec, cfg) {
    const h2 = $("h2", sec), lead = $(".lead", sec);
    const rest = [...sec.children].filter(c => c !== h2 && c !== lead);
    const head = document.createElement("div"); head.className = "sechead";
    const tx = document.createElement("div"); tx.append(h2); if (lead) tx.append(lead);
    head.append(tx);
    if (cfg.nopage) { sec.replaceChildren(head, ...rest); return null; }
    const keep = cfg.keep || [];
    const statics = rest.filter(c => keep.some(k => c.matches(k)));
    const flow = rest.filter(c => !statics.includes(c));
    const pager = document.createElement("div"); pager.className = "pager";
    const mkBtn = (d, label) => { const b = document.createElement("button"); b.type = "button"; b.setAttribute("aria-label", label); b.innerHTML = '<svg viewBox="0 0 24 24"><path d="' + d + '"/></svg>'; return b; };
    const prev = mkBtn("M15 5l-7 7 7 7", "Vorige pagina"), next = mkBtn("M9 5l7 7-7 7", "Volgende pagina");
    const lab = document.createElement("span");
    pager.append(prev, lab, next); head.append(pager);
    const pg = document.createElement("div"); pg.className = "pg";
    const pgin = document.createElement("div"); pgin.className = "pgin"; pg.append(pgin);
    pgin.append(...flow);
    sec.replaceChildren(head, ...statics, pg);

    const P = { page: 0, pages: 1 };
    const step = () => { const gap = parseFloat(getComputedStyle(pgin).columnGap) || 28; return { gap, step: pgin.clientWidth + gap }; };
    P.update = function (smooth) {
      if (!pgin.clientWidth) return;
      const s = step();
      P.pages = Math.max(1, Math.ceil((pgin.scrollWidth + s.gap) / s.step - 0.03));
      if (P.page > P.pages - 1) P.page = P.pages - 1;
      pgin.scrollTo({ left: P.page * s.step, behavior: smooth ? "smooth" : "auto" });
      lab.textContent = (P.page + 1) + " / " + P.pages;
      prev.disabled = P.page <= 0; next.disabled = P.page >= P.pages - 1;
      pager.style.visibility = P.pages > 1 ? "visible" : "hidden";
    };
    P.turn = d => { const n = Math.max(0, Math.min(P.pages - 1, P.page + d)); if (n !== P.page) { P.page = n; P.update(true); } };
    prev.onclick = () => P.turn(-1); next.onclick = () => P.turn(1);
    let raf = 0; const soon = () => { cancelAnimationFrame(raf); raf = requestAnimationFrame(() => P.update(false)); };
    new ResizeObserver(soon).observe(pgin);
    new MutationObserver(soon).observe(pgin, { childList: true, subtree: true });
    pgin.addEventListener("toggle", soon, true);
    // vegen
    let sx = 0, sy = 0, down = false;
    pgin.addEventListener("pointerdown", e => { down = true; sx = e.clientX; sy = e.clientY; });
    pgin.addEventListener("pointerup", e => { if (!down) return; down = false; const dx = e.clientX - sx, dy = e.clientY - sy; if (Math.abs(dx) > 50 && Math.abs(dx) > 2 * Math.abs(dy)) P.turn(dx < 0 ? 1 : -1); });
    pgin.addEventListener("pointercancel", () => { down = false; });
    pgin.addEventListener("scroll", () => { /* browser-focus scrolt soms mee: terugzetten */ if (!pgin._busy) { const s = step(); const p = Math.round(pgin.scrollLeft / s.step); if (p !== P.page && Math.abs(pgin.scrollLeft - P.page * s.step) > 4) { P.page = Math.max(0, Math.min(P.pages - 1, p)); P.update(false); } } }, { passive: true });
    return P;
  }

  TABS.forEach(([id]) => { const sec = document.getElementById(id); pagers[id] = build(sec, CFG[id]); });

  // tabbalk
  const bar = document.createElement("div"); bar.className = "tabbar"; bar.setAttribute("role", "tablist");
  const inner = document.createElement("div"); inner.className = "in"; bar.append(inner);
  TABS.forEach(([id, label]) => {
    const b = document.createElement("button"); b.className = "tab"; b.type = "button"; b.dataset.t = id; b.setAttribute("role", "tab");
    b.innerHTML = '<span class="ic"><svg viewBox="0 0 24 24">' + ICONS[id] + "</svg></span><span>" + label + "</span>" + (id === "planner" ? '<i class="bdg" id="bdgPlan"></i>' : "");
    b.onclick = () => show(id);
    inner.append(b);
  });
  document.body.append(bar);

  function show(id) {
    current = id;
    TABS.forEach(([t]) => document.getElementById(t).classList.toggle("active", t === id));
    $$(".tab").forEach(b => b.setAttribute("aria-selected", b.dataset.t === id));
    try { history.replaceState(null, "", "#" + id); } catch (e) {}
    requestAnimationFrame(() => {
      Object.values(pagers).forEach(p => p && p.update(false));
      if (id === "kaart") { window.dispatchEvent(new Event("resize")); const f = document.getElementById("mFit"); if (f) f.click(); }
    });
  }
  window.addEventListener("keydown", e => {
    if (/INPUT|TEXTAREA|SELECT/.test((e.target.tagName || ""))) return;
    const p = pagers[current]; if (!p) return;
    if (e.key === "ArrowRight") p.turn(1); if (e.key === "ArrowLeft") p.turn(-1);
  });
  window.addEventListener("resize", () => Object.values(pagers).forEach(p => p && p.update(false)));

  // badge op Taken: rood = te laat, oranje = binnen 2 dagen
  const bdg = document.getElementById("bdgPlan");
  function badge() {
    const late = $$("#list .task.late").length, soon = $$("#list .task.soon").length;
    const n = late || soon; bdg.style.display = n ? "grid" : "none"; bdg.textContent = n; bdg.className = "bdg" + (late ? "" : " o");
  }
  new MutationObserver(badge).observe(document.getElementById("list"), { childList: true }); badge();

  const start = (location.hash || "").slice(1);
  show(TABS.some(t => t[0] === start) ? start : "overzicht");
  if (document.fonts && document.fonts.ready) document.fonts.ready.then(() => Object.values(pagers).forEach(p => p && p.update(false)));

  /* sneeuw */
  const c = document.getElementById("snow");
  if (c && !matchMedia("(prefers-reduced-motion: reduce)").matches) {
    const x = c.getContext("2d"); let W, H, D, fl = [];
    const R = () => { D = Math.min(window.devicePixelRatio || 1, 2); W = c.width = innerWidth * D; H = c.height = innerHeight * D; fl = Array.from({ length: Math.min(70, Math.round(innerWidth / 16)) }, () => ({ x: Math.random() * W, y: Math.random() * H, r: (Math.random() * 1.7 + .6) * D, v: (Math.random() * .55 + .25) * D, s: Math.random() * 6.28 })); };
    R(); addEventListener("resize", R);
    (function t() {
      if (!document.hidden) {
        x.clearRect(0, 0, W, H); x.fillStyle = "rgba(235,245,255,.8)";
        fl.forEach(f => { f.y += f.v; f.s += .012; f.x += Math.sin(f.s) * .35 * D; if (f.y > H + 5) { f.y = -5; f.x = Math.random() * W; } x.beginPath(); x.arc(f.x, f.y, f.r, 0, 6.283); x.fill(); });
      }
      requestAnimationFrame(t);
    })();
  }
})();
</script>
</body>
</html>
