---
layout: default
title: About
permalink: /about.html
---

## About Signupz

Signupz is a simple way to make sign-up lists for potlucks, volunteer shifts,
bake sales, or anything else where people claim a slot.

**It's fast.** The site is a set of static pages built ahead of time, so
there's no server or database to slow it down.

**It's built on GitHub.** Each list has a GitHub issue. You sign up by leaving
a comment like `/claim dessert brownies`. A bot reads the comment, records it,
and updates the site within a couple of minutes.
[See all commands]({{ site.github.repository_url }}/blob/HEAD/COMMANDS.md).

You'll need a [free GitHub account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github) to sign up or to start a new list.

[Back to the lists]({{ '/' | relative_url }}) · Try it out and see if you like it!

[Share Signupz on Bluesky](https://bsky.app/intent/compose?text={{ "I like the Signupz site! " | append: site.url | append: site.baseurl | append: "/" | url_encode }})
