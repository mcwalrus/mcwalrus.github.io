+++
date = '2026-09-18T17:28:04+10:00'
draft = true
title = 'How I Think About Skills'
+++

## Why Skills?

I thought it would be worth describing how it is that I think about skills. I see a lot of AI usage from other people which don't really consider this. There's people I've met that are willing to spend $10,000 per month or more on AI tokens before they consider the fact of how they could optimise their token expenditure. Token-optimisation has been a strategy I've been considering from about since April. Here is some general patterns for what I have learnt so far.

## What are skills?

Skills - specifically for AI agents - can be thought as an index on any sort of prompt or knowledge of a particular system or technology that you want to use multiple times. As engineers and programmers, we love indexes as a form of filing when trying to solve large problems. We tend to use them as a means of optimisation and for applications for where for AI, this is no different.

# Skills format

There are various implementation of the skills format which is harness specific.

The general format can be found:  <https://agentskills.io/specification>

Where the format of a skill is really easy to understand:

```yaml
# SKILL.md
---
name: ...
description: ...
---
<content>
```

This might be how it is referenced for a directory:

```bash
tree skills/plain-english -L 2
skills/plain-english
└── SKILL.md
```

Or we might provide skills with nested references:

```bash
tree skills/modern-web-guidance -L 2
skills/modern-web-guidance
├── guides
│   ├── accessibility
│   ├── built-in-ai
│   ├── css
│   ├── forms
│   ├── html
│   ├── js
│   ├── performance
│   ├── privacy
│   ├── security
│   ├── ui-atoms
│   ├── ui-behaviors
│   ├── ui-components
│   ├── visual-design
│   └── webmcp
└── SKILL.md

16 directories, 1 file
```

One of the broadest examples I could come up with:

```yaml
# SKILL.md
---
name: tell-me-more
description: Simply asks the question "That's interesting. Tell me more?". --- 
That's interesting. Tell me more?
```

You can literally put anything together for these skills. For this skill above, the idea is to have an agent continue on it's train of thought when relevant. Your agents can go into some fairly deep rabbit-holes, but you may consider this when agents are on a positive train of ideas.

## What should your skills include?

Consider your codebase or workspace from the perspective of an AI who has no prior knowledge to investigating how you work. What is it that they should know so they can get into the code base and effectively learn from everything they need to know from scratch? Skills should be the pointer or set the direction in terms of how an AI agent should go about that process organically.

What assumptions or knowledge do you, do you make every time you look at a code that an agent would go, have to go and learn? What knowledge do you know that sits outside of the code base which is relevant for the task at hand you have asked your agent to try and solve?

problem but misses key points of data or context, you can be
sure that the model will only make assumptions, uh, to provide
you results based on what you have presented.

It's important that your skills include any prior information
that is relevant or specifically processes agents need to
perform in order to retrieve relevant context and then the
order necessary. And to provide the gathering of context
in a way that should make sense or is reasonable for you.

## When to use skills?

There's a good distinction between doing the work yourself to
build your own skills versus borrowing skills off the shelf!

In the software programming community, there's a really common
notion that any problem that you are trying to solve has
probably been done better by someone else before you. I would
implore people to always try and search for example references
before looking to create their own implementations unless your
approach is very specific in nature or circumstance.

Maybe you find yourself typing out the same phrase over and
over again. Maybe there's a pattern, for which you should
adopt skills

## Problem solving with skills

Sometimes we like to think that the models are generally smart and should know a set of concepts through their underlying base intelligence. However, we can be a little bit more out of them if we prompt them or prime them with existing knowledge using skills.

It's useful to explain what all the relevant options
are when creating models. For example, diagrams from Mermaid
might be applied better if an example of all relevant diagrams
are explained or suggested to the model before the model
engages in trying to diagram up a representation of what
you've asked for

## Finding new skills

<https://github.com/vercel-labs/skills>

Vercel is probably my favorite way to go about
investigating new skills. The search is really useful, uh, as well
as a quick Google search, uh, related to your technologies,
which you use.

```bash
npx skills@latest search
```

Then just search for a keyword based in your task. You should get
some good matches.

## Modular architecture for skills

If we consider that we're developing a platform which runs a
couple tens of services or maybe a couple hundred, we need to
consider how it is that our skills are set up for our
environment to explain our environment.

different ways using 20 different languages, it is very hard
for a skill to generalize to any one of those services. On the
other side, we might consider writing all our applications
within a single language, such as Go, using gRPC modular
contract referencing, where any agent can reference the same
skill which describes any of the thousand services that we are
maintaining.

Modularity and enforcing standards is an important way to get
the most out of your skills and your agents if you can explain
how it is the service is architected and set up.

Likewise, we can apply this train of thought to any sort of
service or instrumentation. That might be collection of
metrics, logs, or traces, all of which are extremely valuable
and data-rich information to AI in cases of debugging and
solving problems.

For example, we might use a service template to start as the
base representation for all services which an engineer will
create. This is a valuable proposition as we can generate a
reference skill from the service template, which can then
apply across all services.

## Under-specified Skills

problems using the indexes of skills. If a process is mapped
out entirely well, an agent should know everything of how to
collect the information and all, all the way through to
evaluating the decision process for what should oc-- what
change should occur. If this is underspecified, the agents
will see gaps, and the dumber the agent, the more likely it is
to go off track of where you're trying to steer a presented

However, even our smartest models might not be able to solve
our problems if they do not provide the context they need.
Therefore, in order to save on your token expenditure, it's
worthwhile testing some tricky problems with your dumbest
agents to understand and verify how much of the code base or
your processes are documented for the agents if they are
relevant to solving a specific problem.

Smarter models can make up for underspecified skills as they
will generally know a set of practices for where best to
search through your code base in order to solve problems, and
probably more willing to admit the limitations of their
knowledge compared to dumber models

## Over-specifying Skills

On the other side of this, over specified skills can pollute
the context window where it is unreasonable. Uh, there are
different strategies which you can take to eliminate this, uh,
but primarily this is not to include more context or
information than you need to in any given skill

Once you've described a skill, it might be worth having the
agent describe the skill back to you in order to see if it
provides it in a more clearer, uh, and concise definition. If
so, you can pick the relevant bits and put them together back
into your own skills.

Over-specified skills for smarter models can be extremely
costly for tokens for the expensive models. However, if models
that are less smart can manage to solve problems using more
context through a suite of skills, then that should be a
considered solution in order to solve problems in a particular
fashion. Depending on your line of coding, uh, it can be really
worthwhile to consider this

## Skills for specific technologies

Depending on the technology, the problem that you're trying to
solve, there might be a really good technology which fits the
bill in order for how to solve your problem. Not only using
the right technology, but layering your agents with the skills
that are reasonable in order to understand the technology is
an effective way to get the most out of your given approach
when you are trying to solve a given problem.

An example of this would be DuckDB for analytical search
queries. DuckDB is a fantastic in-process data analyst tool to
understand a range of numerical and non-numerical data. It's
really DuckDB is a really well integrated CLI tool which comes
with some really nice local UI rendering for personal
visualization but also some really good skills which help
describe for agents how to use the tool natively

Skills should provide really clear context for how the CLI
tools work for yourself. If you don't understand what is being explained
for how these tools work, it's likely that your agents will
also struggle to understand why these skills will work. Some
anti-patterns here can be specifying specific dates, times, or
versions, in which case I would recommend issuing notices to
maintainers to remove specific versioning or dependency
concerns.

##
