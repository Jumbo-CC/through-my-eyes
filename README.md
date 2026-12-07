# Through my eyes

An empathy-oriented binocular vision simulator. Upload an image, enter both eyes' glasses prescriptions, and compare the camera's image to an approximate representation of uncorrected vision.

## Run
Open `index.html` in a JavaScript-enabled browser or serve the folder using `python3 -m http.server 8000` and open `http://localhost:8000`. No dependencies, backend, or image uploads to a server.

## Publish to GitHub Pages
Create a public repository named `through-my-eyes`. Upload `index.html` and `README.md` to the main branch. In Settings → Pages, choose Deploy from a branch, main, / (root), and Save. Use the URL GitHub Pages reports once deployed.

## Limits
Not a clinical simulation or eye test. Depth is estimated using image position, not an AI depth model. Camera field of view, lighting, accommodation and binocular blending are approximate. HEIC support depends on browser decoding; JPEG/PNG are recommended. Photos are processed in the browser; no analytics or remote uploads. Test on real iOS Safari before public release.