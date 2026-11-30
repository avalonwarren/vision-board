# Vision Board

A playful, interactive virtual vision board. An easy way to visualize and organize your goals, turning them into something you'll actually want to look at. Drag, decorate, and add your own photos.

**Try it live:** https://avalonwarren.github.io/vision-board/

## What you can do

- **Add cards** with a goal, an emoji, and a paper color, then drag them anywhere on the board.
- **Add your own photos** by uploading, dragging files onto the board, or pasting an image.
- **Search for photos** without leaving the page. Results come from Openverse, a free index of openly licensed images.
- **Crop and style every photo.** Choose a crop shape (square, 4:5, 3:4, 4:3, wide, or free), rotate, flip, apply a filter, adjust brightness, contrast, and color, and pick a frame (polaroid, clean, or round).
- **Make the board yours.** Rename the title to anything, edit any card's text, and pick a board background color or a custom one.
- **Get inspired.** *Inspire me* drops in a random goal idea, *Shuffle* rearranges everything, and *Manifest it* sets off confetti and an affirmation.
- **Share your board** as an image. Use your device's share menu, copy it to paste anywhere, or save it as a PNG.

Your board saves automatically in your browser, and it follows your light or dark mode setting. There's no account, no sign-up, and nothing to install.

## How to use it

1. Type a goal, pick an emoji and a color, and click **Add card**.
2. Click **Add images** or **Search photos** to bring in pictures. You can also drop or paste an image right onto the board.
3. Drag cards by their emoji or photo to arrange them. Hover over a photo and click the pencil to crop and style it.
4. Click the title to rename your board, and use the **Board** swatches to change the background.
5. Click **Share** when you're ready to show it off.

## Run it yourself

This is a single HTML file with no build step. Download `index.html` and open it in any modern browser. Photo search needs an internet connection.

To host your own copy, fork this repo and turn on **GitHub Pages** under **Settings > Pages**.

## Good to know

- **Your board stays on your device.** Cards and photos are stored in your browser's local storage and are never uploaded anywhere. Clearing your browser data or switching browsers or devices means starting a fresh board.
- **Storage is limited.** Photos are resized to keep things light, but a very large board may eventually fill your browser's storage. If it does, you'll see a message. Removing a few images frees up space.
- **Photo search credits.** Photos from search are openly licensed, but some require credit to the creator if you share your board publicly.

## Built with

Plain HTML, CSS, and JavaScript. No frameworks or dependencies. Fonts are Bricolage Grotesque and Caveat from Google Fonts, and photo search uses the [Openverse API](https://api.openverse.org/).
