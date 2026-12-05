# Kyenret's Personalised Bridesmaid Proposal Website

One website, 16 individual invitation pages, built with HTML, CSS and JavaScript.

## Personal invitation links

After publishing, share these links (replace `YOUR-SITE` with your deployed domain):

| Bridesmaid | Link suffix |
|---|---|
| Peret | `?to=peret` |
| Posco | `?to=posco` |
| Zummy | `?to=zummy` |
| Steph | `?to=steph` |
| Mwan | `?to=mwan` |
| Mimi | `?to=mimi` |
| Vivian | `?to=vivian` |
| Nenrit | `?to=nenrit` |
| Tong | `?to=tong` |
| Nanlop | `?to=nanlop` |
| Favor | `?to=favor` |
| Chinplang | `?to=chinplang` |
| Leyit | `?to=leyit` |
| Retyit | `?to=retyit` |
| Nenman | `?to=nenman` |
| Celine | `?to=celine` |

Example: `https://YOUR-SITE/?to=peret`

## Add the photographs

1. Open `assets/photos/`.
2. Add the bride-and-bridesmaid photo for each person.
3. Use these exact filenames: `peret.jpg`, `posco.jpg`, `zummy.jpg`, `steph.jpg`, `mwan.jpg`, `mimi.jpg`, `vivian.jpg`, `nenrit.jpg`, `tong.jpg`, `nanlop.jpg`, `favor.jpg`, `chinplang.jpg`, `leyit.jpg`, `retyit.jpg`, `nenman.jpg`, `celine.jpg`.
4. If an image is PNG or WebP, update that person's `photo` path in `bridesmaids.js`.
5. Use compressed images for faster mobile loading.

Edit each person's `message` and `caption` in `bridesmaids.js` to make it more personal.

## Confirm the wedding year

The confirmed wedding date is 3 April 2027. The countdown is configured to that date.

If the intended date is 3 April 2027, set:
`weddingDate: "2027-04-03T00:00:00"`

Only use 2027 if that is correct.

## WhatsApp group

The supplied WhatsApp invite link is already configured. Confirm it is active before sharing the site.

## Background music

The YouTube Music URL is a streaming webpage, not a direct audio file, so it cannot be used directly as the HTML audio source.

To use the existing audio control, add an audio file you have permission to use under `assets/music/`, then set:
`musicFile: "assets/music/your-song.mp3"`

Alternatively, the page can be adapted to embed a YouTube player. Playback is subject to YouTube availability and browser interaction rules. Do not download or redistribute copyrighted music without permission. Browsers generally require visitors to press Play.

## Preview and deploy

Open `index.html` locally or use VS Code Live Server. Publish the folder as a static site using Netlify or GitHub Pages.

## Acceptance tracking

The current version reveals the WhatsApp group link after YES but does not record who accepted. Central response tracking requires a small backend or form endpoint.


## Website format

This is a simple invitation website, not a dashboard. Each bridesmaid receives a personal link that opens her own invitation. There is no admin dashboard or response-tracking panel.
