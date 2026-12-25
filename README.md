# A Birthday Surprise for Cutie

A mobile-first React + Vite birthday experience using the five supplied portrait photos and the supplied collage. Photos remain local in `src/assets/images`; no analytics or backend are included.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```

## Personalise
Edit `src/config/siteConfig.js`:
- `girlfriendName`, `birthdayDate`, `pin`, `senderName`
- photo assignments in `photos`
- appreciation notes, quiz questions and letter

The current personal gate PIN is configured as `0428` and is not displayed in the page copy. This is a playful client-side gate, not security authentication.

## Photos and audio
Replace the files in `src/assets/images` or change imports in `siteConfig.js`. Add an audio file under `src/assets/audio` and wire a track in the music-player area if desired. The current music control is an intentional UI placeholder because no music file was supplied; it does not pretend to play audio.

## Deploy to Vercel
Import the folder/repository into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Included interactions
PIN gate, intro reveal, responsive photo gallery/lightbox, editable appreciation section, memory quiz, gift reveal, touch/mouse scratch card, expandable letter, live countdown, interactive candle cake, easter egg, replay navigation.
