# Gil Creque’s Digital Garden for Micro.blog

A Hugo theme for `gilcreque.blog`, adapted from the light and dark palettes, monospace typography, and garden artwork at `gil.dev`. The home page shows a chronological timeline with the full text of titled and untitled posts. The theme uses your Micro.blog title, navigation, and about text, along with the bundled avatar.

## Install on Micro.blog

1. In **Posts → Design**, select **Blank** and set the Hugo version to **0.117**.
2. Under **Edit Custom Themes → New Plug-in**, enter `https://github.com/gildotdev/gilcreque.blog` and choose the blog to apply it to. The plug-in importer publishes the bundled static files.
3. To pull in later updates, open the plug-in under **Edit Custom Themes** and use its GitHub sync button.

The theme uses the Blank design’s feed, archive, photos, and publishing templates.

## Bundled assets

`static/digital-garden/` contains the Departure Mono webfonts and SIL Open Font License, the garden banner in WebP, and the avatar and favicon in PNG. Hugo serves these files from the blog itself. Images attached to posts still use their original URLs.

Body text uses Dank Mono when available and falls back to Departure Mono. Headings and code use Departure Mono. To serve your licensed Dank Mono webfonts, add `@font-face` rules for the regular and italic files in your blog’s custom CSS, with the family name `Dank Mono` and the URLs where you host them. Local Dank Mono OpenType files are ignored by Git. [Dank Mono licensing](https://philpl.gumroad.com/l/dank-mono).
