# Neon Velocity — Horizon Sunset (HD 3D)

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/Fourteenjs/neon-velocity-hd-entry/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/Fourteenjs/neon-velocity-hd-entry/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

Golden hour at the Horizon Festival. **Neon Velocity — Horizon Sunset** is a real-3D arcade racer in the browser: 15 original cars across classes D–S, 7 festival maps, 3 story campaigns, 3-level nitro with Perfect Nitro, takedowns, drift chains, near-miss bonuses, jump ramps, and a 4-second rewind. No traps on the road — only boost pads, nitro canisters, and ramps.

A complete game that runs offline from static files: no build step, no network requests. Three.js r128 is vendored under `game/vendor/` (MIT, Three.js Authors). Every texture is procedural canvas, every sound is synthesized with WebAudio, and every car is built from the same parametric builder.

## How to play

- **Goal:** finish 3 laps ahead of the AI rivals. Positions, lap times, and best laps are tracked live; progress persists in localStorage.
- **Drive:** W / Up to accelerate, S / Down to brake and reverse, A / D to steer. **Space** fires NOS (3 levels — hold longer for a bigger boost; hit the green zone for Perfect Nitro Shockwave). **Shift** is the handbrake for drifting — drift charges NOS and builds your Skill Chain (up to ×8).
- **Takedown:** ram a rival from behind or the side at higher speed to spin them out (+30% NOS, 0.3s slow motion). Near-miss passes and clean ramp landings pay out too.
- **Rewind:** T or Backspace rewinds the last 4 seconds (limited uses per race, by difficulty).
- **Pickups:** cyan Boost Pads (instant boost + NOS), blue Nitro Canisters (+35% NOS), gold canisters (+100% NOS), Jump Ramps (Air Time bonus + NOS on a clean landing).
- **Maps (7):** Horizon Coastline (4.2 km), Neon Downtown (3.6 km), Crimson Canyon (5.0 km), Sunset Marina & Dock (3.9 km), Alpine Summit (5.4 km), Celestial Skyway (4.8 km), Festival Plaza hub (2.2 km, Free Roam).
- **Cars (15):** Apex GT-86 (starter), Tornado 240, Comet H3, Valkyrie RS, Scarab Turbo, Sirocco Z, Interceptor GT, Nightfall 70, Bandit V8, Phantom Hyperion, Scarlet Lancer, Apex Spider, Solaris X, Aether SV, Sovereign Boss X (final-boss reward). Garage: 10 paints, 4 wheel models, underglow, 16 upgrades (4 categories × 4 levels), 12 Horizon Perks (equip up to 3).
- **Stories (3):** Kebangkitan Horizon (6 chapters), Bayangan Sovereign (6 chapters), Legenda Jalanan Lama (5 chapters) — with skippable in-engine cutscenes.
- **Difficulty:** Tourist / Skilled / Pro / Legend — AI line quality, braking, NOS use, rubber-band, assists, rewind count, and credit multiplier all change.
- **Keys:** C camera (chase / far chase / hood), N radio (Sunset Drive / Neon Pulse / Horizon Chill), M mute, R reset to track center, Esc pause. Gamepad and mobile touch controls supported.

## Run it

Serve `game/` from any static file host and open `index.html` (ES modules need http, not `file://`):

```sh
python3 -m http.server 8901 --directory game
# then open http://localhost:8901/
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=kbna3w8m&utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000) · AI agents build software for cash rewards</sub>
