---
extends: _layouts.case-study
section: content
title: 'HandyWeb: 100+ Free Online Tools That Run in Your Browser'
description: 'HandyWeb is a free, open source set of 100+ online tools in Persian (Farsi) and English. No sign-up and no uploads: every tool runs in your browser.'
contactHeading: 'Got something like this?'
contactIntro: "Describe it in a paragraph. You'll get a straight answer about whether I'm the right person for it, including the times when I'm not."
published: true
sample: false
kind: 'open-source'
client: 'My Own Product'
clientUrl: 
liveUrl: 'https://handyweb.ir'
sector: 'Online tools, privacy'
year: '2026 to Present'
# The sort key for /work/. An integer, never rendered.
launchYear: 2026
duration: 'Version 1.0 released in 2026, with more tools on the way'
summary: 'Compress a photo, merge two PDFs, clean up some JSON, turn a Jalali date into a Gregorian one. They''re small jobs, yet most sites that do them want your file on their server, an account, or your patience with a wall of ads. [HandyWeb](https://handyweb.ir) is a set of more than 100 free online tools that do all of it right in your browser. You don''t sign up, and nothing you type or open leaves your device. I built it first for Persian (Farsi) speakers in Iran, who often can''t reach the popular foreign tools at all, and every page works in English too. It''s open source under the Apache 2.0 license, and I designed and built all of it myself.'
role: 'All of it. The product decisions, the design, every tool, the translations, the tests, the release pipeline, and the documentation.'
problem: 'If you live in Iran, everyday web tools disappear on you all the time. Some foreign services block Iranian visitors because of sanctions. Others are filtered, painfully slow, or want a foreign credit card as soon as you outgrow the free tier. When the internet shuts down, they all go dark at once. The local sites that fill the gap tend to be thin, packed with ads, and vague about what happens to your files. And those files are personal: a scanned ID card, a signed contract, a pay slip. Persian text has its own problems that global tools never fixed. Type on an Arabic keyboard layout and you get Arabic ي and ك mixed in with Persian ی and ک, which breaks search and sorting. Half-spaces go missing, digits show up in three different scripts, and dates run on the Jalali (Persian) calendar. I wanted one place that handles all of that, keeps working when the international internet doesn''t, and never asks anyone to trust me with their files. It comes from the same place as [WBCP](https://hesamrad.com/work/wbcp/) and [nw](https://hesamrad.com/work/nwrk/): tools built to hold up for people in Iran when the connection gets bad.'
constraints:
    - "Nothing leaves the device. Every tool does its work in the browser, whether it's an image, a PDF, a hash, or a password. If a tool needs a server, it doesn't ship."
    - "Persian first, English too. Persian is the default and reads right to left. Every page, label, and error message exists in both languages, and code, hashes, and URLs stay left to right inside Persian text."
    - "Fast on a weak connection. A lot of people in Iran browse on slow or patchy mobile data, so a page should never load code for tools you aren't using."
    - "No server to run. A static site costs almost nothing to host, gives attackers very little to work with, and can move to a host inside Iran quickly."
    - "One person maintains it. More than 100 tools is more than 100 things that can break, so the tests have to catch problems before visitors do."
built:
    - "More than 100 tools in ten categories: text, Persian, encoding, hashing and cryptography, developer, images, PDF, QR codes and barcodes, calculators, and network."
    - "Persian (Farsi) tools for the problems global tools ignore. The [Persian text normalizer](https://handyweb.ir/en/tools/persian-normalizer/) swaps Arabic ي and ك for the Persian letters, strips stretched letters, converts digits, and shows you every change before you copy. There's also a [half-space (ZWNJ) fixer](https://handyweb.ir/en/tools/zwnj-fixer/), a punctuation fixer, a text direction fixer, a number to Persian words converter, and a [Jalali to Gregorian date converter](https://handyweb.ir/en/tools/jalali-converter/)."
    - "Image tools that never upload anything. The [image compressor](https://handyweb.ir/en/tools/image-compressor/) shrinks photos on your device, and other tools resize, crop, rotate, convert, blur, watermark, strip hidden metadata, and make favicons."
    - "PDF tools that run on your own machine. [Merge PDFs](https://handyweb.ir/en/tools/pdf-merge/), compress them, reorder pages, add a watermark, edit metadata, pull out the text, or turn pages into images and back."
    - "Developer tools for everyday work: JSON, YAML, XML, and SQL formatters, a JWT decoder, a regex tester, a cron parser, a JSON schema validator, and more."
    - "Security tools: a password generator, a password strength checker, TOTP codes, HMAC, SHA-256 hashes for text and files, and text encryption with a password, all built on the browser's Web Crypto API."
    - "QR codes and barcodes. Make a [QR code](https://handyweb.ir/en/tools/qr-generator/) or a barcode, or read one. For QR codes you can change later and track scans, the tool points to [Peyvand](https://hesamrad.com/work/peyvand-internet-assistant/)."
    - "A search box that understands Persian. Arabic ي and ك match their Persian forms, and Persian, Arabic, and Latin digits match each other. Press / or Ctrl+K on any page to use it."
    - "Offline use. HandyWeb installs like an app. Open a tool once and it keeps working with no connection at all, and in Iran that's often exactly when people need it."
    - "A \"Report a problem\" link on every tool. It opens a GitHub issue with the tool name and version filled in, and never with your input."
decisions:
    - choice: 'Prove the Privacy Claim With Tests'
      why: 'Any site can say "we don''t store your files." HandyWeb has a test that opens every tool in both languages, runs it with sample input, and fails the build if a single request goes to another site, or if the input or result shows up in any request or in browser storage. A strict Content Security Policy blocks outside scripts, fonts, and requests on top of that. There are no analytics and no trackers. The only things the site stores are your theme and your language.'
      cost: 'I can''t use any outside service, ever. No hosted fonts, no error tracking, no analytics, no convenient third-party widget.'
    - choice: 'No Analytics at All'
      why: 'Analytics would mean a third party sees which tools people use and when. For a site that promises your data stays put, that would be a contradiction. The list of popular tools on the home page is chosen by hand.'
      cost: 'I have no idea how many people use HandyWeb or which tools they like. The only signals I get are GitHub stars and the problem reports people choose to send.'
    - choice: 'Each Page Loads Only Its Own Tool'
      why: 'The build has strict size limits, and CI fails when a page goes over them: 15 KB of start JavaScript on a page without a tool, 90 KB on a tool page, and 60 KB for each tool (compressed). Heavy libraries such as the PDF engine load only when you open a PDF. The tool screen is drawn into the HTML at build time, so the page doesn''t jump when the code arrives.'
      cost: 'A few tools can''t fit. A PDF writer alone is about 250 KB, and the full password dictionary is about 860 KB. Each of those got its own approved limit, and loads only on the page that needs it.'
    - choice: 'Persian as the Default Language'
      why: 'The site opens in Persian. Layout rules use logical directions (start and end, never left and right), and a check stops anything else, so both languages share one design. The fonts are self-hosted, and the fallback fonts are tuned to the same size, so the text barely moves when the real font loads.'
      cost: 'Every string is written twice, and every tool is tested in both directions. A new tool takes longer to ship.'
    - choice: 'Every Tool in Its Own Folder'
      why: 'Each tool lives in one folder with its description, logic, tests, screen, and translations. A registry check fails the build when something is missing, such as a search title that''s too long or a translation that''s absent. That structure is what made it possible to ship more than 100 tools as one person, and it''s what makes it easy for someone else to add the next one.'
      cost: 'Writing the structure, the checks, and the page generator came first, before there was a single tool to show anyone.'
    - choice: 'Open Source Under Apache 2.0'
      why: 'A privacy promise you can''t check is only a promise. Anyone can [read the code on GitHub](https://github.com/radestsam/handyweb), run the privacy tests, and confirm that the site does what it says. Each tool page links to its own source at the exact release the site runs.'
      cost: 'It earns nothing. There are no ads and no paid plan, so every hour I spend on it is my own time.'
comparison:
    heading: 'HandyWeb Compared With CyberChef and IT-Tools'
    intro: '[CyberChef](https://gchq.github.io/CyberChef/) and [IT-Tools](https://it-tools.tech) are two well-loved open source tool collections that also run in the browser. Both are made for developers, and neither speaks Persian. HandyWeb also covers everyday jobs (photos, PDFs, Persian text) for people who have never heard of base64. The last column is the typical converter site. Popular ones like [iLovePDF](https://www.ilovepdf.com) and [TinyPNG](https://tinypng.com) do a great job, but they upload your file to their servers to do it.'
    columns: ['Feature', 'HandyWeb', 'CyberChef', 'IT-Tools', 'Typical converter site']
    rows:
        - ['Runs in your browser', 'Yes', 'Yes', 'Yes', 'Usually not']
        - ['No sign-up', 'Yes', 'Yes', 'Yes', 'Varies']
        - ['No ads or trackers', 'Yes', 'Yes', 'Yes', 'Rarely']
        - ['Persian interface', 'Yes', 'No', 'No', 'Varies']
        - ['Persian text and Jalali date tools', 'Yes', 'No', 'No', 'Some']
        - ['PDF tools', 'Yes', 'No', 'No', 'Yes']
        - ['Developer and encoding tools', 'Yes', 'Yes', 'Yes', 'Some']
        - ['Chain steps into a recipe', 'No', 'Yes', 'No', 'No']
        - ['Works offline', 'Yes', 'Download', 'Yes', 'No']
        - ['Open source', 'Yes', 'Yes', 'Yes', 'Rarely']
limits:
    - "It's new. Version 1.0 shipped on November 28, 2026. [CyberChef](https://gchq.github.io/CyberChef/) has been around since 2016, and some of my 100+ tools will have bugs nobody has hit yet. The report link on each tool page is there for exactly that."
    - "No recipes. CyberChef lets you chain steps, like decode base64, then decompress, then format. HandyWeb tools work one at a time, so for long chains of data work, CyberChef is still the better choice."
    - "Your device sets the limits. A huge PDF or a 50-megapixel photo is processed in your browser's memory, so an old phone can slow down or give up where a server would not."
    - "The host is outside Iran. GitHub Pages serves the site today, and it can be hard to reach during a shutdown. Tools you opened before still work offline, and an Iranian mirror is planned. The build is static, so it can move quickly."
    - "Some protections need a better host. GitHub Pages can't send custom security headers, so the Content Security Policy lives in each page. Two rules (frame-ancestors and Permissions-Policy) only work as real headers and aren't enforced yet."
timeline:
    - phase: 'Foundation'
      detail: 'The workspaces, linting, tests, git hooks, and CI. Design tokens, self-hosted fonts, and themes. The tool registry, the page generator, the JavaScript size limits, and the first tool (SHA-256).'
    - phase: 'Tools'
      detail: 'Most of the catalog: text, encoding, developer, security, image, calculator, and QR tools. Browser tests on Chromium, Firefox, and WebKit, the offline service worker, and size-matched fallback fonts.'
    - phase: 'Polish and Release'
      detail: 'The rest of the PDF tools, a tool sidebar, server-drawn tool screens that stop layout shift, search titles and structured data, problem report links, and version 1.0.0 on November 28, 2026.'
    - phase: 'Next'
      detail: 'A mirror on a host inside Iran for shutdowns, real security headers, and more tools, chosen from the requests people send.'
results:
    - figure: '100+ tools'
      caption: 'and growing, from Persian text and Jalali dates to PDFs, images, and developer work'
    - figure: '0 uploads'
      caption: 'your files and text stay in the browser, and a test checks every tool in both languages on every change'
    - figure: 'Multilingual'
      caption: 'Persian by default, right to left, with English on every page and room for more languages'
    - figure: '10 categories'
      caption: 'text, Persian, encoding, security, developer, images, PDF, QR codes, calculators, and network'
    - figure: '15 KB'
      caption: 'the JavaScript limit for a page without a tool. Each tool loads only its own code'
    - figure: 'Free'
      caption: 'no sign-up, no ads, and open source under the Apache 2.0 license'
review:
    quote: ''
    name: ''
    role: ''
    relationship: ''
    url: null
    date: ''
differently:
cover:
    src: /assets/build/images/handyweb.jpg
    alt: 'A 3D render of an open red toolbox with a white H badge, holding wrenches, a hammer, a screwdriver, pliers, and a power drill, on a soft pink background'
    caption: 'One toolbox for everyday jobs: PDFs, images, QR codes, Persian text, developer work, and more'
    credit: ''
gallery: []
stack:

---
