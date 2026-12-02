# Will You Be My Valentine? (yes or no website template)

A single HTML file that asks "Will you be my Valentine?" with a Yes button and a No button that runs away.

**Live demo:** https://tianmingai.github.io/will-you-be-my-valentine-template/

## Use it

1. Download `index.html`.
2. Open it in any text editor and change the two names near the top:

   ```
   const CARD = { to: "Sam", from: "Alex" };
   ```

3. Put the file anywhere that hosts a web page (GitHub Pages, Netlify, Cloudflare Pages, your own site) and send the link.

## What it does

- No dodges your pointer or your tap, and stays inside the card.
- Yes grows a little every time someone taps No.
- After three taps on No (or six dodges with a mouse), a plain "Not this time" appears, so nobody is trapped.
- The template loads no analytics and no third-party scripts. No dependencies, no build step. One file.

## What it doesn't do

It can't put a name on the card without editing the file, and it can't tell you whether they opened it or what they answered.

If you want those two things without code, the hosted version is free: https://valentineyesorno.com/?s=gh

## License

MIT. Use it, change it, send it to someone.
