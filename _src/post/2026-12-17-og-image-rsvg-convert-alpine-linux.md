# [Guide] Generate og:image from SVG with rsvg-convert on Alpine Linux

```
Date-published: 2026-12-17 16:30
Tags: #Guide
```

---

> **TL;DR:** Every post on my site shared one preview image. Now fzg, the shell script that builds this site, writes an SVG card per post with busybox awk and turns it into a PNG with rsvg-convert. It needs one package and no browser, and it makes a 1200x630 og:image plus a 1000x420 dev.to cover for every post.

## 0x01. THE PROBLEM

This site is built by fzg, a POSIX sh script on top of lowdown. Until today every page had the same line in its head, posts included:

```
<meta property="og:image" content="https://faustzero.one/img/og.png">
```

So every post I shared on LinkedIn or Telegram showed the same site card. The RustDesk fix and the password manager setup had identical previews. dev.to wants a cover per post too, and at a different size.

What I wanted: a card per post with its own title on it, made at build time, with tools already on my ThinkPad X13.

## 0x02. WHY NOT A HEADLESS BROWSER

The usual answer to "generate og images" is to render HTML and screenshot it: Puppeteer or Playwright driving Chrome, or Satori and Vercel OG on Node. They work, but each one brings Node or a whole browser into a build that is one shell script and lowdown.

SVG is plain text, so a shell script can write it. Something still has to turn it into a PNG, and librsvg ships a command for that:

```
doas apk add rsvg-convert
```

On Alpine it's one package from the main repos, and it installed without trouble.

## 0x03. DRAWING THE CARD

fzg now has a `cover()` function. It takes the output file, width, height, date, tag and title, prints an SVG with awk, and pipes it into `rsvg-convert -f png`. The card copies the look of the post list: black background, red rail, `# ./post/DATE ::`, the title in bold, the tag in brackets, and a footer with my mark, the site name and my name.

<img src="../img/cover/2026-12-16-rustdesk-display-server-tty-alpine-linux.png" alt="Share card for the RustDesk post: black background, red rail, ./post/2026-12-16, the title in three bold lines, [Linux], and a footer with an ASCII mountain, FAUSTZERO.ONE in red and Fauzi Ramadaniza" width="1200" height="630" loading="lazy" style="height:auto;border:1px solid #333">

The hard part is the title. SVG has no text wrapping, so you place every line yourself. The font is monospace, so every character has the same width, about 0.6 of the font size for JetBrains Mono. That makes the number of characters per line simple: the usable width divided by 0.6 times the font size. After that it's a plain word wrap:

```
function wrap(fs,   cpl, nw, w, i, ln) {
	cpl = int(tw / (fs * 0.6)); n = 0; ln = ""
	nw = split(t, w, " ")
	for (i = 1; i <= nw; i++) {
		while (length(w[i]) > cpl) {
			if (ln != "") { L[++n] = ln; ln = "" }
			L[++n] = substr(w[i], 1, cpl); w[i] = substr(w[i], cpl + 1)
		}
		if (ln == "") ln = w[i]
		else if (length(ln) + 1 + length(w[i]) <= cpl) ln = ln " " w[i]
		else { L[++n] = ln; ln = w[i] }
	}
	if (ln != "") L[++n] = ln
	return n * fs * 1.2 + 62 * k <= th
}
```

`wrap()` returns true when the lines, plus the tag under them, fit in the title area. The caller starts at the biggest size and steps down until they fit:

```
for (fs = 64 * k; fs > 30 * k; fs -= 4 * k) if (wrap(fs)) break
```

Short titles keep the big font and long ones shrink. A single word longer than a line gets cut across lines instead of running off the card.

Two smaller details:

- The title goes through an escape function first, because `&`, `<`, `>` and `"` break the XML. My RustDesk title has quotes in it, so this mattered on day one.
- `k` is the height divided by 630. Every position and size is written for 1200x630 and multiplied by `k`, so the same code draws the 1000x420 dev.to version.

<img src="../img/cover/dev.to/2026-10-30-bluetooth-earbuds-alpine-linux-bluetuith.png" alt="The 1000x420 dev.to cover for the Bluetooth post, with the title wrapped over three lines" width="1000" height="420" loading="lazy" style="height:auto;border:1px solid #333">

The awk on my laptop is busybox awk, nothing extra installed:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> readlink -f "$(command -v awk)"
/bin/busybox</div></div>

The font family in the SVG is `JetBrains Mono`, with DejaVu Sans Mono as the fallback. rsvg-convert finds fonts through fontconfig, so the card uses whatever `fc-list` knows. JetBrains Mono lives in `/usr/share/fonts/jetbrains-mono/` on my machine.

## 0x04. THE MARK TOOK THREE TRIES

The first card used the mountain polyline from the site's SVG logo. It looked fine, but it wasn't the mountain I see every day. That one is the ASCII ridge in my fastfetch config:

<img src="../img/2026-12-17-og-image/fastfetch.webp" alt="fastfetch on Alpine: an ASCII mountain ridge with a red left slope next to system info for fz1@x13, ThinkPad X13 Gen 1, dwm, st" width="760" height="272" loading="lazy" style="height:auto;border:1px solid #333">

So the second try drew that ridge as six lines of monospace text, the same characters fastfetch prints. Each line is a red `<tspan>` for the left slope and a white one for the rest, which is what `$1` and `$2` do in fastfetch. The `<text>` element needs `xml:space="preserve"`, or the leading spaces collapse and the ridge falls apart.

That version sat too close to the divider above it and to the bottom edge. The third try shrank the ridge font and moved the divider up. The ridge now has 27 px of space above it and 29 px below on the 1200x630 card.

## 0x05. WIRING IT INTO fzg

The cover step runs inside the post loop, right before fzg writes the page:

```
im=$SITE_URL/img/og.png
if [ "$cv" = 1 ]; then
	for sz in 1200x630:img/cover 1000x420:img/cover/dev.to; do
		o=${sz#*:}/$b.png; wh=${sz%:*}
		if [ ! -f "$o" ] || [ "$f" -nt "$o" ] || [ "$0" -nt "$o" ]; then
			cover "$o" "${wh%x*}" "${wh#*x}" "$d" "$c" "$t" || die "cover failed: $o"
		fi
	done
	im=$SITE_URL/img/cover/$b.png
fi
cu=$(sed -n 's/^Cover:[[:space:]]*//p' "$f" | head -n 1)
[ -n "$cu" ] && im=$SITE_URL/${cu#/}
```

What each part does:

- Every post gets two files: `img/cover/SLUG.png` for og:image and `img/cover/dev.to/SLUG.png` for dev.to.
- `-nt` means "newer than". A card is redrawn only when it's missing, when the post changed, or when fzg itself changed, so a layout edit redraws every card.
- A `Cover: img/x.png` line in a post's meta block replaces the og:image with a custom picture. I haven't needed it yet.
- `cv` is 0 when `rsvg-convert` isn't installed. The build then prints a warning and posts fall back to `og.png`. I haven't hit that path on my machine.
- In `_header.html` the og:image line is now `content="@IMG@"`, and `page()` fills it in. Pages that aren't posts keep `og.png`.

A cold build, with every card drawn from scratch:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~/Project/~faustzero1/faustzero.one $</span> rm -rf img/cover &amp;&amp; time ./fzg build
[fzg] 16 posts, 5 pages, atom.xml, sitemap.xml
real	0m 3.63s
user	0m 2.49s
sys	0m 1.32s
<span class="p">x13 ~/Project/~faustzero1/faustzero.one $</span> du -sh img/cover
1.2M	img/cover</div></div>

32 PNGs for 16 posts in 3.6 seconds on a Ryzen 7 PRO 4750U, 1.2 MB in total. Later builds only redraw cards for posts that changed.

## 0x06. dev.to COVERS

My dev.to mirrors are written for the Basic markdown editor, so the cover is one more line in the front matter:

```
cover_image: https://faustzero.one/img/cover/dev.to/SLUG.png
```

dev.to takes the image from that URL, so the file has to be live before I save the post there. I ship the site first and check the URL:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~/Project/~faustzero1/faustzero.one $</span> curl -sI https://faustzero.one/img/cover/dev.to/2026-12-16-rustdesk-display-server-tty-alpine-linux.png | head -1
HTTP/2 200</div></div>

A post first made in dev.to's Rich editor has no front matter. There I upload the PNG from `img/cover/dev.to/` with the cover button instead. That's how I swapped the covers on my five older dev.to posts.

## 0x07. CHECKING IT

The live page points at its own card:

<div class="fz-pane" style="margin:0 0 var(--space-2)"><div class="fz-pane-title">x13 (alpine host)</div><div class="fz-pane-body"><span class="p">x13 ~ $</span> curl -s https://faustzero.one/post/2026-12-16-rustdesk-display-server-tty-alpine-linux.html | grep og:image
&lt;meta property="og:image" content="https://faustzero.one/img/cover/2026-12-16-rustdesk-display-server-tty-alpine-linux.png"&gt;
&lt;meta property="og:image:width" content="1200"&gt;
&lt;meta property="og:image:height" content="630"&gt;</div></div>

And opengraph.xyz shows the preview the way a social site would:

<img src="../img/2026-12-17-og-image/opengraph.webp" alt="opengraph.xyz preview of the RustDesk post showing the new share card, with the meta-tag inspector at 0 errors, 5 warnings and 8 passed" width="1555" height="595" loading="lazy" style="height:auto;border:1px solid #333">

0 errors, 5 warnings. The warnings are about length (og:title at 80 characters, og:description at 156, page title at 90) and one that wants a call-to-action printed on the image. I'm keeping the length. My name is in every page title on purpose, and the description is the post's TL;DR. The call-to-action I'm skipping.

## References

- [The Open Graph protocol](https://ogp.me/)
- [librsvg (rsvg-convert)](https://gitlab.gnome.org/GNOME/librsvg)
- [dev.to editor guide](https://dev.to/p/editor_guide)
- [opengraph.xyz](https://www.opengraph.xyz)
- [fzg source](https://github.com/faustzero1/faustzero1.github.io/blob/master/fzg)

Keep Moving Forward.
