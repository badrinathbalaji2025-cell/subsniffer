<p align="center">
  <img src="subsniffer-logo.svg" alt="SubSniffer logo" width="460">
</p>

<p align="center">
  <b>Find the subscriptions you forgot.</b><br>
  Drop in a bank statement and see every recurring charge, price hike and renewal date in seconds.
</p>

<p align="center">
  <a href="https://badrinathbalaji2025-cell.github.io/subsniffer/"><b>🔎 Try SubSniffer live</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/badrinathbalaji2025-cell/subsniffer/issues">Report a bug or suggest a feature</a>
</p>

<p align="center">
  <img alt="Privacy: 100% local" src="https://img.shields.io/badge/privacy-100%25%20local-0f766e">
  <img alt="No sign-up" src="https://img.shields.io/badge/sign--up-not%20needed-2dd4bf">
  <img alt="Free" src="https://img.shields.io/badge/price-free-0f766e">
</p>

---

## Why SubSniffer exists

The average person is paying for subscriptions they forgot about: a free trial that never got cancelled, a gym membership from last year, a streaming service that quietly raised its price. Bank apps bury these inside thousands of lines, so the money slips away unnoticed.

SubSniffer finds them for you, and it never asks for your bank login, your email or your data.

## What it does

- **Finds recurring charges.** It detects weekly, monthly, quarterly and yearly payments in your bank statement CSV.
- **Catches price hikes.** It shows which brands raised their price and the extra amount you now pay per year.
- **Predicts the next charge.** You get a renewal date for every subscription, plus a calendar reminder you can download.
- **Gives you advice.** The built-in AI Advisor works out your biggest drain and a quick win. Choose **Coach** for friendly tips or **Roast** for brutal honesty.
- **Shows where your money goes.** A category bar splits your spend into Software, Entertainment, Fitness and more.
- **Helps you cancel.** One click opens the cancellation page for popular services.
- **Makes your savings shareable.** Tick what you'd cancel and create an anonymous savings card to post.
- **Works in your currency.** Switch between £, $, € and AED.

## How to use it

1. **Get your CSV.** In your banking app or website, go to Statements and export the last 6 to 12 months as CSV.
2. **Drop it in.** Drag the file onto the box, or paste the text. You can also tap **Load sample data** to try it first.
3. **See what you pay.** Review the results, tick the subscriptions you want to cancel, and watch your yearly savings add up.

## Our privacy promise

**Your statement never leaves your device.** SubSniffer runs entirely in your browser. There is no server, no account, no tracking and no database. Close the tab and everything is gone.

The Gmail helper is just a pre-filled search link that opens in your own Gmail. SubSniffer never reads your inbox.

## How the detection works

1. Merchant names are cleaned up (for example, "NETFLIX.COM 8812" becomes "Netflix").
2. Charges are grouped by merchant and the usual gap between payments is measured.
3. A steady gap of about 7, 30, 90 or 365 days with a similar amount counts as a subscription.
4. If the latest charge is more than 2% higher than the one before, it is flagged as a price hike.

## Good to know

- It needs at least two charges from a merchant, so a trial that has only billed once won't show up.
- It reads your CSV but can't tell how much you actually use a service. The "non-essential" advice is a smart guess, so the final call is yours.
- Cancellation links can change over time. If one is broken, please [open an issue](https://github.com/badrinathbalaji2025-cell/subsniffer/issues).

## Built with

A single static page using React and Tailwind CSS, loaded from CDNs. There is no build step and no backend. To run it yourself, download `index.html` and open it in a browser.

## What's next

- Live currency conversion
- Support for more bank CSV formats
- More one-click cancellation guides
- Shareable monthly "subscription report"

Have an idea? [Tell us here](https://github.com/badrinathbalaji2025-cell/subsniffer/issues).
## 👋 About the Author

### Badrinath Balaji · Founder, SubSniffer
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>About the Author · SubSniffer</title>
<meta name="description" content="Meet Badrinath Balaji, a 15-year-old student from Sharjah and founder of SubSniffer, the privacy-first tool that finds forgotten subscriptions.">
<link rel="icon" type="image/svg+xml" href="subsniffer-icon.svg">
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Person","name":"Badrinath Balaji","jobTitle":"Founder, SubSniffer","url":"https://badrinathbalaji2025-cell.github.io/subsniffer/about.html","sameAs":["https://github.com/badrinathbalaji2025-cell"]}</script>
</head>
<body class="bg-stone-100 dark:bg-stone-950 text-stone-900 dark:text-stone-100 font-sans leading-relaxed">
<main class="max-w-3xl mx-auto px-5 py-8">

  <nav class="flex items-center justify-between mb-10">
    <a href="index.html" aria-label="SubSniffer home">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="subsniffer-logo-dark.svg">
        <img src="subsniffer-logo.svg" alt="SubSniffer" class="h-12 w-auto">
      </picture>
    </a>
    <a href="index.html" class="text-sm font-semibold text-teal-700 dark:text-teal-400 hover:underline">← Back to SubSniffer</a>
  </nav>

  <section class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-2xl p-6 sm:p-8 flex flex-col sm:flex-row gap-6 items-center sm:items-start">
    <div class="relative shrink-0 w-28 h-28 rounded-full overflow-hidden bg-gradient-to-br from-teal-700 to-teal-300 flex items-center justify-center text-white text-4xl font-extrabold"><span aria-hidden="true">BB</span><img src="me.jpg" alt="Badrinath Balaji" class="absolute inset-0 w-full h-full object-cover" onerror="if(!this.dataset.t){this.dataset.t=1;this.src='me.png'}else{this.remove()}"></div>
    <div class="text-center sm:text-left">
      <p class="text-xs font-semibold tracking-widest text-teal-700 dark:text-teal-400">ABOUT THE AUTHOR</p>
      <h1 class="text-3xl sm:text-4xl font-extrabold mt-1">Badrinath Balaji</h1>
      <p class="text-stone-500 dark:text-stone-400 mt-1">Founder, SubSniffer · 15-year-old student &amp; builder</p>
      <p class="mt-4 text-lg">I’m a teenager from Sharjah who loves cybersecurity, AI and building things that make life easier.</p>
      <p class="mt-3 text-sm text-stone-500 dark:text-stone-400">📍 Sharjah, UAE &nbsp;·&nbsp; 🌱 Born in Tuticorin, Tamil Nadu &nbsp;·&nbsp; 🎮 Online as <b>Vbsgaming13</b></p>
    </div>
  </section>

  <section class="mt-8">
    <h2 class="text-2xl font-bold mb-3">Hi, I’m Badrinath 👋</h2>
    <p class="mb-3">I’m a 15-year-old student studying in Sharjah, UAE. I was born in Tuticorin, Tamil Nadu, and I’ve been fascinated by how computers work, and how they can be broken and protected, for as long as I can remember.</p>
    <p class="mb-3">When I’m not studying, I’m usually learning cybersecurity, experimenting with AI and machine learning, building automations with n8n, or making games on Roblox. I also create content online under the name <b>Vbsgaming13</b>.</p>
    <p>I believe you don’t have to wait until you’re older to build something real. SubSniffer is my proof of that.</p>
  </section>

  <section class="mt-10 bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-2xl p-6">
    <p class="text-xs font-semibold tracking-widest text-teal-700 dark:text-teal-400">MY COMMUNITY</p>
    <h2 class="text-2xl font-bold mt-1">Blackhat Hackers · 420+ members</h2>
    <p class="mt-2">I run a community called Blackhat Hackers, which has grown to over 420 members. I want it to be a place where people learn about security and share what they discover, the right way.</p>
  </section>

  <section class="mt-10">
    <h2 class="text-2xl font-bold mb-4">What I’m into</h2>
    <div class="space-y-4">
      <div><h3 class="font-semibold mb-2">🛡️ Cybersecurity</h3><div class="flex flex-wrap gap-2" id="c1"></div></div>
      <div><h3 class="font-semibold mb-2">🤖 AI &amp; automation</h3><div class="flex flex-wrap gap-2" id="c2"></div></div>
      <div><h3 class="font-semibold mb-2">🎮 Creating</h3><div class="flex flex-wrap gap-2" id="c3"></div></div>
    </div>
  </section>

  <section class="mt-10">
    <h2 class="text-2xl font-bold mb-3">Why I built SubSniffer</h2>
    <p class="mb-3">Most people pay for at least one subscription they forgot about: a free trial that never got cancelled, or a plan that quietly raised its price. Bank apps hide these charges inside long lists, so the money keeps leaving unnoticed.</p>
    <p class="mb-3">I wanted a tool that shows it in seconds. Drop in a statement, see every recurring charge, spot price hikes, and know what cancelling would save.</p>
    <p>Because I love security, there was one rule from the start: <b>SubSniffer must never ask for your bank login, your email or your data.</b> It runs entirely in your browser, and your statement never leaves your device.</p>
  </section>

  <section class="mt-10">
    <h2 class="text-2xl font-bold mb-4">What I believe</h2>
    <div class="grid sm:grid-cols-3 gap-4">
      <div class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-xl p-4">
        <div class="text-2xl">🔒</div><h3 class="font-bold mt-1">Privacy first</h3>
        <p class="text-sm text-stone-600 dark:text-stone-400 mt-1">Your money is personal. No accounts, no tracking, no servers holding your data.</p></div>
      <div class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-xl p-4">
        <div class="text-2xl">🧪</div><h3 class="font-bold mt-1">Learn by building</h3>
        <p class="text-sm text-stone-600 dark:text-stone-400 mt-1">The fastest way to learn is to make something real, break it and fix it.</p></div>
      <div class="bg-white dark:bg-stone-900 border border-stone-200 dark:border-stone-800 rounded-xl p-4">
        <div class="text-2xl">🤝</div><h3 class="font-bold mt-1">Ethical always</h3>
        <p class="text-sm text-stone-600 dark:text-stone-400 mt-1">Security skills are for protecting people. I practise in labs and only where I have permission.</p></div>
    </div>
  </section>

  <section class="mt-10 bg-teal-700 dark:bg-teal-900 text-white rounded-2xl p-6 sm:p-8">
    <h2 class="text-2xl font-bold">Let’s talk</h2>
    <p class="mt-2 text-teal-50">Found a bug, want a feature, or just want to say hi? I read every message.</p>
    <div class="flex flex-wrap gap-3 mt-4">
      <a href="https://github.com/badrinathbalaji2025-cell/subsniffer/issues" target="_blank" rel="noopener noreferrer" class="bg-white text-teal-900 font-semibold rounded-lg px-4 py-2 text-sm">💬 Share feedback</a>
      <a href="https://github.com/badrinathbalaji2025-cell" target="_blank" rel="noopener noreferrer" class="border border-white/60 font-semibold rounded-lg px-4 py-2 text-sm">GitHub profile ↗</a>
      <!-- Add your own links here. Remove the arrows to switch a line on:
      <a href="mailto:YOU@EXAMPLE.COM" class="border border-white/60 font-semibold rounded-lg px-4 py-2 text-sm">✉️ Email me</a>
      <a href="https://www.linkedin.com/in/YOUR-NAME" target="_blank" rel="noopener noreferrer" class="border border-white/60 font-semibold rounded-lg px-4 py-2 text-sm">LinkedIn ↗</a>
      -->
    </div>
  </section>

  <footer class="mt-10 text-center text-sm text-stone-500 dark:text-stone-400">
    <a href="index.html" class="text-teal-700 dark:text-teal-400 hover:underline font-semibold">Try SubSniffer</a> · 🔎 Find the subscriptions you forgot.
  </footer>
</main>
<script>
const G={c1:["Cybersecurity","Android pentesting","Kali Linux","Arch Linux","Tails OS","Metasploit","Wireshark","Burp Suite"],
c2:["AI","Machine learning","n8n automation"],c3:["Roblox games","Content creation","Vbsgaming13","SubSniffer"]};
for(const k in G){const el=document.getElementById(k);G[k].forEach(t=>{const s=document.createElement("span");s.textContent=t;
s.className="rounded-full px-3 py-1 text-sm font-medium bg-teal-100 text-teal-900 dark:bg-teal-900/40 dark:text-teal-200";el.appendChild(s)})}
</script>
</body></html>

**15-year-old student & builder**

📍 Sharjah, UAE &nbsp;·&nbsp; 🌱 Born in Tuticorin, Tamil Nadu &nbsp;·&nbsp; 🎮 Online as **Vbsgaming13**

Hi, I'm Badrinath. I study in Sharjah, UAE, and I've been fascinated by how computers work, and how they can be broken and protected, for as long as I can remember. When I'm not studying, I'm learning cybersecurity, experimenting with AI and machine learning, building automations with n8n, or making games on Roblox.

I believe you don't have to wait until you're older to build something real. SubSniffer is my proof of that.

### 🧭 What I'm into

**🛡️ Cybersecurity:** `Android pentesting` `Kali Linux` `Arch Linux` `Tails OS` `Metasploit` `Wireshark` `Burp Suite`

**🤖 AI & automation:** `AI` `Machine learning` `n8n`

**🎮 Creating:** `Roblox games` `Content creation` `SubSniffer`

### 👥 My community

I run a community called **Blackhat Hackers**, which has grown to over **420 members**. I want it to be a place where people learn about security and share what they discover, the right way.

### 💡 Why I built SubSniffer

Most people pay for at least one subscription they forgot about. I wanted a tool that shows it in seconds, and because I love security, it had to be private: **SubSniffer never asks for your bank login, your email or your data.** Everything runs in your browser.

### 🔒 What I believe

- **Privacy first:** your money is personal, so there are no accounts and no tracking.
- **Learn by building:** the fastest way to learn is to make something real.
- **Ethical always:** security skills are for protecting people, so I practise in labs and only where I have permission.

### 💬 Let's talk

[Share feedback](https://github.com/badrinathbalaji2025-cell/subsniffer/issues) · [Full About page](https://badrinathbalaji2025-cell.github.io/subsniffer/about.html)

<p align="center"><sub>🔎 SubSniffer · Find the subscriptions you forgot.</sub></p>
