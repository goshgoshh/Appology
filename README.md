# For her 🤍

A little surprise website: her song plays, a sweet apology, a heart mini-game, and a "how much do I love you" quiz.

There are only **two files that matter** for the website to work:
- `index.html`  — the whole website (already done)
- `song.mp3`    — **you need to add this** (her song)

(`server.js` and the `.claude` folder are only for previewing on your computer — you can ignore them.)

---

## STEP 1 — Add the song (the most important step)

The website looks for a file called **`song.mp3`** sitting right next to `index.html`.

1. Get the song **"Meen Yesadak" by Dab3** as an MP3 file.
   - Easiest free way: open a site like **yt-dlp**, **y2mate**, or **ytmp3.cc**, paste the YouTube link of the song, and download it as **MP3**.
2. Rename that downloaded file to exactly: **`song.mp3`**  (all lowercase, no spaces).
3. Put it in this folder (`forher`), in the same place as `index.html`.

That's it. When the website opens and she taps the button, the song fades in. 🎧

> If you skip this step the website still works perfectly — it just won't have sound.

---

## STEP 2 — Put her name in (optional, takes 10 seconds)

If you want it more personal, open `index.html` in any text editor (even TextEdit),
find this near the bottom:

```js
const CONFIG = {
  herName: "",                // type her name here, e.g. "Noura"
  yourSignature: "Your guy"   // how you sign off
};
```

Type her name between the quotes and save. Leave it empty to keep the sweet default ("my love").

---

## STEP 3 — Put it online for free (Vercel — easiest)

You don't need to be technical. Drag-and-drop works:

1. Go to **https://vercel.com** and sign up (free) — easiest is "Continue with GitHub" or email.
2. After step 1 above, make sure this `forher` folder has **`index.html`** and **`song.mp3`** in it.
3. On Vercel, look for **"Add New… → Project"**, then choose the option to **deploy without Git / drag a folder**
   (Vercel also offers a tool at **https://vercel.com/new** — or you can install the helper below).

### The simplest reliable way (copy-paste these in Terminal):

```bash
# 1. install the Vercel tool (one time)
npm i -g vercel

# 2. go into the folder
cd ~/Desktop/forher

# 3. deploy — it will ask a few yes/no questions, just press Enter for the defaults
vercel
```

When it finishes it prints a link like `https://forher-xxxx.vercel.app` — **that's the link you send her.** 💌
Run `vercel --prod` if you want the final permanent link.

---

## Alternative — Render (also free)

1. Go to **https://render.com** and sign up.
2. Click **New → Static Site**.
3. Connect this folder (push it to GitHub first, or use their upload option).
4. Leave the build command empty, set the publish directory to `.` (a single dot), and deploy.

Vercel is faster and simpler for this, so use Render only if you prefer it.

---

## How it flows (so you know what she'll see)

1. A soft pink screen: **"Tap here, my love"** → she taps, the song starts.
2. Your apology about today.
3. A mini-game: she pops floating hearts to fill the love meter to 100%.
4. A cute quiz: "How much do I love you?" — every answer reassures her.
5. The finale: a big "I love you", reasons, and a promise to make it up. 🤍

Made with love. Good luck. ❤️
