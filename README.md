<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>PixelArcade - 150 retro games</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/press-start-2p/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/vt323/400.css">
<style>
  :root {
    --bg: #0a0a1a;
    --panel: #13132b;
    --ink: #ecebff;
    --dim: #9695c4;
    --pixel: "Press Start 2P", ui-monospace, "Courier New", monospace;
    --body: "VT323", ui-monospace, "Courier New", monospace;
  }
  * { box-sizing: border-box; }
  html { background: var(--bg); }
  body {
    margin: 0;
    min-height: 100vh;
    color: var(--ink);
    font-family: var(--body);
    font-size: 20px;
    background:
      linear-gradient(rgba(255,255,255,.025) 1px, transparent 1px) 0 0 / 100% 4px,
      radial-gradient(ellipse at 50% -10%, #2a1a5e 0%, transparent 60%),
      var(--bg);
  }

  /* ---------- header ---------- */
  header {
    text-align: center;
    padding: 44px 16px 20px;
  }
  h1 {
    margin: 0;
    font-family: var(--pixel);
    font-weight: 400;
    font-size: clamp(22px, 7vw, 54px);
    line-height: 1.2;
    letter-spacing: 2px;
    text-shadow: 4px 4px 0 #000;
  }
  h1 .a { color: #ff4fa3; }
  h1 .b { color: #3df0ff; }
  .coin {
    margin: 22px 0 14px;
    font-family: var(--pixel);
    font-size: clamp(10px, 2.8vw, 15px);
    color: #ffd23f;
    animation: blink 1.1s steps(2, start) infinite;
  }
  @keyframes blink { to { visibility: hidden; } }
  .sub {
    margin: 0;
    font-size: clamp(18px, 4.6vw, 24px);
    color: var(--dim);
  }
  .sub strong { color: #7dff6b; font-weight: 400; }

  /* ---------- filter bar ---------- */
  .bar {
    position: sticky;
    top: 0;
    z-index: 5;
    padding: 12px 16px;
    background: rgba(10,10,26,.92);
    border-bottom: 3px solid #26264f;
  }
  .chips {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    justify-content: center;
  }
  .chip {
    --c: #ecebff;
    font: 400 9px/1 var(--pixel);
    color: var(--c);
    background: transparent;
    border: 2px solid var(--c);
    padding: 9px 10px;
    cursor: pointer;
    text-transform: uppercase;
  }
  .chip span { opacity: .65; margin-left: 4px; }
  .chip:hover { background: rgba(255,255,255,.08); }
  .chip[aria-pressed="true"] { background: var(--c); color: #0a0a1a; }
  .chip:focus-visible, .card:focus-visible { outline: 3px solid #ffd23f; outline-offset: 2px; }

  /* ---------- grid ---------- */
  main { max-width: 1100px; margin: 0 auto; padding: 22px 16px 8px; }
  .grid {
    list-style: none;
    margin: 0;
    padding: 0;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 14px;
  }
  .card {
    --c: #ecebff;
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    padding: 30px 10px 14px;
    background: var(--panel);
    border: 3px solid var(--c);
    box-shadow: 5px 5px 0 rgba(0,0,0,.55);
    text-align: center;
    transition: transform .08s steps(2), box-shadow .08s steps(2);
  }
  .card[hidden] { display: none; }
  .card:hover {
    transform: translate(-2px, -2px);
    box-shadow: 7px 7px 0 var(--c);
  }
  .rank {
    position: absolute;
    top: 8px;
    left: 10px;
    font: 400 9px/1 var(--pixel);
    color: var(--c);
  }
  .emoji { font-size: 46px; line-height: 1.1; }
  .name { font-size: 24px; line-height: 1; color: var(--ink); margin-bottom: 8px; }
  .tag {
    margin-top: auto;
    font: 400 8px/1 var(--pixel);
    text-transform: uppercase;
    color: #0a0a1a;
    background: var(--c);
    padding: 5px 7px;
  }

  .cat-platformer { --c: #7dff6b; }
  .cat-runner     { --c: #ffd23f; }
  .cat-arcade     { --c: #ff4fa3; }
  .cat-shooter    { --c: #3df0ff; }
  .cat-action     { --c: #ff8a3d; }
  .cat-skill      { --c: #b98cff; }
  .cat-puzzle     { --c: #5aa2ff; }
  .cat-racing     { --c: #ff5a5a; }
  .cat-board      { --c: #f2f2f2; }

  .status {
    margin: 18px 0 0;
    text-align: center;
    font-size: 20px;
    color: var(--dim);
  }

  footer {
    padding: 28px 16px 48px;
    text-align: center;
    font-size: 20px;
    color: var(--dim);
  }

  @media (max-width: 420px) {
    .grid { grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .card { padding: 28px 6px 12px; }
  }
  @media (prefers-reduced-motion: reduce) {
    .coin { animation: none; }
    .card { transition: none; }
  }
</style>
</head>
<body>
<header>
  <h1><span class="a">PIXEL</span><span class="b">ARCADE</span></h1>
  <p class="coin">★ INSERT COIN ★</p>
  <p class="sub"><strong>150</strong> original retro games · tap to play · works on phone &amp; keyboard</p>
</header>

<nav class="bar" aria-label="Filter games by category">
  <div class="chips">
    <button class="chip" type="button" data-filter="all" aria-pressed="true">All <span>150</span></button>
    <button class="chip cat-platformer" type="button" data-filter="platformer" aria-pressed="false">Platformer <span>12</span></button>
    <button class="chip cat-runner" type="button" data-filter="runner" aria-pressed="false">Runner <span>7</span></button>
    <button class="chip cat-arcade" type="button" data-filter="arcade" aria-pressed="false">Arcade <span>24</span></button>
    <button class="chip cat-shooter" type="button" data-filter="shooter" aria-pressed="false">Shooter <span>19</span></button>
    <button class="chip cat-action" type="button" data-filter="action" aria-pressed="false">Action <span>23</span></button>
    <button class="chip cat-skill" type="button" data-filter="skill" aria-pressed="false">Skill <span>31</span></button>
    <button class="chip cat-puzzle" type="button" data-filter="puzzle" aria-pressed="false">Puzzle <span>24</span></button>
    <button class="chip cat-racing" type="button" data-filter="racing" aria-pressed="false">Racing <span>6</span></button>
    <button class="chip cat-board" type="button" data-filter="board" aria-pressed="false">Board <span>4</span></button>
  </div>
</nav>

<main>
  <ol class="grid" id="grid">
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#1</span><span class="emoji" aria-hidden="true">🐸</span><span class="name">Meadow Hop</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#2</span><span class="emoji" aria-hidden="true">🦊</span><span class="name">Sand Dash</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#3</span><span class="emoji" aria-hidden="true">🐧</span><span class="name">Frost Hopper</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#4</span><span class="emoji" aria-hidden="true">🐰</span><span class="name">Candy Quest</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#5</span><span class="emoji" aria-hidden="true">🎃</span><span class="name">Haunted Hurdles</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#6</span><span class="emoji" aria-hidden="true">🐲</span><span class="name">Lava Leap</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#7</span><span class="emoji" aria-hidden="true">🐢</span><span class="name">Ocean Stroll</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#8</span><span class="emoji" aria-hidden="true">🐱</span><span class="name">Sky Castle</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#9</span><span class="emoji" aria-hidden="true">🐵</span><span class="name">Jungle Jam</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#10</span><span class="emoji" aria-hidden="true">🤖</span><span class="name">Neon Run</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#11</span><span class="emoji" aria-hidden="true">👽</span><span class="name">Moon Bounce</span><span class="tag">Platformer</span></li>
    <li class="card cat-platformer" data-cat="platformer"><span class="rank">#12</span><span class="emoji" aria-hidden="true">🐿️</span><span class="name">Autumn Trail</span><span class="tag">Platformer</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#13</span><span class="emoji" aria-hidden="true">🦖</span><span class="name">Dino Dash</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#14</span><span class="emoji" aria-hidden="true">🦊</span><span class="name">Fox Sprint</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#15</span><span class="emoji" aria-hidden="true">🐧</span><span class="name">Snow Sprint</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#16</span><span class="emoji" aria-hidden="true">🦇</span><span class="name">Cave Run</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#17</span><span class="emoji" aria-hidden="true">👽</span><span class="name">Space Sprint</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#18</span><span class="emoji" aria-hidden="true">🐒</span><span class="name">Jungle Jog</span><span class="tag">Runner</span></li>
    <li class="card cat-runner" data-cat="runner"><span class="rank">#19</span><span class="emoji" aria-hidden="true">🐻</span><span class="name">Candy Rush</span><span class="tag">Runner</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#20</span><span class="emoji" aria-hidden="true">🐍</span><span class="name">Classic Snake</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#21</span><span class="emoji" aria-hidden="true">🪱</span><span class="name">Wrap Worm</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#22</span><span class="emoji" aria-hidden="true">🐍</span><span class="name">Maze Mamba</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#23</span><span class="emoji" aria-hidden="true">⚡</span><span class="name">Turbo Snake</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#24</span><span class="emoji" aria-hidden="true">🍓</span><span class="name">Fruit Frenzy</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#25</span><span class="emoji" aria-hidden="true">🧊</span><span class="name">Ice Slither</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#26</span><span class="emoji" aria-hidden="true">🐌</span><span class="name">Slow Poke</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#27</span><span class="emoji" aria-hidden="true">🧱</span><span class="name">Brick Buster</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#28</span><span class="emoji" aria-hidden="true">💥</span><span class="name">Neon Smash</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#29</span><span class="emoji" aria-hidden="true">🍬</span><span class="name">Candy Crush Wall</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#30</span><span class="emoji" aria-hidden="true">🔩</span><span class="name">Iron Wall</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#31</span><span class="emoji" aria-hidden="true">🏓</span><span class="name">Tiny Paddle</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#32</span><span class="emoji" aria-hidden="true">🛶</span><span class="name">Mega Paddle</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#33</span><span class="emoji" aria-hidden="true">🔥</span><span class="name">Fire Ball</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#34</span><span class="emoji" aria-hidden="true">🏓</span><span class="name">Pixel Pong</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#35</span><span class="emoji" aria-hidden="true">🌈</span><span class="name">Neon Pong</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#36</span><span class="emoji" aria-hidden="true">💨</span><span class="name">Fast Pong</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#37</span><span class="emoji" aria-hidden="true">⚽</span><span class="name">Soccer Pong</span><span class="tag">Arcade</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#38</span><span class="emoji" aria-hidden="true">👾</span><span class="name">Alien Assault</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#39</span><span class="emoji" aria-hidden="true">🐞</span><span class="name">Bug Squash</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#40</span><span class="emoji" aria-hidden="true">🦑</span><span class="name">Sea Invaders</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#41</span><span class="emoji" aria-hidden="true">👻</span><span class="name">Ghost Blasters</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#42</span><span class="emoji" aria-hidden="true">🤖</span><span class="name">Robot Rumble</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#43</span><span class="emoji" aria-hidden="true">🍭</span><span class="name">Candy Invaders</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#44</span><span class="emoji" aria-hidden="true">🛸</span><span class="name">Space Swarm</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#45</span><span class="emoji" aria-hidden="true">✈️</span><span class="name">Sky Raider</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#46</span><span class="emoji" aria-hidden="true">🚀</span><span class="name">Star Fighter</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#47</span><span class="emoji" aria-hidden="true">🚤</span><span class="name">Deep Dive</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#48</span><span class="emoji" aria-hidden="true">🔫</span><span class="name">Twin Cannon</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#49</span><span class="emoji" aria-hidden="true">🦟</span><span class="name">Bug Zapper</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#50</span><span class="emoji" aria-hidden="true">👻</span><span class="name">Ghost Hunter</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#51</span><span class="emoji" aria-hidden="true">🌩️</span><span class="name">Cloud Duel</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#52</span><span class="emoji" aria-hidden="true">☄️</span><span class="name">Rock Blaster</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#53</span><span class="emoji" aria-hidden="true">🟢</span><span class="name">Green Phosphor</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#54</span><span class="emoji" aria-hidden="true">🟠</span><span class="name">Amber Drift</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#55</span><span class="emoji" aria-hidden="true">🔷</span><span class="name">Cyan Storm</span><span class="tag">Shooter</span></li>
    <li class="card cat-shooter" data-cat="shooter"><span class="rank">#56</span><span class="emoji" aria-hidden="true">💗</span><span class="name">Pink Panic</span><span class="tag">Shooter</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#57</span><span class="emoji" aria-hidden="true">🐸</span><span class="name">Road Hopper</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#58</span><span class="emoji" aria-hidden="true">🌊</span><span class="name">River Rush</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#59</span><span class="emoji" aria-hidden="true">🐰</span><span class="name">Bunny Cross</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#60</span><span class="emoji" aria-hidden="true">🐢</span><span class="name">Turtle Trek</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#61</span><span class="emoji" aria-hidden="true">🐔</span><span class="name">Chicken Run</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#62</span><span class="emoji" aria-hidden="true">🦊</span><span class="name">Night Crossing</span><span class="tag">Action</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#63</span><span class="emoji" aria-hidden="true">🐦</span><span class="name">Flappy Bird</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#64</span><span class="emoji" aria-hidden="true">🦇</span><span class="name">Night Flap</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#65</span><span class="emoji" aria-hidden="true">🐝</span><span class="name">Tight Squeeze</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#66</span><span class="emoji" aria-hidden="true">🐲</span><span class="name">Lazy Dragon</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#67</span><span class="emoji" aria-hidden="true">🚀</span><span class="name">Rocket Flap</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#68</span><span class="emoji" aria-hidden="true">🐟</span><span class="name">Fish Flap</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#69</span><span class="emoji" aria-hidden="true">🦇</span><span class="name">Heavy Metal Bat</span><span class="tag">Skill</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#70</span><span class="emoji" aria-hidden="true">🟦</span><span class="name">Block Drop</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#71</span><span class="emoji" aria-hidden="true">🍨</span><span class="name">Pastel Drop</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#72</span><span class="emoji" aria-hidden="true">🗑️</span><span class="name">Junk Yard</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#73</span><span class="emoji" aria-hidden="true">⚡</span><span class="name">Speed Drop</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#74</span><span class="emoji" aria-hidden="true">🧊</span><span class="name">Chill Drop</span><span class="tag">Puzzle</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#75</span><span class="emoji" aria-hidden="true">🟡</span><span class="name">Dot Muncher</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#76</span><span class="emoji" aria-hidden="true">🍒</span><span class="name">Cherry Chase</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#77</span><span class="emoji" aria-hidden="true">👻</span><span class="name">Ghost Maze</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#78</span><span class="emoji" aria-hidden="true">🏃</span><span class="name">Turbo Maze</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#79</span><span class="emoji" aria-hidden="true">😶</span><span class="name">Lonely Ghost</span><span class="tag">Arcade</span></li>
    <li class="card cat-arcade" data-cat="arcade"><span class="rank">#80</span><span class="emoji" aria-hidden="true">😈</span><span class="name">Hard Maze</span><span class="tag">Arcade</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#81</span><span class="emoji" aria-hidden="true">🍎</span><span class="name">Fruit Match</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#82</span><span class="emoji" aria-hidden="true">🐶</span><span class="name">Animal Pairs</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#83</span><span class="emoji" aria-hidden="true">🚗</span><span class="name">Vehicle Memory</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#84</span><span class="emoji" aria-hidden="true">⚽</span><span class="name">Sports Pairs</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#85</span><span class="emoji" aria-hidden="true">🧠</span><span class="name">Big Memory</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#86</span><span class="emoji" aria-hidden="true">🃏</span><span class="name">Mini Memory</span><span class="tag">Puzzle</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#87</span><span class="emoji" aria-hidden="true">🐹</span><span class="name">Whack-a-Mole</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#88</span><span class="emoji" aria-hidden="true">🧟</span><span class="name">Zombie Pop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#89</span><span class="emoji" aria-hidden="true">🐛</span><span class="name">Bug Smash</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#90</span><span class="emoji" aria-hidden="true">👻</span><span class="name">Ghost Pop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#91</span><span class="emoji" aria-hidden="true">🦜</span><span class="name">Pirate Pop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#92</span><span class="emoji" aria-hidden="true">⚡</span><span class="name">Speed Mole</span><span class="tag">Skill</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#93</span><span class="emoji" aria-hidden="true">🧺</span><span class="name">Fruit Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#94</span><span class="emoji" aria-hidden="true">🍭</span><span class="name">Candy Catch</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#95</span><span class="emoji" aria-hidden="true">🪙</span><span class="name">Coin Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#96</span><span class="emoji" aria-hidden="true">☔</span><span class="name">Rain Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#97</span><span class="emoji" aria-hidden="true">🍣</span><span class="name">Sushi Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#98</span><span class="emoji" aria-hidden="true">🌟</span><span class="name">Star Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#99</span><span class="emoji" aria-hidden="true">🥚</span><span class="name">Egg Catcher</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#100</span><span class="emoji" aria-hidden="true">🟥</span><span class="name">Dodge Zone</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#101</span><span class="emoji" aria-hidden="true">☄️</span><span class="name">Meteor Storm</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#102</span><span class="emoji" aria-hidden="true">🔥</span><span class="name">Fireball Frenzy</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#103</span><span class="emoji" aria-hidden="true">🫧</span><span class="name">Bubble Pop</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#104</span><span class="emoji" aria-hidden="true">☃️</span><span class="name">Snowball Fight</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#105</span><span class="emoji" aria-hidden="true">🐝</span><span class="name">Bee Swarm</span><span class="tag">Action</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#106</span><span class="emoji" aria-hidden="true">💡</span><span class="name">Lights Out</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#107</span><span class="emoji" aria-hidden="true">🔦</span><span class="name">Tiny Lights</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#108</span><span class="emoji" aria-hidden="true">🌟</span><span class="name">Mega Lights</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#109</span><span class="emoji" aria-hidden="true">🕯️</span><span class="name">Easy Lights</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#110</span><span class="emoji" aria-hidden="true">🔢</span><span class="name">2048</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#111</span><span class="emoji" aria-hidden="true">🔟</span><span class="name">Tiny 2048</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#112</span><span class="emoji" aria-hidden="true">🧮</span><span class="name">Big 2048</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#113</span><span class="emoji" aria-hidden="true">🎵</span><span class="name">Simon Says</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#114</span><span class="emoji" aria-hidden="true">⏩</span><span class="name">Fast Simon</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#115</span><span class="emoji" aria-hidden="true">🎹</span><span class="name">Pastel Simon</span><span class="tag">Puzzle</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#116</span><span class="emoji" aria-hidden="true">🦘</span><span class="name">Sky Jumper</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#117</span><span class="emoji" aria-hidden="true">🐸</span><span class="name">Space Hop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#118</span><span class="emoji" aria-hidden="true">🐰</span><span class="name">Candy Climb</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#119</span><span class="emoji" aria-hidden="true">🐱</span><span class="name">Cloud Leaper</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#120</span><span class="emoji" aria-hidden="true">👩‍🚀</span><span class="name">Moon Jump</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#121</span><span class="emoji" aria-hidden="true">😤</span><span class="name">Hardcore Hop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#122</span><span class="emoji" aria-hidden="true">🏗️</span><span class="name">Tower Stack</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#123</span><span class="emoji" aria-hidden="true">🍰</span><span class="name">Candy Tower</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#124</span><span class="emoji" aria-hidden="true">🧘</span><span class="name">Zen Stack</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#125</span><span class="emoji" aria-hidden="true">⚡</span><span class="name">Speed Tower</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#126</span><span class="emoji" aria-hidden="true">🎯</span><span class="name">Perfect Pile</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#127</span><span class="emoji" aria-hidden="true">🌙</span><span class="name">Moon Lander</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#128</span><span class="emoji" aria-hidden="true">🔴</span><span class="name">Mars Lander</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#129</span><span class="emoji" aria-hidden="true">🧊</span><span class="name">Ice Lander</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#130</span><span class="emoji" aria-hidden="true">🎯</span><span class="name">Bullseye Blitz</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#131</span><span class="emoji" aria-hidden="true">🎈</span><span class="name">Balloon Pop</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#132</span><span class="emoji" aria-hidden="true">🍪</span><span class="name">Cookie Clicker</span><span class="tag">Skill</span></li>
    <li class="card cat-skill" data-cat="skill"><span class="rank">#133</span><span class="emoji" aria-hidden="true">⚫</span><span class="name">Ninja Dots</span><span class="tag">Skill</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#134</span><span class="emoji" aria-hidden="true">🏎️</span><span class="name">Highway Dash</span><span class="tag">Racing</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#135</span><span class="emoji" aria-hidden="true">🏜️</span><span class="name">Desert Rally</span><span class="tag">Racing</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#136</span><span class="emoji" aria-hidden="true">🌃</span><span class="name">Night Drive</span><span class="tag">Racing</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#137</span><span class="emoji" aria-hidden="true">❄️</span><span class="name">Snow Racer</span><span class="tag">Racing</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#138</span><span class="emoji" aria-hidden="true">🛣️</span><span class="name">Mega Highway</span><span class="tag">Racing</span></li>
    <li class="card cat-racing" data-cat="racing"><span class="rank">#139</span><span class="emoji" aria-hidden="true">🏖️</span><span class="name">Beach Cruiser</span><span class="tag">Racing</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#140</span><span class="emoji" aria-hidden="true">🪖</span><span class="name">Tank Arena</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#141</span><span class="emoji" aria-hidden="true">🏜️</span><span class="name">Desert Storm</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#142</span><span class="emoji" aria-hidden="true">🌨️</span><span class="name">Snow Battle</span><span class="tag">Action</span></li>
    <li class="card cat-action" data-cat="action"><span class="rank">#143</span><span class="emoji" aria-hidden="true">🌑</span><span class="name">Night Siege</span><span class="tag">Action</span></li>
    <li class="card cat-board" data-cat="board"><span class="rank">#144</span><span class="emoji" aria-hidden="true">❌</span><span class="name">Tic-Tac-Toe</span><span class="tag">Board</span></li>
    <li class="card cat-board" data-cat="board"><span class="rank">#145</span><span class="emoji" aria-hidden="true">🐱</span><span class="name">Emoji Tac Toe</span><span class="tag">Board</span></li>
    <li class="card cat-board" data-cat="board"><span class="rank">#146</span><span class="emoji" aria-hidden="true">🔴</span><span class="name">Connect Four</span><span class="tag">Board</span></li>
    <li class="card cat-board" data-cat="board"><span class="rank">#147</span><span class="emoji" aria-hidden="true">🧠</span><span class="name">Hard Four</span><span class="tag">Board</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#148</span><span class="emoji" aria-hidden="true">🧩</span><span class="name">Slide 8</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#149</span><span class="emoji" aria-hidden="true">🔢</span><span class="name">Slide 15</span><span class="tag">Puzzle</span></li>
    <li class="card cat-puzzle" data-cat="puzzle"><span class="rank">#150</span><span class="emoji" aria-hidden="true">🐼</span><span class="name">Emoji Slide</span><span class="tag">Puzzle</span></li>
  </ol>
  <p class="status" id="status" aria-live="polite"></p>
</main>

<footer>All 150 games are original pixel-style creations. Scores saved on this device.</footer>

<script>
(function () {
  var chips = document.querySelectorAll('.chip');
  var cards = document.querySelectorAll('.card');
  var status = document.getElementById('status');
  function apply(f) {
    var shown = 0;
    cards.forEach(function (c) {
      var on = f === 'all' || c.dataset.cat === f;
      c.hidden = !on;
      if (on) shown++;
    });
    chips.forEach(function (b) {
      b.setAttribute('aria-pressed', b.dataset.filter === f ? 'true' : 'false');
    });
    status.textContent = f === 'all' ? '' : 'Showing ' + shown + ' of 150 games';
  }
  chips.forEach(function (b) {
    b.addEventListener('click', function () { apply(b.dataset.filter); });
  });
})();
</script>
</body>
</html>
