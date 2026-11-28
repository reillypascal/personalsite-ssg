---
title: Reilly Spitzfaden, Composer | Code
description: My code, including sound design tools, VST/AU plugin programming, and web development
layout: toclayout.liquid
---

<link rel="stylesheet" type="text/css" href="/styles/onecolumn.css" />
<link rel="stylesheet" type="text/css" href="/styles/code/prism-perf-custom.css" />
<link rel="stylesheet" type="text/css" href="/styles/code/code-tweaks.css" />

<h2 id="plugins" class="sectionHeader">Plugins</h2>

<article>

### [RS Algorithmic Verb](https://github.com/reillypascal/RSAlgorithmicVerb)

Retro algorithmic reverb plugin in [JUCE](https://juce.com/) with multiple algorithms (including emulations of classic hardware) and more to come.

Includes plate and hall reverbs from Dattorro; Gardner's 1992 room reverbs; 4 feedback delay network reverbs using the "[FDN Toolbox](https://www.researchgate.net/publication/344467473_FDNTB_The_Feedback_Delay_Network_Toolbox)"; and two experimental/special-effect reverbs. Recently updated for code clarity and maintainability.

</article>

<article>

### [RS Broken Media](https://github.com/reillypascal/RSBrokenMedia)

Stereo glitch plugin that records a buffer of recent audio and mangles it, giving tape-warping effects, CD skips, bitcrushing, cell phone codecs, and more.

</article>

<article>

### [RS Telecom](https://github.com/reillypascal/RSTelecom)

Lo-fi plugin with options of various telecommunications codecs including Mu-Law and A-Law 8-bit, and GSM 06.10. Work in progress — more codecs and glitching effects coming soon.

</article>

<h2 id="cli-tools" class="sectionHeader">Command-Line Tools</h2>

<article>

### [data2audio](https://codeberg.org/reillypascal/data2audio)

Rust CLI tool to import a folder of files, convert to audio, and normalize/filter out sub-audible frequencies. Processes files in parallel (using `rayon`), so it's extremely fast even with large batches of files.</p>

This is the same process described in [this post](/posts/2025/01/databending-part-1/), but automated to be much less time-consuming.

</article>

<article>

### [mp3glitch](https://codeberg.org/reillypascal/mp3glitch)

Python CLI tool for glitching MP3s, creating interesting sounds for music production. Includes many options to shape glitching amount, character, and timbre.

The mechanics behind this are described in [this post](/posts/2025/02/databending-part-2/), and I discuss using Python to do the glitching in [this post](/posts/2025/04/databending-part-3/).

</article>

<article>

### [notegraph](https://codeberg.org/reillypascal/notegraph/)

Python CLI tool to generate and manipulate graphs of links in a PKM/Obsidian-style notebook.

</article>

<h2 id="maxmsp" class="sectionHeader">Max/MSP Tools and Externals</h2>

<article>

### [rs.max](https://github.com/reillypascal/rs.max/)

\[rs.file2sig~\]: import any file as raw binary data and play this data back as a control signal for synthesizing [PSK](https://en.wikipedia.org/wiki/Phase-shift_keying) (phase-shift keying)/ASK/FSK/etc. telecommunications signals. See [Nathan Ho's post](https://nathan.ho.name/posts/dm-synthesis/) on using digital modulation modes for synthesis to hear the kinds of sounds this produces.

### [rs.reverb](https://codeberg.org/reillypascal/rs.reverb)

A collection of Max/MSP algorithmic reverb abstractions, based on classic DSP papers and software.

</article>

<h2 id="devtools" class="sectionHeader">Dev Tools</h2>

<article>

### [algorave.nvim](https://codeberg.org/reillypascal/algorave.nvim)

A Neovim REPL plugin, primarily aimed at musical live-coding, or “algorave” performances, but flexible enough to cover other use cases.

</article>

<h2 id="grimoire" class="sectionHeader">Grimoire</h2>

A [grimoire](https://en.wikipedia.org/wiki/Grimoire) is a book of spells or incantations. This one is my place to keep shell scripts and other short snippets of code I find useful.

<article>

### Neovim

I do most of my coding/text editing in the Neovim text editor. Here are my [dotfiles/configuration files](https://codeberg.org/reillypascal/nvim) for it.

#### Edit Lilypond Files

Neovim's remote plugins API makes it easy to use the [`python-ly`](https://python-ly.readthedocs.io/en/latest/) library to edit Lilypond files. In [`rplugin/python3/`](https://codeberg.org/reillypascal/nvim/src/branch/main/rplugin/python3) I have `:Transpose` and `:Rhythm` commands that easily transpose and manipulate rhythm in place in a Lilypond file.

{%- comment %} #### Updating Treesitter

With the `nvim-treesitter` plugin being archived as of April 3, 2026, I wanted a simple DIY way to manage my Tree-Sitter parsers/queries. I have [this Python script](https://codeberg.org/reillypascal/nvim/src/branch/main/tsup.py), which downloads and builds the parsers, and moves them to `~/.local/share/nvim/site/`, which is the same location `nvim-treesitter` did. That and the Lua code below to start Tree-Sitter running seems to be plenty for my needs.

```lua
vim.api.nvim_create_autocmd({ "BufEnter", "BufWinEnter" }, {
	pattern = { "*" },
	callback = function()
		pcall(vim.treesitter.start)
	end,
	desc = "Auto-enable treesitter",
})
```

</article>

<article>

### Watch Lilypond Output and Open

[This Python script](https://codeberg.org/reillypascal/forget/src/commit/22ff2db95082abb8f683e39e2d1e09d7fd322525/pipe.py) and [this Bash script](https://codeberg.org/reillypascal/forget/src/commit/22ff2db95082abb8f683e39e2d1e09d7fd322525/watch) allow me to watch the MIDI and PDF files generated from Lilypond and open them in Audacity and the default viewer, respectively every time they change.

</article>

<article>

### Make New Post

This [script](https://github.com/reillypascal/personalsite-ssg/blob/main/post) generates a new post file with the correct file name, directory, title, description, and date. Run `./post "<post-title>" "<post-description>"` from the root folder to use, and optionally use `-d` flag to set a date (YYYY-MM-DD) in the future. A similar [script](https://github.com/reillypascal/personalsite-ssg/blob/main/interaction) will create an [interaction](/interactions) post (e.g., likes, RSVPs, etc.), with flags for different types of interaction.

```sh
#!/usr/bin/env bash

isodate=$(date +"%Y-%m-%dT%H:%M:%S%z")
year=$(date +"%Y")
month=$(date +"%m")

while getopts ":d" option; do
	case "${option}" in
	d)
		isodate="${2}T12:30:00$(date +%z)"
		year=$(echo "${isodate}" | cut -c1-4)
		month=$(echo "${isodate}" | cut -c6-7)
		;;
	*)
		echo "Error: invalid flag ${option}"
		;;
	esac
	shift $((OPTIND))
done

if [ ${1+x} ]; then
	name=$1
else
	name="Post"
fi

if [ ${2+x} ]; then
	description=$2
else
	description=""
fi

# tr replace first w/ second; -c means "complement", -d "delete", -s "squeeze repeats"
slug=$(echo "$name" | tr '[:upper:]' '[:lower:]' | tr -cd '[:alnum:] ' | tr -s " " "-")

# -p: make intermediate directories and don't complain if the full path already exists
mkdir -p "pages/posts/$year/$month"

fullpath=pages/posts/$year/$month/$slug.md

cat >>"$fullpath" <<EOF
---
title: "$name"
description: $description
fedi_url: 
og_image: 
og_image_width: 
og_image_height: 
og_image_alt: 
date: $isodate
tags:
  - post
post_series: 
draft: true
indienews: true
---

<link rel="stylesheet" type="text/css" href="/styles/notes-photos.css">

<link rel="stylesheet" type="text/css" href="/styles/code/prism-perf-custom.css" />
<link rel="stylesheet" type="text/css" href="/styles/code/code-tweaks.css" />
EOF
```

</article>{%- endcomment %}

<article>

### Send Webmentions

Send webmentions from your page to a URL it mentions.

```sh
#!/usr/bin/env bash

source_url="$1"
target_url="$2"
endpoint_url=$(curl -i -s "$target_url" | grep 'rel="webmention"' | grep -o -E 'https?://[^ ">]+' | sort | uniq)
curl -i -d "source=$source_url&target=$target_url" "$endpoint_url"
```

</article>

<article>

### Filter Webmentions

This [Python script](https://github.com/reillypascal/personalsite-ssg/blob/main/webmentions.py) gets my webmentions, filters out all mentions received over Bridgy (which I use to pull in Mastodon/Bluesky interactions as webmentions), and writes the rest to a file `webmentions.json`. This is nice because non-Mastodon/Bluesky webmentions are much more interesting to me, but they're much more rare than social media interactions, and tend to get lost in the shuffle. I run `./webmentions.py` from my root folder to get the mentions, after which they can be viewed by opening `webmentions.json` in an editor.

</article>

<article>

### Tea/Coffee Timer

I love tea (my favorite is Bigelow's Vanilla Chai) and I prefer it steeped for a precise length of time. However, I find alarms extremely irritating, with the worst part being that many of them keep going until you turn them off. This script lets me type e.g., `timer 4m` to get a timer that chimes once and then stops.

This uses the `pv` utility (which visualizes data in a pipe) and either `afplay` (macOS) or the SoX `play` command (platform-agnostic) to play the audio. `pv` is commonly installed by default on Linux, and can be installed via Homebrew on Mac, and SoX will need to be installed on either.

<div class="code-file">timer</div>

```sh
#!/usr/bin/env bash

if [ ${1+x} ]; then
	time=$1
else
	time="4m"
fi

printf "Setting timer for %s\n" "$time"

sleep "$time" | pv -t && {
	printf "Timer finished!\n"

	if [[ "$OSTYPE" == "linux-gnu"* ]]; then
		play "/usr/share/sounds/gnome/default/alerts/string.ogg"
	elif [[ "$OSTYPE" == "darwin"* ]]; then
		afplay "/System/Library/Sounds/Glass.aiff"
	fi
}
```

</article>

{%- comment %}<article>

### Format Images for Website

This line is what I use to apply EXIF rotation data to photos from my phone, resize them, and convert to .webp for use on my website. It uses [jhead](https://www.sentex.ca/~mwandel/jhead/), [imagemagick](https://imagemagick.org/index.php), and `zsh`.

```sh
jhead -autorot *.jpg && for file in ./**/*(.); magick $file -quality 65 -resize 35% ${file%.*}.webp
```

</article> {%- endcomment %}
