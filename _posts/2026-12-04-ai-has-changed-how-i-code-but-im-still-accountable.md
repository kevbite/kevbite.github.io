---
layout: post
title: AI Has Changed How I Code, But I'm Still Accountable
categories:
tags: [AI, Claude, GitHub Copilot, Software Development]
description: How I use Claude and GitHub Copilot day to day, from planning epics in Jira to nested sessions, CodeRabbit reviews and agents testing my features, and why I'm still on the hook for what ships.
comments: true
---

AI has been on my mind a lot lately. I've been using it pretty heavily for over a year and a half now, and when I say heavily, I mean I plan with it and it writes most of my day-to-day code. I honestly can't remember the last time I wrote a line of code myself.

I run two meetup groups and get along to a lot of others, so I chat to a lot of developers. What surprises me is how many of them tell me they're still only using Copilot for autocomplete. So I often feel like I'm in a bit of a bubble. I thought it was worth writing down how I actually work right now, what's changed, and what I'm still trying to figure out.

## How I got here

It didn't happen overnight. My use of AI has gone through three fairly distinct stages.

### Stage one: autocomplete

My first taste was code completion, and if I'm honest, it was mostly useless for me. I was already using [JetBrains Rider](https://www.jetbrains.com/rider/), which was already amazing at refactorings and code completion. Copilot's suggestions were half ok at best, and they didn't really add much on top of what Rider already gave me.

### Stage two: "write me a class"

Next, I started asking it to generate specific bits of code. A good example is test data builders. I'd ask for something like this:

> Create me a C# test data builder for IBANs. Default it to a valid UK IBAN, let me override the country code, bank code, sort code and account number with `With` methods, and make sure `Build()` always calculates valid check digits so the IBANs pass validation.

And it'd hand me back something like this:

```csharp
public sealed class IbanBuilder
{
    private string _countryCode = "GB";
    private string _bankCode = "NWBK";
    private string _sortCode = "601613";
    private string _accountNumber = "31926819";

    public IbanBuilder WithCountryCode(string countryCode) { _countryCode = countryCode; return this; }
    public IbanBuilder WithBankCode(string bankCode) { _bankCode = bankCode; return this; }
    public IbanBuilder WithSortCode(string sortCode) { _sortCode = sortCode; return this; }
    public IbanBuilder WithAccountNumber(string accountNumber) { _accountNumber = accountNumber; return this; }

    public string Build()
    {
        var bban = _bankCode + _sortCode + _accountNumber;
        return $"{_countryCode}{CalculateCheckDigits(_countryCode, bban)}{bban}";
    }

    private static string CalculateCheckDigits(string countryCode, string bban)
    {
        // ISO 13616: move the country code and "00" to the end, turn letters into numbers (A = 10) and mod 97
        var remainder = 0;
        foreach (var c in bban + countryCode + "00")
        {
            var value = char.IsLetter(c) ? c - 'A' + 10 : c - '0';
            remainder = value >= 10
                ? (remainder * 100 + value) % 97
                : (remainder * 10 + value) % 97;
        }

        return (98 - remainder).ToString("00");
    }
}
```

So in a test, I could just write `new IbanBuilder().WithSortCode("200000").Build()` and always get back a valid IBAN. That was genuinely useful. I was still deciding exactly what I needed and where it went, but I didn't have to remember the IBAN check-digit algorithm or type out every line.

### Stage three: planning and letting it roll

These days, I'm not asking for a class. I spend my time planning with an agent, talking around a problem and going back and forth on how we'll solve it. Once I'm happy with the plan, I let it roll, writing all the code from the frontend pages through to the backend API, and all the tests too.

And honestly? I do miss writing code. I miss that positive hit when a test turns green while doing TDD. But I can't see how that's viable any more with the tools we've got. It's just far too slow compared with what an agent can do, and I'll come back to how tests still fit into all of this later.

## The tools I'm using (and what they cost me)

At work I use the [Claude](https://claude.com/) app, and for my personal side projects I use the GitHub Copilot app. I find both tools really similar to use day to day, but I use Copilot far less than Claude.

What Copilot does give me is the ability to try out models I'd never get to touch on a Claude plan. Alongside Anthropic's Claude models, the [model picker](https://docs.github.com/en/copilot/reference/ai-models/supported-models) has OpenAI's GPT models, Google's Gemini models, xAI's Grok models, Microsoft's MAI Code models, and even open-weight models such as Moonshot AI's [Kimi K3](https://blog.github.com/changelog/2026-08-06-kimi-k3-is-now-available-in-github-copilot/). It's a great way to see how the other models handle the same task.

Here's what I'm paying:

| Tool | Plan | Cost | What you get |
|---|---|---|---|
| GitHub Copilot | [Copilot Max](https://github.com/features/copilot/plans) | $100 a month | 20,000 GitHub AI Credits a month (10,000 base plus 10,000 flex) |
| Claude | [Max](https://claude.com/pricing) | £90 a month | 5x the Pro plan's usage, every 5 hours and every week |

For what I can actually get done, Claude is far more cost-worthy than Copilot. That comes down to the way Copilot now charges. On [1 June 2026, Copilot moved to usage-based billing](https://blog.github.com/news-insights/company-news/github-copilot-is-moving-to-usage-based-billing/). Instead of counting premium requests, every request now burns GitHub AI Credits based on the actual input, output and cached tokens, priced at each model's API rates. Before the switch I never used to hit the limits. Now I do.

Claude's Max plan works differently. You get a usage allowance that resets every five hours and every week, rather than paying per token. With the way I work, with long planning sessions and lots of agents running at once, that ends up being much better value for me.

## Planning is where I spend my time now

Since I'm not writing code, a lot more of my time goes on planning. I still care a lot about the quality and architecture of what gets built, so I try to be as precise as possible where it matters. That means things like how our REST APIs should be styled, how we use certain headers, how we model our domain, and how we write our tests.

A lot of that now lives in our `AGENTS.md` file. I try to keep it up to date as much as possible so the agent doesn't just go off on one doing something random.

### The day Claude wanted to swap our database

Here's a good example of why that file matters. I was chatting to Claude about how we could build text-based search into our application. It's backed by MongoDB, and at the time we had a bit of MySQL on AWS Aurora hanging around too. Rather than using [MongoDB Atlas Search](https://www.mongodb.com/docs/atlas/atlas-search/) indexes, which were sitting right there in the database we already had, Claude wanted to move everything over to Postgres.

That's quite a radical change for a search box!

Since then, our `AGENTS.md` says very directly that we use MongoDB, and that search goes through Atlas Search. That keeps Claude in check.

### What goes in our AGENTS.md

It's not just the database. Here's a trimmed-down flavour of the kind of things we spell out (with the details changed, but you'll get the idea):

~~~markdown
## Architecture
- Data lives in MongoDB. Full-text search uses Atlas Search indexes. Don't introduce another database.
- Indexes are declared in the migrations project, never created from the API.

## Domain modelling
- `Order` is the aggregate root and it's immutable: a `record` with `init`-only properties and
  immutable collections. Nothing outside `Order` changes its state.
- Every change is a method on `Order` that checks the business rules and returns an `OrderResult`.
  `OrderResult` is a C# `union` type: it's either a **new** `Order` (made with `with`) or the
  errors explaining why the change isn't allowed. Never mutate `this`, and never throw an exception
  for a broken business rule.
- Use the language's `union` declarations for results. Don't hand-roll record hierarchies, `OneOf`
  or `Result<T>` classes.
- A successful change also records a domain event on the new `Order`. The repository saves the
  order by turning those pending events into MongoDB bulk writes.
- Callers pattern match on the result. The compiler checks that the switch is exhaustive, so every
  case has to be handled.

```csharp
public union OrderResult(Order, ImmutableList<OrderError>);

public sealed record Order
{
    public required Guid Id { get; init; }
    public required OrderStatus Status { get; init; }
    public required ImmutableList<OrderLine> Lines { get; init; }
    private ImmutableQueue<IOrderEvent> PendingEvents { get; init; } = ImmutableQueue<IOrderEvent>.Empty;

    public OrderResult Cancel(string reason) => Status switch
    {
        OrderStatus.Dispatched => ImmutableList.Create<OrderError>(new OrderAlreadyDispatched(Id)),
        OrderStatus.Cancelled => ImmutableList.Create<OrderError>(new OrderAlreadyCancelled(Id)),
        _ => this with
        {
            Status = OrderStatus.Cancelled,
            PendingEvents = PendingEvents.Enqueue(new OrderCancelled(Id, reason))
        }
    };
}

// In the controller
return order.Cancel(request.Reason) switch
{
    Order cancelled => await SaveAndReturnNoContent(cancelled),
    ImmutableList<OrderError> errors => Problem(errors),
};
```

## Feature flags
- Ask whether a feature flag is needed before starting any piece of work.
- Flags are PostHog flags named `enableXxx`. Resolve them in the controller and pass a plain `bool`
  or options record down. Never pass the feature manager into domain code.

## Tests
- Integration tests use `WebApplicationFactory` against a real MongoDB in Docker, with a
  database per test host. Don't mock the database.
- Don't use snapshot testing. Assert on the behaviour the test is about.

## Test builders
Build all test data with the builders in the `TestBuilders` project, following
https://kevsoft.net/2024/11/01/building-better-tests-in-csharp-with-builders.html
- One builder per type (`OrderBuilder`, `OrderLineBuilder`, ...), with sensible defaults so
  `new OrderBuilder().Build()` always gives you a valid order.
- Add `With` methods for anything a test needs to change. They return the builder so calls chain,
  and `Build()` always comes last.
- Give scenarios meaningful names, such as `WithDispatchedStatus()` or `WithInvalidQuantity()`, so
  what counts as "invalid" is defined in one place rather than in every test.
- Nested objects get their own builders, configured with a `Func`:
  `.WithLine(line => line.WithQuantity(3))`.
- Only set what the test is about, and leave everything else to the defaults.

```csharp
var order = new OrderBuilder()
    .WithDispatchedStatus()
    .WithLine(line => line.WithQuantity(3))
    .Build();
```

## Comments
- Default to no comment. Explain non-obvious constraints only.
- No ticket numbers in comments. The reasoning belongs in the commit message and PR description.

## Pull requests
- Raise PRs through the Atlassian MCP server and always add the team's reviewers.
~~~

None of that is clever. It's the same stuff you'd tell a new engineer in their first week. The difference is that Claude actually reads it every single time.

## A day in my life with Claude

So what does my day-to-day work actually look like? Let me walk you through it.

### Planning epics with Jira through MCP

I'm normally working on two or three epics at once. In the Claude app I have a main session for each epic, where I plan out the stories. Claude talks to Jira through the [Atlassian Rovo MCP server](https://developer.atlassian.com/cloud/rovo-mcp/guides/getting-started/) (the v2 one at `https://mcp.atlassian.com/v2/mcp`). Either it loads the existing stories from Jira, or we create them as we go along while planning, and Claude keeps the epic's description up to date too.

One thing I've noticed is that I now use the Jira website as a read-only view of the world. I look at tickets there, but I never create or update them by hand any more. Claude does all of that for me. If we find something new while doing the work, I literally tell Claude to go and update the tickets in Jira so they reflect the current state.

And my god, my Jira documentation and ticketing skills are about 100x better since I started working like this.

### Nested sessions and sub agents

Once I've planned a bit of work in the main session, I get that session to spin off nested sessions to do the actual work. I've found this is a great way to coordinate things. Each nested session reports back its own progress, and the main session can push changes down to the others.

Claude handles this with [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging), where one session can pass messages to another. Say I decide to change something in the API and that means a frontend change too. The API session can message the frontend session directly, and it all just works. On top of that, each session can fire off its own sub agents for smaller jobs like digging through the codebase, which keeps every session's context nice and focused.

### Claude reviews its own code first

When a nested session has finished its bit of work, I get it to review its own code, then push it up to Bitbucket as a pull request. This is the point where I actually start reviewing the code properly.

If we've had a good planning session, there normally aren't many changes I want to make. It's usually something cosmetic that Claude decided to randomly do. When that happens, I get it to update our `AGENTS.md` so it doesn't do it again.

### Reviewing PRs like they came from a human

I review the PR exactly as I would a human's. I leave my comments on the PR in Bitbucket, then I tell Claude to go and read them through the MCP server. It works through every comment and updates the code, just like a colleague responding to a review.

We also run [CodeRabbit](https://docs.coderabbit.ai/) on every pull request, so technically there are two of us reviewing each PR. CodeRabbit writes a summary of what the PR changes, leaves line-by-line review comments, and learns from the feedback we give it. Because we've [connected it to Jira](https://github.com/coderabbitai/docs-public/blob/main/content/integrations/jira.mdx), it pulls in the linked ticket so it understands *why* a change is being made, and it checks whether the code actually meets the ticket's acceptance criteria. It can even create Jira issues straight from its review comments.

### Seeing it working before I look at the code

You're probably thinking, "but how do you know everything actually works?" Especially if you're building a website or a mobile app.

Our agents spin up the whole application locally using [Aspire](https://aspire.dev/), on whatever branches we're currently working on. Then Claude runs through the application, testing each part of the feature. One of the really nice things here is that if it hits a problem, it just goes off and fixes it.

For driving the browser, I'm currently using [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome), and that's working well for me so far. I've been to a few talks recently showing off the [Playwright MCP server](https://playwright.dev/docs/getting-started-mcp), which is supposedly faster, but I just haven't had time to try it yet. Then again, I've never found myself actually waiting on Claude in Chrome, because I'm normally off planning another ticket.

While it's testing, I get Claude to take screenshots and GIFs, and add them to the Jira ticket's description along with a write-up of what it tested. That makes my review so much easier. I want to see the feature working in a GIF or a screenshot *before* I even look at the code. If something needs altering, I can ask for the change straight away. Then I look at the code, and we refactor anything that needs it, safe in the knowledge that the agent has already written tests proving it works.

### One last run-through before production

Once the epic is done, everything's merged in and it's deployed to our develop environment, I get Claude to run over the whole feature again. Only then do we deploy it out to production.

## Tests are the guard rails

I've always been passionate about testing, and if anything, AI has made me care about it even more. The tests and all the test infrastructure around them are the guard rails for the code the agent writes.

### Self-verifying code

When the agent can run a proper suite of integration tests against a real MongoDB in Docker, the code becomes self-verifying. If a test fails, we know the behaviour is wrong, so the agent goes off and fixes it without me ever getting involved. Remember that red, green, refactor loop I said I miss? It's still happening. It's just the agent doing it now, hundreds of times faster than I ever could.

That only works if the tests are good. So the builders, the shared test base classes and the per-test databases that make good tests easy to write matter more now than they ever did.

### The time Claude randomly picked snapshot testing

Here's where it can go wrong. On one of our APIs recently, Claude decided, totally out of the blue, to start using snapshot testing. We've never done that. We've always used builders.

A snapshot test of an endpoint looks something like this:

```csharp
[Fact]
public async Task Cancel_order()
{
    var response = await _client.PostAsync($"/orders/{OrderId}/cancel", null);

    await Verify(response);
}
```

It passes, and it's quick to write. But what is it actually testing? If it fails, you get a diff of a big blob of JSON and have to work out which part of it you were supposed to care about.

Compare that to how we normally write it, with a builder:

```csharp
[Fact]
public async Task Cancelling_a_dispatched_order_returns_conflict()
{
    var order = new OrderBuilder()
        .WithDispatchedStatus()
        .Build();
    await _harness.Seed(order);

    var response = await _harness.Client.PostAsync($"/orders/{order.Id}/cancel", null);

    response.StatusCode.Should().Be(HttpStatusCode.Conflict);
}
```

We know exactly what the test is trying to prove. If it fails, we know exactly what changed and where the code went wrong. Don't get me wrong, there's a time and a place for snapshots, but this isn't it. So, you guessed it, that went straight into our `AGENTS.md`.

### Reading the tests first

There's another reason I care so much about this. Good tests are the easiest way for a human to understand an API at a higher level than reading the code.

It's how I always used to start reviewing a human's PR. I'd skim the tests first. The tests describe the change, so by the time I got to the code I already knew what it was meant to do. I do exactly the same with Claude's PRs. And if the tests don't describe the change? Then you need more tests.

## I use Claude for everything

Anything I try to do, I try to get Claude to do it. It's not just about writing code.

**Data investigations.** If I need to write a MongoDB query to check whether we need a data migration, Claude does it. I explain what I want, it writes the query, and once I've got the data back I tell Claude to create a report so I can understand the numbers. Then I question it a bit. Finally, I tell it to comment on the Jira ticket with our findings so that anyone can read them later down the line.

**Messages to the team.** If I'm figuring out a bug while chatting with Claude, I'll even get Claude to write the messages I want to post in our Teams channels. This one's weird, because everyone says I shouldn't do it. But Claude can write English and explain things in a far more condensed and precise way than I ever can. It's funny, because sooo many people have told me it's obvious I'm using AI. But really, who cares? If I can tell Claude to write up a message breaking a bug down, and even create animated GIFs highlighting the affected areas while I'm off planning something else, that frees me up for other things.

**Feature flags.** We use [PostHog](https://posthog.com/docs/feature-flags) for feature flagging, and I get Claude to create the flags too. Each flag gets a proper description that links back to the epics and stories it's flagging. Without Claude, these flags either wouldn't have a description at all, or they'd have some crappy one that wouldn't make sense to anyone except the developer who wrote it!

## I'm back to using the basics of Claude

When I first started using these tools, I'd plan a feature out with Opus, then hand the plan to a cheaper model like Sonnet to do the implementation. These days I just use Opus for both the planning and the execution. I sometimes use Fable if I'm getting it to research a bunch of stuff, but I've not really seen much difference in the quality.

### I don't bother with the slash commands any more

When I started, I was constantly reaching for slash commands to manage the conversation. The two I used most were the context ones:

| Command | What it does | Why I don't bother now |
|---|---|---|
| `/compact` | Summarises the conversation to free up context | The tooling compacts on its own when it needs to, and my sessions rarely get that big |
| `/clear` | Wipes the conversation and starts fresh | Each piece of work gets its own nested session, so there's nothing to clear |

Nested sessions and sub agents keep each task very focused, so the context window never gets that big in the first place.

### I just ask for what I want

The bigger change is that I've stopped thinking in commands at all. Most of what they do, Claude can do itself if you just ask in plain English. Funnily enough, the tooling has gone the same way. Type `/agents` in Claude Code these days and all it does is [remind you to ask Claude](https://code.claude.com/docs/en/sub-agents) to create or manage your sub agents for you!

My day usually looks like this. I've got one parent session that I plan with. We chat through the feature, poke holes in it, and break it down into chunks. Then, rather than juggling a load of terminals and commands, I just tell the parent what to do next:

> "Let's do the API bit we've planned in a nested session. Once it's done, spin up another sub agent to review the diff against our `AGENTS.md`, then come back and tell me what it found."

The parent hands the work off, keeps its own context nice and clean, and reports back with a summary. While that's ticking along, I can carry on planning the next chunk with it. It feels a lot less like operating a tool and a lot more like working with a colleague who's managing a small team for me.

Here's roughly how the commands I used to type map to what I say now:

| Instead of… | I just say something like… |
|---|---|
| `/agents` | "Create a sub agent that reviews our endpoints for missing auth tests" or "Run that bit in a nested session" |
| `/plan` | "Let's plan this out before you touch any code" |
| `/context` | "Hand the research off to a sub agent and just give me the summary" (so the context never fills up in the first place) |
| `/memory` / `/init` | "Add that to `AGENTS.md` so we don't have this conversation again" |
| `/code-review` | "Get a fresh sub agent to review this diff before I look at it" |
| `/model` | Nothing. I just use Opus for everything |

None of this is magic. Skills and custom commands have been [merged together](https://code.claude.com/docs/en/skills), and Claude can pick them up on its own when your request matches their description. Sub agents work the same way; Claude decides when to delegate based on what you've asked for. So the commands are still there if you want them, they've just become a shortcut rather than the only way in.

### I don't load the popular skills any more

I also used to have a bunch of community skills loaded, such as:

- **[caveman](https://github.com/juliusbrussee/caveman)**, which makes the agent talk like a caveman to cut down on output tokens ("why use many token when few token do trick"). It even comes with a `/caveman-compress` command that rewrites your memory files in caveman-speak to save input tokens too.
- **[grill-me](https://github.com/mattpocock/skills/blob/main/docs/productivity/grill-me.md)** by Matt Pocock, which makes the agent interview you round after round about your plan until every decision has been settled.
- **[brainstorming](https://github.com/obra/superpowers/blob/master/skills/brainstorming/SKILL.md)** from obra's Superpowers collection, which makes the agent ask you clarifying questions one at a time and propose a few approaches before it writes any code.

I don't feel the harness needs them any more. Claude questions things a lot more than it used to, and it doesn't just try to one-shot a fix. I also don't feel the need to compress my tokens down with a skill that makes everything sound like a robot. Even caveman's own README admits it only shrinks the output, and the skill itself adds input tokens on every turn.

### Custom skills for your business are a different story

Where I *do* see value is in custom skills for your own business. We've got a couple for setting up test data in our system. One takes a plain-English scenario and builds it in our develop environment by driving the real web app in a browser, one form at a time.

To give you an idea, here's a cut-down version for an imaginary online shop:

```markdown
---
name: order-scenario-builder
description: Set up test orders on the develop environment from a plain-English scenario by
  driving the real web app with the available browser tools (Playwright MCP or Claude in Chrome).
  Use when asked to create or seed test orders, customers or scenarios.
---

# Order Scenario Builder

Turn a plain-English scenario (e.g. "a returning customer with two orders, one dispatched and
one awaiting payment, and a £20 gift card") into real data on the develop environment.

## Hard rules

1. **Develop only.** Every URL must be on `shop.develop.example.dev`. If you ever land on
   production, STOP and tell the user.
2. **Never handle credentials.** If you hit a login page, ask the user to log in themselves.
3. **Prefix every customer reference with `TEST-`** so seeded data is easy to spot and clean up.
4. **Confirm before driving.** Show the user a table of everything you're about to create first.
5. **Don't invent significant data.** Use the scenario's values. Ask if something important is
   ambiguous.

## Workflow

1. Parse the scenario into an ordered list: customers, then products, then orders, then payments.
2. Show the list as a table and wait for the user to confirm it.
3. Create each entity with its recipe in `recipes/`, filling each form in one go.
4. After every save, report what was created in one line. If a step fails twice, stop and ask.
5. Finish with a table of everything created, plus links to each record.
```

This is knowledge Claude could never have picked up on its own. That's the difference for me. Generic skills try to change *how* the model thinks, and the model has caught up with them. Business skills teach it things it can't possibly know.

### Memory is brilliant, until you want to leave

We keep an `AGENTS.md` for each project, and I keep a user-scoped one too. But these days, most things about our projects get picked up automatically by Claude's built-in memory, which is really good. We've got multiple microservices spread across different repositories, and Claude now knows all their names and where to find things, without us telling it a thousand times whenever it gets confused.

That being said, it's all in *Claude's* memory. If we moved to Codex tomorrow, it'd be like starting again with a team of newly hired engineers who know nothing about our project.

## I've worked like this before

A few years ago I was a Principal Engineer at a finance company in London. I was the technical person overseeing three teams, made up of a mix of engineers, testers and product owners.

I planned out work with the teams and how they'd achieve it. I guided them towards better practices, kept them aligned, and shared new ideas, practices, tools and frameworks. I wrote RFCs and ADRs, then presented them back to the teams. I paired with people, reviewed code, built spikes and examples, chatted to other teams across the business to see how they were working, and caught up regularly with the other principal engineers.

What I hardly did in that role was write business code. I wouldn't say I directly wrote any code that shipped a feature. So maybe that's what I am now: a principal engineer of agents.

One of the good things about agents is that at home time I can give Claude a test plan we've written together and tell it to work through the plan with five agents and report back. I leave my desk, and the next morning there's a test report waiting for me. It's just like when we used to send testing off to an off-shore team back in the day!

## Is it wrong to care about the code?

I've been to quite a lot of AI talks now. Recently I went to an [ACCU York](https://www.meetup.com/accu-york/) session called "[What does it mean to be a programmer?](https://www.meetup.com/accu-york/events/317220977/)", which was really interesting. Most people in the room were using AI one way or another. Some were totally vibe-coding apps. Others were planning with AI, getting it to write the code, then going through the PRs, just like me.

Then there was one person in the room doing full Dark Factory development, where the agents build, test and ship the software with hardly any humans in the loop. That was [Chris Maughan](https://chrismaughan.com/), who has also given a talk on it at Slurp 'n' Learn. Honestly, he's the only person I know who's producing an excessive amount of products at the moment. Just look at [his portfolio](https://chrismaughan.com/portfolio/).

He explained that a year ago he was in the same boat as everyone else, but when agents are writing all the code, there's just too much of it to review. And I agree. We end up with loads of PRs, and I can spend a whole day reviewing them. Even with Claude reviewing its own work and CodeRabbit reviewing everything too, I still like to make sure the code is how I like it and that it's modelled well.

Is that wrong? Who knows?

I can feel myself heading in that direction, where maybe we don't need to care so much about the code and it's more about the feature we're shipping. But I'm still liable for what gets deployed to production. Say it "works on screen", but when we deploy it there's a subtle issue with how it's been built. Maybe we don't have rolling deployments set up for that change, and the data changes aren't compatible with the version of the application that's still running, so it blows up production. That's my fault. So I should be reviewing the code?!

## What does this mean for the job?

There's still a lot of movement in AI tooling, and loads of people are saying there won't be any developer jobs in a year's time. I don't buy that, mostly because the job has been changing ever since I started.

### The job has always been changing

When I started my career, churning out code was my whole day-to-day job. I'd take a spec some BA had written, drink some coffee, and some code would be produced.

Then I got into automated testing, doing TDD and writing Selenium tests. Then everyone started moving to the cloud. We didn't hand the ops team an MSI or an EXE to install any more, or write a change request to get a load balancer route updated. We wrote infrastructure as code, and it was deployed as part of our build and deployment pipeline.

Fast forward a bit and I was doing Product Owner roles too. Along the way, the teams I've been in have taken on more and more: owning our own security, our own build and deployment pipelines, capturing our own metrics, and even owning our own databases, making sure we had the right indexes in place. Since finishing uni, I've taken on more and more roles, because those other roles just didn't need to exist as separate jobs any more once scripting and tooling made them easier.

But the underlying knowledge was still needed, and I still think that's true today. The difference now is that if you don't know something, Claude can guide you through it.

For example, I recently built a Google Chrome extension, and I'd never built one before. Claude guided me through the whole process, and I used everything I know about good software engineering practices to tell it what I wanted. I could have done it before by reading all the docs, but it would have taken me three months. Now it took a week! It's like when we used to rack physical servers, which took months, and now we can spin up an EC2 instance in seconds.

### Your CEO isn't going to prompt Claude

The tooling does let people get a lot further, a lot faster, without a three-year software engineering degree. But in my whole career, I can't think of many CEOs who would sit there prompting Claude to build the company website, then getting Claude to walk them through building a CI pipeline to deploy it.

They *could*. But CEOs, product owners and everyone else in the business have far more important things to be doing than prompting Claude. A good engineer working with Claude is going to get there much faster.

### We're going to need far fewer of us

I don't think we're at the point where developer jobs disappear. But I do think we're going to need far fewer people.

If a company currently has a hiring list of 10+ engineers, someone in that company is seriously disconnected from the reality of how software is being developed right now. A lot of the big lists of engineering roles I see are from government departments such as the Home Office. Government is [actively trying to recruit digital, data and AI specialists](https://roadmap-for-modern-digital-government.campaign.gov.uk/leadership-talent/digital-data-and-ai-specialists/), with a new pay framework meant to be funded by spending less on external providers. I can't help but imagine these places have a lot more process to jump through than actually delivering products, and that's where a lot of the headcount goes.

To be fair, I've always thought that a team of four really well-skilled engineers who know how to develop software could easily beat a team of 30. AI just makes that gap bigger.

### So what about junior engineers?

This is the bit that worries me. If teams get smaller, companies are going to hire loads of principal and senior engineers who know everything and know how to manage a team of agents. But no one coming out of uni is going to have that kind of experience.

Interestingly, government is still investing in that pipeline. It's added Software Engineer as a role on the Digital Fast Stream graduate scheme, and had [75 software developer and DevOps apprentices start the TechTrack apprenticeship](https://roadmap-for-modern-digital-government.campaign.gov.uk/leadership-talent/digital-data-and-ai-specialists/). But if everyone else stops hiring juniors, where do the senior engineers of the future come from?

## I'm still figuring it out

There's plenty I'm still working through. Working on three epics at once is a little confusing. I'm pinging back and forth between sessions, refreshing my own memory of what I've done and checking back over things. I honestly get a bit lost sometimes. I feel like one of the AI agents when it needs its memory compacting!

I've no idea where this is all going. I'm getting through more work than I ever have, but I'm still the one who's accountable when it hits production.

What does your day look like with AI? Are you still reviewing every line, or have you moved on to a dark factory? I'd love to hear what everyone else thinks.
