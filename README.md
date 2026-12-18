# AI Website Copy Generator for Local Businesses

**Future Interns | Prompt Engineering Task 1 (2026)**

A reusable set of prompts that turns a short client brief into website copy: homepage, services
page and calls to action.

**[View the demo website](https://shivanivayadande.github.io/FUTURE_PE_01/)** |
**[Read the prompts](prompts/)** | **[Read the copy](curl-craze/)**

[![Curl Craze demo website](screenshots/homepage.png)](https://shivanivayadande.github.io/FUTURE_PE_01/)

## The problem

Local businesses often lose customers because their website is unclear, sounds like every other
website, or never says what to do next. Asking an AI to "write website copy for my salon" usually
repeats the problem, because the AI knows nothing specific about the business.

## Business chosen

**Curl Craze Beauty Parlour, Moje Aali, Lohegaon, Pune**

Curl Craze is a real local parlour, featured here with the owner's permission. The packages and
prices come from the parlour's own poster and can change.
Facts that are still missing are listed in the [client brief](curl-craze/brief.md) instead of being
made up.

The demo website is a project sample, not the parlour's official website.

## Prompt logic

```mermaid
flowchart LR
    A[Client brief] --> B[Master prompt]
    B --> C[Homepage prompt]
    B --> D[Services prompt]
    B --> E[CTA prompt]
    C --> F[Self-review prompt]
    D --> F
    E --> F
    F --> G[Final copy]
```

| Step | File | What it does |
|---|---|---|
| 1 | [Client brief](prompts/04-client-brief.md) | Collects the facts, including the problem customers arrive with |
| 2 | [Master prompt](prompts/01-master-prompt.md) | Sets the AI's role and writing rules |
| 3 | [Section prompts](prompts/02-section-prompts.md) | Write one page section at a time |
| 4 | [Self-review](prompts/02-section-prompts.md#prompt-d-self-review) | Lists problems first, then corrects them |

The [tone guide](prompts/03-tone-guide.md) adapts the same prompts to other types of business.

## What makes these prompts different

| A basic prompt | This system |
|---|---|
| Gives only the business type | Gives services, customers, their problem and what sets the business apart |
| Lets the AI fill gaps by guessing | Makes it write `[ADD: ...]` when a fact is missing |
| Says "make it unique" | Uses a swap test: if a competitor could use the line, rewrite it |
| Asks for the whole website at once | Gives each section its own goal and format |
| Accepts the first answer | Reviews the copy against a checklist |

## Sample of the copy

> ### Clean-up Package | ₹999
> For skin that has seen too much Pune sun.
>
> **What's included:** D-Tan clean-up, full hand wax, underarm wax, half leg wax, eyebrows and upper lip.
>
> **Why choose Curl Craze:** you get everything in the ₹599 package plus a D-Tan clean-up, for ₹400 more.

Full copy: [homepage](curl-craze/homepage.md), [services](curl-craze/services.md),
[calls to action](curl-craze/cta.md)

## Same approach, different tones

| Business | Tone |
|---|---|
| [Salon](tone-examples/salon.md) | Friendly and playful |
| [Café](tone-examples/cafe.md) | Warm and relaxed |
| [Clinic](tone-examples/clinic.md) | Professional and calm |
| [Agency](tone-examples/agency.md) | Professional and direct |

These four are fictional businesses, included only to show the range of tone.

## Use it for a new client

1. Fill in the [client brief](prompts/04-client-brief.md) with the business owner.
2. Put the answers into the [master prompt](prompts/01-master-prompt.md) and send it to an AI assistant.
3. Send prompts A, B and C in the same chat, then prompt D to review the result.
4. Ask the owner to check every fact before publishing.

## My experience

I worked on this task on a laptop with Claude's help. I chose my aunt's parlour as the business,
asked for her permission, and shared the real packages, prices and location. Claude helped write
the prompts and the copy, and built the demo website.

The first version used made-up details. When I shared the real ones, the copy and the website
changed completely. That showed me how much an AI's answer depends on the information we give it.
I also had to decide what should be public, so I kept the parlour's phone number out.

Completing this task felt challenging and adventurous. Seeing a website come together for a
business I know was my favourite part.

**Shivani**

## Tools used

- **Claude** for the prompts, the copy and the demo website
- **HTML, CSS and JavaScript** for the demo website
- **GitHub and GitHub Pages** for publishing
