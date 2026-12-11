# Lighthouse vs PageSpeed Insights for Shopify

How Shopify store owners should read speed scores. Written in plain English for store owners and developers.

Many store owners test their store, see a different score each time, and get confused. Lighthouse and PageSpeed Insights are related, but they are not the same thing. This guide explains the difference and how to use both.

## The short version

- **Lighthouse** is a testing tool. It loads your page once and gives a lab score.
- **PageSpeed Insights** runs Lighthouse for you, and also shows real user data when Google has enough of it.

## Lab data vs field data

| | Lab data | Field data |
|---|---|---|
| What it is | One test load in a set setup | Real visitors on real devices |
| Where you see it | Lighthouse, PageSpeed Insights | PageSpeed Insights, Search Console |
| Good for | Finding problems and testing fixes | Seeing what visitors really feel |
| Can change between tests | Yes | Moves slowly over time |

Field data is collected over a period of time, so it does not change right after a fix. Lab data changes right away, so it helps you test.

## Lighthouse

- Built into Chrome. Open it from DevTools on a computer.
- Runs on your own device and connection, so results can differ from someone else's.
- Gives scores for Performance, Accessibility, Best Practices and SEO.
- Lists problems and suggestions you can follow.

## PageSpeed Insights

- Works in any browser. Paste your page link and run it.
- Shows field data at the top, if available. Lab data is shown below it.
- Shows the Core Web Vitals result, based on field data.
- Tests mobile and desktop separately. Start with mobile.

## How to read the results

1. Look at the **field data** first, if it shows. This is what real visitors get.
2. Check the three Core Web Vitals:

| Metric | Good |
|---|---|
| LCP | 2.5 s or less |
| INP | 200 ms or less |
| CLS | 0.1 or less |

3. Then look at the **lab data** and the list of opportunities and diagnostics.
4. Use the lab data to find causes. Use the field data to check real progress.

INP is a real user metric. Lab tests cannot measure it the same way, so a lab report may not show it.

## Why scores change between tests

- Your device and network are different each time
- Apps and scripts may load differently
- Popups, chat widgets and tracking may load at random times
- Server speed can vary

Run the test a few times and look at the pattern. Do not chase one single number.

## Which tool to use

| Goal | Use |
|---|---|
| Quick check of a page | PageSpeed Insights |
| Real visitor results | PageSpeed Insights field data |
| Testing a fix on a theme copy | Lighthouse in Chrome |
| Digging into one problem | Lighthouse and Chrome DevTools |

## Test the right pages

Do not test only the home page. Test:
- Home page
- A collection page
- A product page
- The cart page

Each page type can have different problems.

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Tools and reports change over time. Shopify admin also has its own speed reports. Check the current screens and Google's docs if something looks different.

## Test notes template

Copy this and fill it in for each page.

```
Store:
Page:
Date:
Device: Mobile / Desktop
Tool: PageSpeed Insights / Lighthouse

Field data (if shown)
LCP:
INP:
CLS:

Lab data
LCP:
CLS:
Main problems listed:
1.
2.
3.
```

## Want help reading your scores?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
