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

## About

SubSniffer is built by **Badrinath Balaji**, founder, with one goal: help people stop paying for things they forgot they signed up for.

<p align="center"><sub>🔎 SubSniffer · Find the subscriptions you forgot.</sub></p>
