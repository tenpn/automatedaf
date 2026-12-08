---
layout: post
title: "The Drake Equation Of Test Automation"
categories: [Test Automation]
image: /images/blog/2026/milky-way.jpg
date: 2026-12-07 00:00:00 +0000
newsletter_id: 206283714539292107
---

In 1961 Frank Drake came up with the [Drake Equation](https://en.wikipedia.org/wiki/Drake_equation) that aims to define the number of alien civilisations in the galaxy. Anyone familiar with sci-fi has probably come across it, and it's less of a real formula than a thought experiment.

<p style="text-align: center">N = R<sub>*</sub> &times; f<sub>p</sub> &times; n<sub>e</sub> &times; f<sub>l</sub> &times; f<sub>i</sub> &times; f<sub>c</sub> &times; L</p>

This takes the number of stars in the galaxy and through successful terms whittles the number down and down and down until we're left with an estimate for the number of civilisations we could contact. Each term says something about the things we think are important for life.

<figure><img src="/images/blog/2026/milky-way.jpg" alt="The core of the Milky Way as imaged by the Nancy Grace Roman Space Telescope: a dense field of countless stars around a glowing orange centre, threaded with dark dust clouds." /><figcaption>The Milky Way's core, from the Nancy Grace Roman Space Telescope's <a href="https://science.nasa.gov/mission/roman-space-telescope/first-images/">first images</a>. Credit: NASA, STScI, Caltech/IPAC</figcaption></figure>

Arguably of no less importance to humanity is deciding which of many possible tests to implement first.

Test automation [works]({% post_url 2026-07-27-why-does-automation-work %}) because it allows people to fix bugs when it's fastest and cheapest to do so. For it to be successful, you need to have a high-value suite of tests. But what does "high value" mean here?

What if we had a Drake Equation Of Test Automation Value? May I present The Frayke Equation:

<p style="text-align: center">V<sub>t</sub> = P &times; L &times; O &times; S<sub>v</sub> &times; S<sub>p</sub> &times; I</p>

The Value of a test is a product of its Plausibility, Longevity, Obscurity, Severity, Specificity and Immediacy. Increasing one term is never bad, but having one or more very low terms will always produce low value. Read on for definitions.

### P: Plausibility

A test that always passes is [nearly worthless]({% post_url 2026-03-23-do-passing-tests-provide-any-value %}) - it'll take up build cycles and maintenance effort, and the team will still be producing bugs, just in places without test coverage.

So the first consideration is what are the chances that this test will catch something? There always has to be a **plausible** reason for a test to exist - either because you've seen failures like this already on the project, or your experience tells you it's not unreasonable.

### L: Longevity

A test written earlier in the production process has more days before ship to catch a bug. That's more chances to fail on new changes, and generate value for the team.

**Longevity** gives even low-plausibility tests a chance to redeem themselves.

### O: Obscurity

A test covering something off the golden path, like a deep side quest, gives you confidence in a way that a test covering the start button on the main menu doesn't. Humans will notice the missing button the second the build boots. The same reasoning applies to tests with complicated or difficult repro steps, like tightly timed button presses.

This is not to say you should never write tests for the golden path! But do so knowing factors other than **obscurity** will have to help you.

### S<sub>v</sub>: Severity

A test covering a hard crash or soft lock bug is more valuable than one that covers a recoverable rare bug in one corner of the options menu. A team really wants to know the former exists, but may be willing to ship with the latter.

Once the test is live, the **severity** stops mattering: any failure is as important as any other. But when prioritising which tests to write, it's a useful factor.

### S<sub>p</sub>: Specificity

A test that is [highly actionable]({% post_url 2026-06-16-what-do-actionable-tests-look-like %}) will allow people to make fixes more easily. A broad smoke test might only tell you there was a problem while loading the level. It's faster to act on an integration test that fails because the UI didn't decrement an item count label when using a consumable.

It's possible to take a test that currently has low **specificity** and make it more useful by surfacing errors more effectively, so all is not lost.

### I: Immediacy

Running a test more frequently, because it's faster to execute or needs fewer resources, means the failure is closer in time to when the bug was committed, and so easier to fix.

**Immediacy** is different to longevity, because it's about how quickly a team can start work on fixes, rather than how many dice rolls the test gets before ship.

### What's missing?

You might be surprised that flakiness isn't on the list. A test that cannot give deterministic results should not be implemented. If an already written test becomes flaky, it should be fixed rapidly. It's not a factor here.

What else do you think I missed? Let me know over on the [Automated Testing In Games discord](https://atig.dev/discord).

### Putting it into practice

Now just like the Drake Equation, we can start with the plausibility of a test and slowly whittle down to the actual value to the team. Over the next few weeks, we'll look at how to apply the equation (I'm already regretting calling it Frayke) in different situations, and then how to balance the generated value against the costs of creating the test.
