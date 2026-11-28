# Smiduweorc

We don't have an inspiring quote, we just do half code, half insect documentary.

## Our Process:
```
Make something -> runs into problem and need tool -> finds tool to solve problem -> tool broken or a bit weird -> run into hidey hole -> make tool -> forget original project
```
---

## Why insects?
They are funny but specialized and can be surprisingly effective.

---

# The artwork

Every project has a hand-drawn mascot (look mum, I'm an artist).

They are intentionally simple.

They are intentionally a little goofy.

And yes, they're mostly drawn in Excalidraw.

---

# Opinions

Our projects generally follow a few ideas:

- Solve one problem well. A problem can be a group of related items, so this is not the Unix philosophy. When the sub-problems multiply, make an informed decision about where the boundary goes. (The mission comes first, and information helps you decide. If you lack information, decide how to get it.)
- Keep dependencies to a minimum.
- We force you to make safe, opinionated default choices.
- Ship software we'd actually want to use ourselves.
- AI is fine, so long as it is used reasonably. One human can't know everything. (No vibecoding: work is reviewed, or done by competent humans.)
- DECIDE CORE COMMITMENTS EARLY, DETAILS MATTER. Never "just do an MVP and make changes later"! (Be it a spec or anything else, this is important!)
- We are language agnostic: we use whichever language best suits the problem, pick one up whenever needed, and don't force a runtime to do something it shouldn't be doing.
- We do this for the love of the game. We never advertise ourselves, and we don't care about "establishing a userbase or community" unless there is a good reason (e.g. getting usability opinions). These libraries are for us; if you find one useful, good for you.
- We refuse blind compliance (if we adopt an RFC, there is a reason).
- We are not anti-agile, we just don't really use it.
- Have a little fun along the way.
- Our libraries are generally insects.

This is my fun corner of the internet. In a professional environment I will never use these libraries without approval, I am unlikely to ever suggest using them, and I would never impose my own ideals and goals on anyone.

---

### Specialization (more like non-specialization)
We do not specialize in security, security should be a feature. We realized that people started misunderstanding that Smiduweorc focuses on security because projects like lacewing, antlion-lacewing and cephalote exist. Again those only exist to reduce our workload.

We more so specialize in making things easier for ourselves.

> Smiduweorc is actually only ran by 1 person, but the code comes from projects from friends and myself writing code that became so repetitive we thought should become standalone libs.
> Yes, they are aware of this and approved the existence of it. I just happened to be the person we all agreed to maintain the projects for.
> Yes, there are internal versions of our own libraries on our own hosted instances of nexus or gitlab.

### Indexing
I was a bit reluctant, but the site is indexed on Google for now because of opportunities coming my way. Being findable is not advertising. I will take it down once I am done with that :C

### LICENSE(s)
We mainly use ISC, however, MIT is used in some projects that came before as they were carried over from our gitlab before we made the switch, we realized that ISC is a lot more friendly to read.

If a project uses code someone else has written or has a need to use a different license, we do what we must.

### Releasing
We intend to properly migrate to github at some point for proper provenance and handling.

### Templates
They exist for real reasons and use, not every project that we make becomes OSS by default. Some are personal, for personal use. We will likely look into curbing templates at some point or properly setting a sibling org for templates.

### Velocity and Maintanence
Some projects have a high velocity because we realize repetitive problems worth addressing. For us this is usually a copy and paste over to our libs from our codebase. Some acknowledgements tho, lacewing is a personal failure and the versions moved way too fast. (it went from a library that was supposed to help manage writing service layers for users and auth easier, got rescoped to auth only and then actually ended up in a v1. At some point we needed to work on something with FAPI compliance, but we realized that v1 had peer unfriendly contracts and errors were not well structure for that so we had to refactor, resulting in v2. V3 was a correctness fix and was the first time we properly looked at everything for DX. We are devs with opinions building things out to match our opinions and to make things easier, according to us. So yeah this was one thing that was kinda contradictory, but is more so a learning point.)
