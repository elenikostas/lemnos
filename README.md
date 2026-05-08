# Villa Laguna · Lemnos

Guidebook for guests staying at Villa Laguna in Palio Pedino, Lemnos.

**Live site:** https://elenikostas.github.io/lemnos/

The site is a single `index.html` file. Four languages (EN/EL/FR/ES), a photo gallery, restaurant recommendations, and a contact form for booking enquiries.

## Editing

Open `index.html` in any text editor. Most things to edit live in the `<script>` block near the bottom — the `T` object holds all the text in all four languages, and `GALLERY` holds the photo IDs.

## Contact form

The form posts to FormSubmit.co. The first time someone submits it, FormSubmit emails the owner asking to activate the form. Click the link once and every future submission lands in the inbox automatically.

## Photos

The 8 gallery photos are pulled from a public Google Drive folder. If you ever change the folder's sharing permissions, the photos will stop loading. To make them permanent, move the photos into this repo under a `/photos/` folder and update the `GALLERY` array.
