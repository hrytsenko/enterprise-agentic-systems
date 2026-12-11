# Agent instructions

## Vision

A lean guide for managers and staff engineers to talk about enterprise agentic systems and judge what it takes to run them. It gives a clear foundation, not a shallow overview, deep enough to connect business needs with technical approaches. The guide focuses on enterprise capabilities, which a large organization sets up once for many teams, and describes what the organization runs rather than what vendors offer. Pages mention vendors only where a decision depends on them.

The home page sets the scope: agents that do business work, not how teams use agents across the software development lifecycle (SDLC), and not how they build, host, and evaluate agents of their own. Examples and data come from business work, and software work appears only where it concerns agent assets.

The guide speaks about agents with high autonomy that work in a secure environment. It explains what each control does, not where it falls short, because defense in depth covers that. It also leaves out a person approving each action, because that defeats the autonomy.

## Audience

Managers and staff engineers. They judge whether a customer request fits current resources and expertise, or needs more. A detail stays if it changes the cost, the risk, or who has to own it, and solution details beyond that stay out.

## Content

The guide is split into topics, one page for each part of agentic systems: agents, models, and data. Each topic is self-sufficient: it can be read alone and in any order, so topics do not link to each other, and navigation comes from the sidebar. A topic's title names the demanding version of a capability.

The home page gives a brief intro, the scope, the reasons that span the parts, such as data terms, and the teams that the parts need. A topic repeats such a reason only as a clause, where a decision depends on it.

Within a topic, each term is defined once, where it first belongs, and is bold there. When a topic needs a term that another topic explains in depth, it explains the term only as far as the topic needs and leaves the depth to the other topic. Terms common to the whole guide, such as agent, model, token, or MCP, need no explanation outside their own topic.

## Topics

A topic is split into an intro that gives the whole picture and subtopics that give the details. The intro defines the topic and names its three subtopics in one sentence, with a clause on what each does. Each subtopic is a capability that the organization sets up for many teams: it has real tooling, takes expertise to run, and brings value to the business.

Subtopics follow the order in which the intro names them. Each opens with a short paragraph that explains the capability and repeats its term in bold, then lists its three most important aspects, saying what each is and how it works. The aspects build on each other, and a closing paragraph can explain what spans them. A subtopic ends with a reference product, saying which of its aspects the product covers and, where it needs them, which separate services it works with. Editions and prices are left to due diligence. Free and open-source software (FOSS) is preferred, but not required.

## Takeaways

A Takeaways tip (`:::tip[Takeaways]`) closes a topic's intro. It is not a summary but two takeaways that significantly impact decisions or require actions: first what the organization has to do, its governance, then what it has to run, its platform. The deck's closing slide groups the takeaways of all topics by these two. Each is a bold title of two words, an action and its object, followed by one sentence that gives the reason and what follows from it. Readers may stop after the intro, so each takeaway stands on its own, without terms that only the subtopics explain.

## Diagrams

A topic's intro can have one diagram, placed right before the takeaways, which shows how the three subtopics work together. It illustrates what the page says and adds nothing to it. Solid boxes are the subtopics, and dashed boxes are what they work with.

A diagram is a D2 specification and the SVG rendered from it: change the specification, render the SVG, and commit both. Rename or remove them together.

## Slides

The deck presents the guide, which people then read on their own. A slide is not a copy of a page but serves the presentation: it can reword, summarize, and reorder the content, but it cannot contradict or extend it. When a slide needs something that the guide does not say, the guide changes first, and when the guide changes, the slides that depend on it change too.

Extending means adding a claim, an AI term, or an AI concept that the guide does not have. Other wording is free where it makes a slide clearer or fits its layout. A summary keeps the conditions that a statement depends on, because without them it can contradict the guide. A slide shows diagrams from the guide, never its own.

Each topic takes five slides. The first has a short intro, the three subtopics in one sentence each, and the topic's diagram. Then each subtopic has its own slide, and the last slide has the takeaways. They close the whole topic here, not its intro as in the guide, because the audience sees every slide.

The deck is slides-first: the presenter reads the content from the slides, not from speaker notes.
