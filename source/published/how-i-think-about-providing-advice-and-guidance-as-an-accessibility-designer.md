---
layout: "layouts/post.njk"
title: how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer
source: ericwbailey.website
excerpt: "Accessibility designers operate, proactively laterally, and holistically across an organization"
date: 2026-12-15
year: 2026
tags:
  - Accessibility
  - Approach
  - Design
  - Design Systems
  - Harm Reduction
  - Personal
share:
  facebookDescription: "A pie chart."
  twitterDescription: "A pie chart."
series:
  previous:
    - title: "The case for an accessibility designer vibe coding when all his coworkers are also vibe coding"
      url: https://ericwbailey.website/published/the-case-for-an-accessibility-designer-vibe-coding-when-all-his-coworkers-are-also-vibe-coding/
eleventyNavigation:
  key: {{ title }}
  parent: {{ year }}
  order: 18
---

This post was inspired by a conversation I recently had at work. We were discussing whether or not it was okay to contradict each other as a team when giving feedback during accessibility office hours.

I was a consultant for a decent chunk of my career. Consequently, I was taught to never to disagree in front of the client—this way of thinking extended to being in-house and I realized I never externalized it.

So, here’s my blog once again serving as externalized thinking.

Accessibility designers are such a rare and specialized role in our field. As such, there’s value in knowing about the different lenses they use to provide feedback on digital experiences.

## Three ways of looking at things

I like to think of there being three main ways I evaluate and provide feedback about things as an accessibility designer. These methods are:

### Conformance

Feedback is provided as objectively as possible via what the Web Content Accessibility Guidelines  (<abbr>WCAG</abbr>) allows and does not allow.

This mindset is effectively purely legally-minded. Here, I’m thinking about what creates legal liability, as well as how to provide letter-of-the law fixes.

It’s a very audit-based mindset where immediate problems get immediate solutions. As an example, I might instruct a developer to use an explicit `for`/`id` pairing on their `label` and `input` elements addresses WCAG success criterion [1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html) and [SC 4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html).

### Conventions

Conformant isn’t necessarily the same as usable.

Feedback is provided not only from a conformance perspective, but also tempered by how design decisions mesh with existing platform conventions, standards, and larger strategic decisions. This is understanding that **design is a team sport**, prioritizing a more holistic sense of consistency while also balancing conformance requirements.

Providing feedback via platform conventions often means honoring an experience’s design system, or working to update said design system to have more cross-component and pattern consistency.

An example of this is recommending that a new user flow uses the same error validation treatment and language that other forms do elsewhere on the experience.

This recommendation will involve pointing them to the design system for this new user flow.  This is because I know that it:

- Forbids only using color to indicate an error,
- Uses the proper ARIA declarations to help announce the error state, as well as the the error message to screen readers,
- Will be listed as part of a roll of all invalid input after form submission,
- Supports forced color mode, and
- Has many other small-but-important tweaks and updates that have accumulated over time.

### Opinion

My consultant background means I’ve had a lot of experience working across many different domains. I’m also an avid reader about design and development thinking and practice, and [try to obsessively stay both current and plugged-in](https://ericwbailey.website/newsletters/).

This means I have opinions and preferences as a designer, the same as any other designer on a team. These notions about what good design is may sit outside of an experience’s conventions, or even contradict them. A good mental shortcut for this mindset is “if I could fully have my way.”

An example here would be [a blanket ban on the use of input](https://www.smashingmagazine.com/2018/06/placeholder-attribute/) [placeholders](https://www.smashingmagazine.com/2018/06/placeholder-attribute/). They’re an antipattern fraught with usability and accessibility problems, and any use case it might be a contender for is better served by a different approach.

## How this plays out in the actual

How someone shows up changes based on experience and circumstance. Here’s how I’ve changed through three major arcs of career.

I’m using pie charts because you’re gonna get 100% out of me. I know that’s corny, but I really am passionate about this work. There is, however, the matter of what that 100% is comprised of.

### Tiny baby designer

I became aware of web accessibility when working one of my first design jobs. The organization that hired me was a federal government subcontractor, meaning everything we produced had to be compliant with [Section 508](https://en.wikipedia.org/wiki/Section_508_Amendment_to_the_Rehabilitation_Act_of_1973).

It was here I learned about both WCAG’s existence and its success criterion. I did not have the mental framework this post discusses formed yet, but with the gift of hindsight my approach would look something like this:

<div class="centered-media-outer">
  <picture class="centered-media-inner-1">
    <source
      media="(prefers-color-scheme: dark)"
      srcset="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/tiny-baby-designer-on-dark.svg' | url }}">
    <img
      role="img"
      alt="A pie chart with a legend. The legend values are 'Conformance', 'Conventions', and 'Opinion'. Conformance is a full teal color, conventions is pink with a diagonal line texture, and opinion is yellow with a small dot texture. Conformance occupies 70 percent, opinion occupies 20 percent, and conventions occupies 10 percent."
      src="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/tiny-baby-designer-on-light.svg' | url }}">
  </picture>
</div>

I was prioritizing conformance because it was a non-negotiable requirement for the job.

I was also [building the plane as I was flying it](https://en.wiktionary.org/wiki/build_the_plane_while_flying_it), as I was the first designer the organization had hired. The only real design conventions were the ones I set up, and they all exclusively prioritized conformance and legibility.

This meant providing source data tables to support charts and graphs, descriptive alt text, and a solid heading structure. It also meant setting up standards for maximum content widths, line height, minimum font size, etc.

### Product consultant

Here’s how I would show up as a product consultant. In this case I was a designer who was passionate about accessibility, and not an accessibility designer:

<div class="centered-media-outer">
  <picture class="centered-media-inner-1">
    <source
      media="(prefers-color-scheme: dark)"
      srcset="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/product-consultant-on-dark.svg' | url }}">
    <img
      role="img"
      alt="A pie chart. Conformance occupies 30 percent, opinion occupies 60 percent, and conventions occupies 10 percent."
      src="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/product-consultant-on-light.svg' | url }}">
  </picture>
</div>

Opinion occupies the majority, in that we were typically employed to create new experiences or completely rethink existing ones. This means that we would help to establish conventions through the design exploration process, and I’d try and bake as much conformance-related considerations in as possible.

I consider good design to be accessible design, so my decisions would often stem from a place of conformance. That was not always explicitly communicated or codified, however.

I also had a lot more leverage as an external consultant than when working in-house. I’d usually take advantage of that to set up better defaults at the foundational layer. This was often born of knowing I wouldn’t be around forever to help steward the experience, and that defaults seldom get questioned when implemented.

Examples here would be:

- Creating brand color palettes that support minimum contrast thresholds,
- Using relative units for product typography, components,
- Ensuring initial components in a pattern library use semantic markup,
- Gently steering the client away from autoplaying video,
- etc.

### In-house accessibility designer

I was hired by GitHub to work on helping to make their platform accessible. This started with deep embedding with the design system team, but later became more feature-oriented work.

#### In the beginning

When I first started out, my strategy was this:

<div class="centered-media-outer">
  <picture class="centered-media-inner-1">
    <source
      media="(prefers-color-scheme: dark)"
      srcset="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-good-times-on-dark.svg' | url }}">
    <img
      role="img"
      alt="A pie chart. Conformance occupies 20 percent, opinion occupies 30 percent, and conventions occupies 50 percent."
      src="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-good-times-on-light.svg' | url }}">
  </picture>
</div>

To me, **not needing to rely on a conformance mindset is indicative of a mature accessibility practice** and a healthy way of working and. We were looked to for our expertise, and included proactively in platform and feature work.

This way of working followed deep investment in the accessibility team. There were also top-down mandates that needed to be followed, as well as larger organizational-level accountability metrics and incentives. All of these are vital to have if you want your accessibility practice to be effective.

Furthermore, we ran a charm campaign early on to explain **the vital why behind why the advice and feedback we provided**. This means we didn’t have to fall back on conformance, what I detestably call being the “fun police.”

The examples here are all [high water marks](https://idioms.thefreedictionary.com/high-water+mark) of my career:

- The [repo file explorer](https://blog.github.com/engineering/user-experience/considerations-for-making-a-tree-view-component-accessible/),
- [Lists of Issues, Sub-Issues, and Commits](https://ericwbailey.website/published/githubs-updated-commits-page-and-the-interactive-list-component/),
- [Data tables](https://primer.style/product/components/data-table/), and
- [Link underlines](https://ericwbailey.website/published/github-now-has-a-setting-to-underline-links/),
- `[ACCESSIBILITY.md](https://ericwbailey.website/published/github-repository-landing-pages-now-show-an-accessibility-tab-if-provided/)` [support](https://ericwbailey.website/published/github-repository-landing-pages-now-show-an-accessibility-tab-if-provided/),
- A lot of fixes for [customer-reported issues](https://blog.github.com/changelog/2024-09-23-heading-elements-added-to-project-board-views/) that had a direct impact on their quality of life.

#### Towards the end

This was the best job I’ve ever had, up until it wasn’t.

On a long enough timeline most organizations figure out they can wriggle out of their own self-imposed mandates. It is an unfortunate and common thing for accessibility practices, and GitHub was no different.

This was combined with an inarticulate frenetic push for total AI adoption, where its use became the only metric that was valued. This was coupled with a manager who both distanced themselves from accessibility in order to try and protect their career, and also tried to not-so-subtly replace me with [the agent I architected](https://blog.github.com/ai-and-ml/github-copilot/building-a-general-purpose-accessibility-agent-and-what-we-learned-in-the-process/).

Here, accessibility became a performative, lip-service practice and my tactics had to adapt:

<div class="centered-media-outer">
  <picture class="centered-media-inner-1">
    <source
      media="(prefers-color-scheme: dark)"
      srcset="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-bad-times-on-dark.svg' | url }}">
    <img
      role="img"
      alt="A pie chart. Conformance occupies 80 percent, while opinion and conventions occupy 10 percent each."
      src="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-bad-times-on-light.svg' | url }}">
  </picture>
</div>

**Conformance became the priority** via [the lens of harm reduction](https://ericwbailey.website/published/harm-reduction-principles-for-digital-accessibility-practitioners/). You can only help people that want to be helped, and I was boxed in. Trying to figure out ways to keep a minimum baseline of accessible across an ever-increasing surface area of vibe-coded products and features became the name of the game.

I also think [one of AI’s functions is an accountability sink](https://www.theatlantic.com/podcasts/2026/06/how-to-think-about-ai-before-its-too-late/687644/#:~:text=Doctorow%3A%20Yeah,fault,-%2E), and this definitely impacts accessibility efforts here. That is a different post for a different day, however.

## That’s all well and good, but why are you telling me this?

Most organizations still functionally operate in silos, despite thinking they may not. Here, know that **how you are perceived is often shaped by how your efforts manifest** as artifacts others engage with.

Additionally, most organizations introduction to accessibility also stems from a terrible first impression. Someone you have never heard of tells you all your hard work is bad via a set of inscrutable rules you’ve never heard of, and then you get a pile of difficult bugs to fix and designs that need updating.

Speaking in generalities:

- Businesses view in-house accessibility as risk management that’s net-cheaper than a lawsuit.
- Project managers view accessibility as a box to be checked.
- Designers view accessibility as something that makes their work ugly.
- Developers view accessibility as friction that slows down shipping.

Despite that, [**accessibility designers operate, proactively laterally, and holistically** across an organization](https://buttondown.com/nic-steenhout/archive/accessibility-getting-dropped-in-the-process/).

We are more than just the person who gripes about color contrast ratios or draws focus order annotations. We can inform approach, strategy, visual design, and code because **that is what effective accessibility work demands**.

Because of this, **successful accessibility designers operate like consultants**.

They need to **observe organizational processes and dynamics and adapt their strategy** to effectively address the negative perception each part of the organization might have when engaging with them. This adaptive act of making allies and smoothing out rough edges is all in the service of a vital outcome: enabling disabled people to use your digital experience.

## In-house accessibility designer, redux

I am once again serving as an accessibility designer, working on a complex “system-of-systems” design system.

The conversation about disagreement made me realized I carried my last method of thinking forward, despite it not serving me. I’m now operating more like this:

<div class="centered-media-outer">
  <picture class="centered-media-inner-1">
    <source
      media="(prefers-color-scheme: dark)"
      srcset="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-redux-on-dark.svg' | url }}">
    <img
      role="img"
      alt="A pie chart. Conformance occupies 30 percent, opinion occupies 40 percent, and conventions occupies 30 percent."
      src="{{ '/img/posts/how-i-think-about-providing-advice-and-guidance-as-an-accessibility-designer/accessibility-designer-redux-on-light.svg' | url }}">
  </picture>
</div>

I think that’s a healthy spot to be. Working with, and on the design system with a mind to both conformance and usability. But also an environment where my opinions as a specialist designer are considered and incorporated.

## Wrapping up

On the opposite side of all of this, **talk to an accessibility designer about how they think about and approach the work**. Their capabilities might be limited by perceptions and processes that artificially constrain what they are able to do, as well as how they’re able to go about doing it.
