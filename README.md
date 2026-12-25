# Vansh Enclave

[Open the residence preview](https://sagarpkhandwani.github.io/vansh-enclave/)

Explore a 3 BHK apartment with a 2 minute 49 second film and an interactive WebGL walkthrough. The interiors and outdoor views are architectural visualizations.

## Running locally

Serve this directory with `python3 -m http.server 8000 --bind 127.0.0.1` and visit [localhost](http://127.0.0.1:8000/). The video player uses HLS over HTTP. Keep the media and vendor folders alongside both HTML files.

## Site contents

- `index.html` contains the homepage, gallery and chapter player.
- `tour.html` loads the interactive apartment on demand.
- `media/` contains the 4K and 1080p streams.
- `vendor/` includes hls.js 1.7.5 and its license.

The model uses Three.js and assets from [Poly Haven](https://polyhaven.com/).
