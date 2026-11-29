Eren Güneş - game portfolio (static website)

Folder contents
  index.html   the whole page (layout, styles, script and the list of games)
  assets/      gameplay videos, posters, store icons, pixel-art sprite, favicon

Publish: drag this whole folder onto https://app.netlify.com/drop
Update later: change the files, then drag the folder onto your site's Deploys page in Netlify.

Editing games: in index.html, find <script type="application/json" id="state">.
Each game is one entry: title, genre, tagline, play (Google Play link), appstore,
note, icon, video, poster, section ("studio" or "personal"). Put new images or
videos in assets/ and refer to them as "assets/your-file.mp4".
