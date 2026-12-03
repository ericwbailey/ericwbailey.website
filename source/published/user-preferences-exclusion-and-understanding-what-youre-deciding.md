---
layout: "layouts/post.njk"
title: User preferences, exclusion, and understanding what you’re deciding
source: ericwbailey.website
excerpt: "Just because a user preference exists does not mean someone who could benefit from it is using it"
date: 2026-12-02
year: 2026
tags:
  - Accessibility
  - Approach
  - Assistive Technology
  - Color
  - Inclusion
  - User Queries
attribution: "Thank you to <a href='https://www.soren.work/'>Soren Hamby</a> and <a href='https://janmaarten.com/'>Jan Maarten</a> for their feedback and ideas."
share:
  facebookDescription: "An enabled switch toggle."
  twitterDescription: "An enabled switch toggle."
eleventyNavigation:
  key: {{ title }}
  parent: {{ year }}
  order: 17
---

This is an article about user preferences. It is also about **the larger framework of decisions designers sit inside of** when employing them, and the outcomes that they can create.

I wrote this article because **the power dynamics and downstream effects surrounding user preferences** is something multiple accessibility practitioners I know are aware of. My, and their thinking about these dynamics and end results is worth being aware of.

Discussing the concerns that surround how user preferences are introduced can also be, ahem, counterproductive to healthy working relationships when brought up in the moment. So, I am writing it out here instead for people to read and digest at their own pace.

## What are user preferences?

For the uninitiated, [user preferences are different modes you can set in your operating system to help you use a digital device](https://www.tempertemper.net/blog/respecting-your-users-preferences). Examples include, but are not limited to:

- Dark mode,
- Reduced motion,
- Reduced transparency,
- Increased contrast,
- Forced colors,
- etc.

<figure
  role="figure"
  aria-label="Note that these right click menu options are different for different browsers, that the native menu can exist outside the browser’s viewport, and that this sweatshirt is incredible.">
  <img
    alt="A switch toggle with a label that reads, 'Reduce transparency' set to the on position. A border is drawn around it to both call attention to it and distinguish it from the rest of the macOS Accessibility system preferences. Screenshot."
    loading="lazy"
    src="{{ '/img/posts/user-preferences-exclusion-and-understanding-what-youre-deciding/macos-preference-reduce-transparency.png' | url }}" />
  <figcaption>
    The reduced transparency user preference on macOS.
  </figcaption>
</figure>

All of these user preferences enable, improve, and enhance someone’s ability to operate digital experiences. Consequently, they can be considered assistive technology.

However, **someone enabling user preferences isn’t a given**. This is worth emphasizing because **the existence of user preferences can also serve as an excuse** during the product or feature design process.

## Just because a user preference exists does not mean someone who could benefit from it is using it

There are a whole host of reasons as to why this is. Here’s a few:

- Low digital literacy means someone does not know how to navigate to their operating system preferences, or that said preferences even exist in the first place.
- Someone might not know they have a disability, and consequently will not seek out a related user preference.
- Related, [internalized ableism](https://ericwbailey.website/published/accessibility-preference-settings-information-architecture-and-internalized-ableism/) means someone does not think the accessibility section of operating system preferences applies to them.
- A device might be locked down by someone’s employer, with large swaths of functionality set to be restricted.
- A device may be shared due to economic circumstance, where individuals in disadvantaged communities share a device or access one from locations like a public library or shelter.
- A device’s operating system may not be updated to a version where support for the user preference was added.
- etc.

## An example of where the existence of user preferences gets abused

A common example I’ve had to contend with is color contrast.

A common response to contrast issues being brought up is to propose setting a high contrast theme that kicks in if someone has [the increased contrast user preference](https://www.a11yproject.com/posts/operating-system-and-browser-accessibility-display-modes/#increased-contrast-mode) enabled. This is done in an attempt to avoid [the minimum contrast ratio demanded by the Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) requires.

More abstractly, this response enables a designer avoiding deeper inquiry into their sense of aesthetics. This in turn avoids questioning how personal opinions around taste impact the audiences they ultimately serve.

The reason why a low-contrast-experience-as-default is a non-starter is obvious if you understand [what the spirit of WCAG is getting at](https://www.w3.org/TR/WCAG22/#distinguishable). It is also why a website offering an increased contrast theme switcher using color values in the UI that are too low contrast is also not a viable approach.

That reason is low contrast content in its default state may be unable to be perceived. And **if it cannot be seen, it cannot be read or used**. It’s as simple as that.

These examples, and other related ones compels a change of mindset.

## Accessible by default, opt-out by choice

Disability intersecting with digital experiences creates a range of outcomes from mild annoyance, to hard barriers, and even direct harm. This intersection compels an approach that means **proactively accommodating the widest swath of unknown people with unknown preferences, capabilities, devices, and circumstances as the default**.

Another example: I know someone who had a seizure because of a full-screen animation a website played. The animation implementation itself honored a reduced motion user query. However, the person did not know that the reduced motion user preference existed and consequently did not enable it. **Are we to blame them?**

People who work in the digital accessibility space are already aware of this accessible-by-default approach. It is why the WCAG is phrased the way it is. As a positive example of this, this is [why GitHub underlines its links by default now, but also enables you to switch link underlines off](https://ericwbailey.website/published/github-now-has-a-setting-to-underline-links/).

However, this [accessible by default, opt-out by choice mindset](https://ericwbailey.website/published/thoughtbot-com-dark-mode-and-other-user-preferences/#better-defaults) isn’t always present for designers. This brings about three tough, yet vital questions that need to be asked, and this article’s format is a safer way to provide **the larger surrounding context of why** they need to be asked.

## Who do you want to exclude?

[Asking this question in a structured way](https://design.scotentblog.co.uk/who-are-we-willing-to-exclude/), in good faith at the beginning of a project is a great way to help build awareness and consensus.

This question is what an in-house accessibility practitioner is likely thinking when they hear a proposal to present an accessible alternative hidden away under a user query. I will also note that asking it directly at later stages of the design process isn’t feasible in most professional environments.

## What are you deciding?

Here’s another question your peer really can’t ask in the moment. Accessibility practitioners tend to think of their work as an output coming from an ethical or harm prevention way of thinking.

Unfortunately, this kind of thinking isn’t always the most compelling or effective strategy in contemporary business culture. Because of this, there are three more pragmatic lenses we can view design choices through:

### Usability

Constraining the methods of operation of a digital experience to work in only the ways you personally use something is a decision. And that decision limits how usable the experience is to others.

In opposition to this artificially-applied constraint, **conferring the ability for someone to efficiently navigate and take action on a digital experience** is one of the main jobs you have as a designer. This applies to both the public and private sectors.

### Profitability

Another main job of designers working in the private sector is to enable the creation and continuation of profit, and profitability is impacted by usability. To that point, poor usability leads to less profitability if your product is actively competing in the market.

Consequently, choosing to limit usability also chooses to limit profitability. Here, in the context of lucrative [SaaS](https://en.wikipedia.org/wiki/Software_as_a_service) contracts I would like to call out both [the tyranny of the majority](https://en.wikipedia.org/wiki/Tyranny_of_the_majority) and also the correlations between [age, disability](https://social.desa.un.org/issues/disability/disability-issues/ageing-and-disability), and [decision-making power](https://www.kornferry.com/insights/this-week-in-leadership/the-graying-corner-office).

### Law

At the end of the day it is a court—and not you—that decides whether or not a barrier is present for a disabled person using a service. Here, know two things:

1. There is also plenty of [precedent in the private sector in the United States](https://en.wikipedia.org/wiki/National_Federation_of_the_Blind_v._Target_Corp.) to draw from, and also
2. WCAG helps inform how to avoid many forms of barriers in digital experiences.

I am not going to say that you are choosing to break the law when you lead with an inaccessible default. However, I will say that a jury might.

## Where do you want to place the burden?

Learning about and enabling user preferences takes effort. Forcing disabled people to fiddle with obscure operating system preferences places the burden on them to get basic accessibility accommodation.

## Also know

It is a fallacy to assume the presence of an active user query means someone is accommodating their disability.

For example, I use a reduced motion media query on my laptop and phone because I am impatient and want OS transition effects to get out of the way and take as little time as possible.

As alluded to earlier with my comments on age and decision-making power, it is also a fallacy to assume the presence of disability or use of a user query means a lack of ability, competency, or value. This mindset is largely due to how pervasive ableism—and how it shapes ideas about disability—is in our culture.

## Try sitting with this

To quote my friend [Soren](https://www.soren.work/):

> User preference settings or accessibility settings cannot replace our responsibility to design and build accessible apps and websites.

The ideas and viewpoints shared in this post article are something you may not be exposed to due to both a historic lack of disability theory in design education, and also a lack of organizational prioritization of accessibility in design practice.

Your ideas and values may be challenged by this, as well as your aesthetic sensibilities. Spend some time reflecting on why you feel this friction and unease, as well as the power and responsibility you wield as someone who creates digital experiences.
