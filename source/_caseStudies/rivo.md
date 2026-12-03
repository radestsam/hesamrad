---
extends: _layouts.case-study
section: content
title: 'Rivo: A Private, Local, and Minimal To-Do List inside Your Favorite Browser!'
description: 'Rivo is a free, open source browser extension that puts a private to-do list on your new tab page. No sign-up, no tracking, and your tasks stay on your computer.'
contactHeading: 'Got something like this?'
contactIntro: "Describe it in a paragraph. You'll get a straight answer about whether I'm the right person for it, including the times when I'm not."
published: true
sample: false
kind: 'open-source'
client: 'My Own Product'
clientUrl: 
liveUrl: 'https://radestsam.github.io/rivo/'
sector: 'Productivity, privacy'
year: '2026 to Present'
# The sort key for /work/. An integer, never rendered.
launchYear: 2026
duration:
summary: 'Most to-do apps ask for something before you can write "buy milk": an email address, a password, a subscription, or a copy of your list on their servers. [Rivo](https://radestsam.github.io/rivo/) asks for nothing. It''s a free browser extension for Chrome, Edge, and Firefox that puts a short to-do list on your new tab page. You don''t sign up, nothing is tracked, and your tasks stay in your browser. It speaks English and Persian, and the code is open source under the MIT license.'
role: 'Everything. The product decisions, the design, the extension, the English and Persian interface, the tests, the website, and the documentation.'
problem: 'I wanted somewhere to write down the next few things I had to do. Every app I tried made that harder than it should be. One wanted an account before I could add my first task. Another synced my list to a company I knew nothing about. Most came with feeds, notifications, streaks, and a premium plan full of team features I''ll never use. A to-do list is more personal than it looks. Mine holds work plans, doctor''s appointments, and ideas I''m not ready to share, and I don''t want any of it in someone else''s database. I also think the software you open every day should be software you''re allowed to read and change. So I built the list I wanted: one that shows up every time I open a new tab and keeps everything on my computer. Rivo comes from the same place as [HandyWeb](https://hesamrad.com/work/handyweb/) and [nw](https://hesamrad.com/work/nwrk/): small, free tools that keep your data with you.'
constraints:
    - "Nothing leaves the browser. Rivo makes no network requests, so your tasks never go anywhere else."
    - "As few permissions as possible. The extension can store your tasks and nothing more. It can't see the sites you visit or read the pages you open."
    - "Clear at first sight. Someone who has never used a to-do app should understand Rivo the moment they see it."
built:
    - "A list that's already open. Rivo takes the place of the new tab page, so your tasks are in front of you every time you open a tab. There's no app to launch and nothing to sign in to."
    - "Only what a short list needs. Tasks, a checkbox, and a way to undo mistakes. Nothing to set up before you write your first task."
    - "Your tasks stay yours. Only you can see them, and you can save a backup file whenever you want."
    - "English and Persian. The whole interface works in both languages, with a full right-to-left layout for Persian."
decisions:
    - choice: 'No Server at All'
      why: 'The safest data is data I never collect. Rivo keeps your tasks in the browser''s own storage, so there''s no backend, no user database, and nothing for anyone to break into. That''s why the [privacy policy](https://github.com/radestsam/rivo/blob/main/PRIVACY.md) is so short.'
      cost: 'There''s no automatic sync. If you work on two computers, you move your list yourself with export and import.'
    - choice: 'Fewer Features on Purpose'
      why: 'Rivo skips due dates, projects, labels, feeds, and notifications. You see this list every time you open a tab, so it should take a glance to read. Each extra feature would slow that glance down and give the extension one more thing to store.'
      cost: 'If you plan large projects, Rivo won''t be enough. It''s made for the next few things on your plate.'
    - choice: 'Free Software Under the MIT License'
      why: 'You shouldn''t have to take my word that Rivo keeps your tasks private. Anyone can [read the code on GitHub](https://github.com/radestsam/rivo), check that it sends nothing over the internet, build it from source, or change it to suit the way they work.'
      cost: 'It earns nothing. There are no ads and no paid plan, so the time I put into it is my own.'
    - choice: 'One Codebase for Every Browser'
      why: 'Rivo is written in TypeScript with [WXT](https://wxt.dev), a framework for building browser extensions. The same code produces one build for Chrome and Edge and another for Firefox. Unit tests and browser tests run before each release.'
      cost: 'Browser stores take their time. Rivo is waiting to be listed on the Firefox and Edge stores. Until it is, Chrome users install it from a GitHub release.'
comparison:
    heading: 'Rivo Compared With Todoist, Microsoft To Do, and Other To-Do Apps'
    intro: '[Todoist](https://www.todoist.com), [Microsoft To Do](https://to-do.office.com), and [TickTick](https://ticktick.com) are the to-do apps most people know. They''re full task managers, and they keep your tasks on their servers so they can sync them. [Momentum](https://momentumdash.com) is the closest to Rivo: a new tab extension with a to-do list. It works without an account, but it runs analytics and stores your to-dos once you sign in. [Super Productivity](https://super-productivity.com) is open source and private like Rivo, but it''s a full app with time tracking, not a list on your new tab.'
    columns: ['Feature', 'Rivo', 'Todoist', 'Microsoft To Do', 'Momentum', 'Super Productivity']
    rows:
        - ['Opens on every new tab', 'Yes', 'No', 'No', 'Yes', 'No']
        - ['Works without an account', 'Yes', 'No', 'No', 'Yes', 'Yes']
        - ['No analytics or tracking', 'Yes', 'No', 'No', 'No', 'Yes']
        - ['Syncs across devices', 'No', 'Yes', 'Yes', 'Yes', 'Yes']
        - ['Every feature is free', 'Yes', 'No', 'Yes', 'No', 'Yes']
        - ['Open source', 'Yes', 'No', 'No', 'No', 'Yes']
limits:
    - "No encryption. Your tasks are stored as plain data in the browser. Removing the extension or clearing browser data deletes them, so export a backup first."
    - "Desktop only. Rivo runs on desktop Chrome, Edge, and Firefox. Brave and Vivaldi should work but haven't been tested, Safari support is planned, and mobile browsers aren't supported."
    - "One new tab extension at a time. If another extension already controls your new tab page, only one of them can win. Chrome also doesn't show Rivo in Incognito windows."
    - "No due dates or reminders. If you need those, or shared projects, Todoist or TickTick will serve you better. If you want Rivo's privacy with more features, try Super Productivity."
results:
    - figure: 'Private'
      caption: 'no account, no analytics, and no server that ever sees your tasks'
    - figure: 'Simple'
      caption: 'a short list on every new tab, with nothing else competing for your attention'
    - figure: 'Free'
      caption: 'and open source under the MIT license, so anyone can read or change the code'
review:
    quote: ''
    name: ''
    role: ''
    relationship: ''
    url: null
    date: ''
differently:
cover:
    src: /assets/build/images/rivo.jpg
    alt: 'A Firefox window on a Mac with Rivo on the new tab page: a short to-do list with one task checked off, in front of a soft orange glow'
    caption: 'Rivo in Firefox, in place of the usual new tab page'
    credit: ''
gallery: []
stack:

---
