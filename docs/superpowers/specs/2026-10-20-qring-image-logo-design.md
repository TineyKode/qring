# QRing image logo

Date: 2026-10-20

QRing encodes text. A photo does not fit in a QR code (about 3 KB at the top of the spec, and less when error correction is high). This design adds the picture as a center logo. An online image also supplies the link that a scan opens. A local image is remembered by the extension and drawn in the center. The code still encodes the link or text in the box.

## Outcomes

- Right-click, drop, or paste an image that has an `http` or `https` address. That address replaces the text box. The same picture is drawn in the center. A scan opens the picture, and the phone can save it from the browser.
- Add a file from disk with the file picker, or drop or paste image bytes that have no public address. The extension stores a resized copy and draws it in the center. The text box is left as it is. The logo remains the next time the popup opens, until the user clears it. Download PNG, Download SVG, and Copy include the picture.
- A scan of a local-image code does not receive the file.
- While a logo is showing, error correction is High so the covered modules still scan.
- If the box is empty and the only addition is a local image, QRing does not draw a code. It asks for a link or some text. The image stays in the center.
- If an online image cannot be fetched, the link is still encoded and the logo is skipped.
- A `blob:` address cannot be read after the page is left. QRing tells the user to save the file and add it from disk. It does not put the `blob:` URL in the box.

## Rejected alternatives

- Embedding a shrunk photo as a `data:` URL. Only a tiny image fits, and most phone cameras show a long text string instead of a picture.
- Trying the embed and falling back to a logo when the file is too big. A scan would then do different things depending on file size.

## Where the image comes from

| Action | Kind | Text box | Logo |
| --- | --- | --- | --- |
| Right-click "QR code for this image's URL" and `src` is `http:` or `https:` | online | set to that URL | fetch and store |
| Right-click image and `src` is `data:` | local | unchanged (keep the usual tab default if the box was empty) | resize and store |
| Right-click image and `src` is `blob:` | rejected | unchanged | unchanged |
| Right-click link, selection, or page | text | set to that payload, as today | unchanged |
| File picker, or drop/paste of an image file with no `http(s)` URL | local | unchanged | resize and store |
| Drop or paste that has both an image file and an `http(s)` URL | online | set to that URL | fetch and store |
| Typing or pasting plain text, including a pasted URL with no image bytes | text | existing textarea behavior | unchanged |

The first image is used when several files are dropped. Non-image files are ignored.

Plain text pasted into the textarea never starts a fetch. Only an image transfer or the image context menu loads a logo.

## Logo geometry

Pure function, no DOM. Inputs are the module count, the cell size in pixels, and the quiet-zone margin in modules.

- Image side is `max(3, round(moduleCount * 0.18))` modules.
- White pad is 1 module on every side.
- The pad square is centered on the module grid, then offset by the quiet zone.
- If the pad square is taller than `moduleCount - 16`, shrink the image side until it fits. That keeps the logo off the 7-module finder patterns and their separator.
- Draw order: white QR background, black modules, white pad, image scaled to the image square.

Preview uses margin 0, as today. PNG, SVG, and copy use margin 4, as today. The same layout function serves both.

## Storage and network

- `chrome.storage.local` key `logo`: a PNG data URL. Before saving, draw the source so the long edge is at most 256 pixels and encode `image/png`. PNG keeps a transparent logo intact. A 256 pixel PNG stays well under the 5 MB local quota.
- `chrome.storage.session` pending payload becomes `{ pending: string, pendingKind: "image" | "link" | "text" | "page" }`. A missing `pendingKind` means text, so an older session value still loads.
- Online bytes are fetched from the popup with `fetch`. The manifest gains `"host_permissions": ["http://*/*", "https://*/*"]`. The extension needs the pixels for the canvas. A normal page fetch fails when the image has no CORS header, and a tainted canvas cannot be copied or downloaded.
- Each load uses a generation counter. A slower response must not replace a newer logo.
- Clear removes the `logo` key and the thumbnail.

`data:` sources skip the network and go through the same 256 pixel resize. They are not written into the text box.

## Popup behavior

- Header control: **Add image**, opening `<input type="file" accept="image/*">`.
- The popup body accepts drag-and-drop and paste of images.
- When `logo` is set, show a small thumbnail and a **Clear** control.
- The error-correction `<select>` is set to High and disabled while a logo is set. Remember the previous value and restore it when the logo is cleared.
- Changing the text, including **Use this tab**, does not clear the logo. Only **Clear** does.
- Under the select, when a logo is set, show: "High while a logo is showing".
- `build` uses `"H"` whenever a logo is set, and the select's value otherwise.
- Empty text still draws no code. If a logo is set, the status line reads: "Add a link or some text. The image stays in the center."
- Fetch failure status: "Couldn't load the image for the logo." The text box still has the URL. This code is drawn with no logo. `chrome.storage.local` is not updated and is not cleared. The popup does not put the previously stored picture on a code that now encodes a different URL. The next time the popup opens, the stored logo loads again as usual. A stale failed fetch (an older generation) is ignored.
- `blob:` status: "This image is not a normal link. Save it and add it from disk."
- Local save status: "Image saved for the logo."
- Existing status lines stay: Saved PNG, Saved SVG, Copied image to clipboard, Copy failed, Too long for a QR code.
- Forcing High can push a long text over the capacity limit. The existing "Too long for a QR code" warning covers that case.

## Drawing

- Canvas export (`pngBlob`, preview, copy) draws the logo after the modules, using the layout function.
- SVG export adds a white rectangle and an `<image href="...">` in the same module coordinates as the path. The href is the stored PNG data URL, so the file is self-contained.
- Preview, PNG, SVG, and copy all show the same logo. There is no logo-free export.

## Files

- `manifest.json` - version `1.1.0`, host permissions above, description mentions a center logo.
- `popup.html` - Add image, hidden file input, thumbnail, clear control, ECC note.
- `popup.css` - thumbnail row and drop affordance, using the existing variables.
- `popup.js` - wire input, persist, fetch, and pass the logo into draw and export.
- `background.js` - write `pendingKind` with the payload.
- `logo.js` - pure helpers: classify a transfer, detect `http(s)` and `blob:`, compute the logo box.
- `logo.test.js` - node assertions for those helpers.
- `README.md` - document online versus local images, the High lock, and `node logo.test.js` in the check block.

`qrcode.js` stays vendored and unchanged.

## Tests

`logo.test.js` runs under `node logo.test.js` and asserts:

- An `http` or `https` URL plus an image file classifies as online.
- An image file with no `http(s)` URL classifies as local.
- Plain text classifies as text.
- `blob:` is rejected and is not fetchable.
- `http:` and `https:` are fetchable. `data:` and `blob:` are not.
- For 21 modules, cell 10, margin 0: unshrunk image side is `round(21 * 0.18)` = 4, pad would be 6, and `21 - 16` = 5, so the image side shrinks to 3 and the pad side is 5. The pad starts at module 8 and does not cover a finder.
- For 177 modules, the image side is `round(177 * 0.18)` = 32, the pad side is 34, and the pad is centered. No shrink.

Manual check after load-unpacked: right-click an online image, drop a local PNG, clear the logo, download PNG and SVG, and confirm a short link still scans with the logo covered at High.

## Limits

- No server and no account. QRing does not upload the picture.
- Local bytes are not part of the QR payload.
- `blob:` images on a page are not readable from the popup.
- Host access is broad because image hosts are arbitrary. This extension is installed unpacked.
