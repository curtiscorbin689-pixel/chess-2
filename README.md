# Boardroom

A browser-based chess position editor and Stockfish analyzer with a live camera reference. Camera frames remain on the device; piece recognition is manual, using the editable board.

## Run locally

```sh
npm install
npm run dev
```

Open the local URL in a modern browser. Camera access requires `localhost` or HTTPS. Choose a piece and tap its square to edit the board, select which color is to move, then choose **Find best move**.

## Use on iPhone

The published build is hosted at `https://curtiscorbin689-pixel.github.io/chess-2/`. Only the production site files are published; the app source remains in the separate source project.

On iPhone, open the HTTPS URL in Safari, allow camera access, and use **Share → Add to Home Screen** to install Boardroom. The position editor and Stockfish run on the device. Once loaded, the app and engine are cached for offline use. The camera is a live/photo reference only; it does not recognize chess pieces automatically. On a narrow screen, the **Find best move** button stays fixed above the iPhone's bottom safe area.

The Stockfish 19 lite single-threaded WebAssembly engine is copied from the npm package into the public build assets before development and production builds. Its GPL-3.0 license is included at `public/engine/Copying.txt`.
