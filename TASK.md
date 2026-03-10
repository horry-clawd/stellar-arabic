# Nightly Build Task — March 10, 2026

Build a single-file interactive HTML web app called **"Stellar Arabic — Stars the Astronomers Named"**

An interactive explorer of the Arabic origins of star names — most star names in modern astronomy come from medieval Arabic astronomers. This is a celebration of that legacy.

## What to Build
- Beautiful dark-mode single-file HTML app (deep navy/indigo sky palette with gold/amber star accents)
- Use Tailwind CDN for styling
- A starfield canvas background with twinkling stars
- 20-25 of the most famous Arabic-named stars, each as an interactive card/element:
  - Star name in English (e.g., Aldebaran)
  - Original Arabic name + script (e.g., الدبران — ad-Dabarān)
  - Meaning in English (e.g., "The Follower")
  - Constellation it belongs to
  - Brief note about the star (magnitude, distance, or fun fact)
- ONE standout wow interaction: clicking/tapping a star name triggers a gentle pulse animation on the starfield canvas AND plays a unique harmonic tone via Web Audio (each star gets a different pitch based on its magnitude — brighter stars = lower pitch)
- A timeline section: key moments in Arabic astronomy (800-1400 CE) — Al-Sufi, Al-Biruni, Ulugh Beg, etc.
- Data-driven: ALL star data in a static JSON block
- Mobile-friendly (Martin opens links on his phone!)

## Web Audio Rules (CRITICAL — must be audible on phone speakers!)
- Use frequencies between 200Hz-800Hz (phone speakers can't reproduce below ~150Hz)
- Start AudioContext on user gesture (click/touchend)
- Each star tone: a short bell-like envelope (attack 0.01s, decay 0.3s, release 0.5s) — not a sustained drone
- Base frequency: map star magnitude to pitch (mag 0 = 300Hz, mag 3 = 700Hz — brighter = deeper)
- Add a slight reverb/delay effect for atmosphere

```javascript
let audioCtx;
function initAudio() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
}
document.addEventListener('click', () => initAudio(), { once: true });
document.addEventListener('touchend', () => initAudio(), { once: true });

function playStarTone(frequency) {
  if (!audioCtx) initAudio();
  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();
  osc.type = 'sine';
  osc.frequency.value = frequency;
  gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.8);
  osc.connect(gain);
  gain.connect(audioCtx.destination);
  osc.start();
  osc.stop(audioCtx.currentTime + 1);
}
```

## iOS Safari Rules (CRITICAL)
- Add BOTH click AND touchend handlers on all interactive elements
- cursor:pointer on all clickable non-button elements
- Verify file ends with </html> (no truncation!)
- Test that the star tones are short bell-like sounds, NOT sustained drones

## Stars to Include (minimum — add more if you want)
Here are verified Arabic star names with correct Arabic script:

1. Aldebaran (الدبران) — "The Follower" — Taurus — mag 0.87
2. Betelgeuse (يد الجوزاء) — "Hand of the Central One" — Orion — mag 0.42
3. Rigel (رجل الجوزاء) — "Foot of the Central One" — Orion — mag 0.13
4. Altair (الطائر) — "The Flying One" — Aquila — mag 0.77
5. Deneb (ذنب الدجاجة) — "Tail of the Hen" — Cygnus — mag 1.25
6. Vega (الواقع) — "The Falling/Landing" — Lyra — mag 0.03
7. Fomalhaut (فم الحوت) — "Mouth of the Fish" — Piscis Austrinus — mag 1.16
8. Achernar (آخر النهر) — "End of the River" — Eridanus — mag 0.46
9. Algol (رأس الغول) — "Head of the Demon" — Perseus — mag 2.12
10. Thuban (الثعبان) — "The Serpent" — Draco — mag 3.67
11. Zubenelgenubi (الزبن الجنوبي) — "Southern Claw" — Libra — mag 2.75
12. Rasalhague (رأس الحواء) — "Head of the Serpent Bearer" — Ophiuchus — mag 2.07
13. Markab (مركب) — "The Saddle" — Pegasus — mag 2.49
14. Scheat (ساق) — "The Shin" — Pegasus — mag 2.42
15. Mirfak (المرفق) — "The Elbow" — Perseus — mag 1.79
16. Algenib (الجنب) — "The Side/Flank" — Pegasus — mag 2.83
17. Dubhe (ظهر الدب الأكبر) — "Back of the Great Bear" — Ursa Major — mag 1.79
18. Mizar (المئزر) — "The Girdle/Waistband" — Ursa Major — mag 2.04
19. Alcor (الخوار) — "The Faint One" — Ursa Major — mag 3.99
20. Nashira (نشرة) — "Bearer of Good News" — Capricornus — mag 3.67

## Output
Create a single index.html file. Make it production-quality, beautiful, and fully functional on iOS Safari mobile. The starfield should feel alive. The tones should be audible and pleasant on phone speakers.
