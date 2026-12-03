---
extends: _layouts.case-study
section: content
title: 'HandyWeb: 150+ Free Online Tools That Run in Your Browser'
description: 'HandyWeb is a free, open source set of 150+ online tools in Persian (Farsi) and English. No sign-up, no uploads: every tool runs in your browser, even offline.'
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
duration:
summary: 'Compress a photo, merge two PDFs, make a QR code. They''re small jobs, but most sites that do them upload your file, ask you to sign up, or hide the button between ads. [HandyWeb](https://handyweb.ir) is a free set of more than 150 online tools that do these jobs in your browser. You don''t need an account, and your files never leave your device. I built it first for Persian (Farsi) speakers in Iran, who often can''t use the popular foreign tools, and every page also works in English. It''s open source under the Apache 2.0 license, and I designed and built all of it myself.'
role: 'All of it. The product decisions, the design, every tool, the translations, the tests, the release pipeline, and the documentation.'
problem: 'If you live in Iran, everyday web tools disappear on you all the time. Some foreign services block Iranian visitors because of sanctions. Others are filtered, very slow, or ask for a foreign credit card as soon as you need more than the free plan. When the internet shuts down, they all stop at once. The local sites that fill the gap are often thin, full of ads, and unclear about what happens to your files. And those files are personal: a scanned ID card, a signed contract, a pay slip. Persian text also has problems that global tools never fixed. An Arabic keyboard layout mixes Arabic ي and ك with Persian ی and ک, which breaks search and sorting. Half-spaces go missing, digits show up in three different scripts, and dates use the Jalali (Persian) calendar. I wanted one place that fixes all of that, keeps working when the international internet doesn''t, and never asks anyone to trust me with their files. It comes from the same idea as [WBCP](https://hesamrad.com/work/wbcp/) and [nw](https://hesamrad.com/work/nwrk/): tools that keep working for people in Iran when the connection is bad.'
constraints:
    - "Nothing leaves the device. Every tool does its work in the browser, whether it's a photo, a PDF, or a password. If a tool needs a server, it doesn't ship."
    - "Persian first, English too. Persian is the default and reads right to left. Every page, label, and error message exists in both languages."
    - "Fast on a weak connection. Many people in Iran use slow or unstable mobile data, so a page must never load code for tools you aren't using."
    - "No server to run. A static site costs almost nothing to host, gives attackers very little to attack, and can move to a host inside Iran quickly."
    - "One person maintains it. Every new tool is one more thing that can break, so the tests must find problems before visitors do."
built:
    - "Everyday tools, without the upload. You can [compress an image](https://handyweb.ir/en/tools/image-compressor/), [resize a photo](https://handyweb.ir/en/tools/image-resize/), [merge PDF files](https://handyweb.ir/en/tools/pdf-merge/), [compress a PDF](https://handyweb.ir/en/tools/pdf-compress/), [convert a PDF to JPG](https://handyweb.ir/en/tools/pdf-to-images/), or [make a QR code](https://handyweb.ir/en/tools/qr-generator/). They work like the sites you already know, but your file stays on your device."
    - "Private files stay private, for everyone. A scanned ID card, a contract, or a pay slip is processed in your browser. HandyWeb has no server that receives files, so nobody gets a copy, me included. You can [sign a PDF](https://handyweb.ir/en/tools/pdf-signature/), make an [invoice](https://handyweb.ir/en/tools/invoice-generator/) or a [resume](https://handyweb.ir/en/tools/resume-builder/), or [remove the location data from a photo](https://handyweb.ir/en/tools/image-metadata/) with the same peace of mind."
    - "No account, no ads, and it works offline. You can install HandyWeb like an app, and a tool you opened once keeps working with no connection. That helps on a train or a bad hotel Wi-Fi, and it helps most in Iran, where the internet can shut down for days."
    - "Safe for developers. Paste an API response into the [JSON formatter](https://handyweb.ir/en/tools/json-formatter/) or make a key with the [password generator](https://handyweb.ir/en/tools/password-generator/), and the data stays on your machine."
    - "Tools for Persian text that are hard to find elsewhere. The [Persian text fixer](https://handyweb.ir/en/tools/persian-normalizer/) changes Arabic letters to Persian ones and makes the digits consistent, the [half-space fixer](https://handyweb.ir/en/tools/zwnj-fixer/) corrects word spacing, and the [Jalali to Gregorian date converter](https://handyweb.ir/en/tools/jalali-converter/) changes dates in both directions. They help anyone who works with Persian, from people in Iran to translators, researchers, and companies abroad."
    - "Every page in English and Persian. You can switch the language on any page. For people in Iran, it also means a full set of tools that doesn't block Iranian visitors or ask for a foreign credit card."
decisions:
    - choice: 'Prove the Privacy Claim With Tests'
      why: 'Any site can say "we don''t store your files." HandyWeb has a test that opens every tool in both languages and runs it with sample input. The build fails if the input or the result shows up in any network request or in browser storage, or if a request goes to any site other than the analytics hosts. A strict Content Security Policy, a browser rule that blocks outside code, also stops every other outside script, font, and request. The site stores your theme, your language, and the analytics cookies, and nothing you put into a tool.'
      cost: 'I can''t use any other outside service. No hosted fonts, no error tracking, and no third-party widgets.'
    - choice: 'Count Visits, Never Tool Data'
      why: 'With no analytics at all, I couldn''t tell which tools people used or which ones to build next. So HandyWeb uses Google Analytics through Google Tag Manager, and it counts page views only. A separate test turns analytics on, runs real tools, and fails the build if any input or result reaches Google. The [privacy page](https://handyweb.ir/en/privacy/) lists what Google receives and how to block it.'
      cost: 'Google now sees which pages people open, and the site sets the `_ga` cookies. I can never add a Tag Manager tag that reads page content or form fields.'
    - choice: 'Persian as the Default Language'
      why: 'The site opens in Persian. The layout uses "start" and "end" instead of "left" and "right," so one design works in both directions, and a check blocks anything else. The fonts are hosted on the site, and the fallback fonts are set to the same size, so the text barely moves when the real font loads.'
      cost: 'Every string is written twice, and every tool is tested in both directions. A new tool takes longer to ship.'
    - choice: 'Open Source Under Apache 2.0'
      why: 'A privacy promise you can''t check is only a promise. Anyone can [read the code on GitHub](https://github.com/radestsam/handyweb), run the privacy tests, and confirm that the site does what it says. Each tool page links to its own source code.'
      cost: 'It earns nothing. There are no ads and no paid plan, so every hour I spend on it is my own time.'
comparison:
    heading: 'HandyWeb Compared With CyberChef and IT-Tools'
    intro: '[CyberChef](https://gchq.github.io/CyberChef/) and [IT-Tools](https://it-tools.tech) are two popular open source tool collections that also run in the browser. Both are made for developers, and neither speaks Persian. HandyWeb also covers everyday jobs, such as photos, PDFs, and Persian text, for people who have never heard of base64. The last column is the typical converter site. Popular ones like [iLovePDF](https://www.ilovepdf.com) and [TinyPNG](https://tinypng.com) do a great job, but they upload your file to their servers to do it.'
    columns: ['Feature', 'HandyWeb', 'CyberChef', 'IT-Tools', 'Typical converter site']
    rows:
        - ['Runs in your browser', 'Yes', 'Yes', 'Yes', 'Usually not']
        - ['No sign-up', 'Yes', 'Yes', 'Yes', 'Varies']
        - ['No ads', 'Yes', 'Yes', 'Yes', 'Rarely']
        - ['Persian interface', 'Yes', 'No', 'No', 'Varies']
        - ['Persian text and Jalali date tools', 'Yes', 'No', 'No', 'Some']
        - ['PDF tools', 'Yes', 'No', 'No', 'Yes']
        - ['Developer and encoding tools', 'Yes', 'Yes', 'Yes', 'Some']
        - ['Chain steps into a recipe', 'No', 'Yes', 'No', 'No']
        - ['Works offline', 'Yes', 'Download', 'Yes', 'No']
        - ['Open source', 'Yes', 'Yes', 'Yes', 'Rarely']
limits:
    - "No recipes. CyberChef lets you chain steps, like decode base64, then decompress, then format. HandyWeb tools work one at a time, so for long chains of data work, CyberChef is still the better choice."
    - "Your device sets the limits. A huge PDF or a 50-megapixel photo is processed in your browser's memory, so an old phone can slow down or give up where a server would not."
results:
    - figure: '150+ tools'
      caption: 'for everyday jobs, in Persian and English, all free'
    - figure: '0 uploads'
      caption: 'your files and text stay in the browser, and a test checks every tool in both languages on every change'
    - figure: 'Multilingual'
      caption: 'Persian by default, right to left, with English on every page and room for more languages'
    - figure: 'Offline'
      caption: 'installs like an app, and a tool you opened once keeps working with no connection'
    - figure: '15 KB'
      caption: 'the most JavaScript a page without a tool may load, so pages open fast on slow mobile data'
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
    alt: 'A workshop wall full of hanging pliers, screwdrivers, chisels, and wrenches, lit by two desk lamps above a wooden workbench'
    caption: 'One place for the small jobs people do every day'
    credit: 'https://unsplash.com/photos/workbench-with-tools-and-lamps-j8UApawyq_c'
gallery: []
stack:

---
