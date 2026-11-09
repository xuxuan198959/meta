#### Q1: "Tell me about a time you had to deliver difficult feedback to a senior engineer or peer." (A-feedback)

> **Situation**: At Kaamel I built an AI assistant that answers enterprise security
> questionnaires. Early on, users and the lawyer in our founding group gave the same
> feedback: "it's not smart enough." There were no examples, just the verdict.
>
> **Task**: The lawyer was a founder and the domain expert, so her judgment carried a
> lot of weight. But I couldn't act on "not smart enough." I had to tell her the
> feedback wasn't actionable, without it sounding like I was brushing off the
> criticism.
>
> **Action**: I talked to her one-on-one. I started by agreeing the problem was real.
> Users were saying it too, so I wasn't there to defend the product.
>
> Then I was direct. I said I couldn't fix "not smart enough," because I didn't know
> which problem it meant, and different problems need different fixes. To know what
> my action item was, we needed real examples and to focus on one specific thing at a
> time. She agreed that made sense.
>
> So we sat down together with questionnaires the assistant had completed and went
> through every answer that had been rejected. We sorted them into groups, and three
> stood out:
> - **No source**: there was no answer in the customer's documents.
> - **Guessed answers**: the model filled the gap with something plausible.
> - **Outdated policies**: the answer was right for an old version of a policy.
>
> Each group needed a different fix. For guessed answers, we grounded every answer in
> the customer's knowledge base, the ground truth, instead of the model's general
> knowledge. For outdated policies, we refreshed the policies so the system answered
> from the current version. And for questions with no source, we made the system say
> so openly and hand the question to a person, instead of guessing.
>
> **Result**: The acceptance rate went up [FILL: from roughly X% to 85%, measured by
> the customer's own accept / edit / reject click]. "Not smart enough" became a clear
> list of failure types, each with an owner and a fix. And we delivered a product with
> quality customers would accept, together. She went from a critic to someone working
> on the fix with me.
>
> **Learning**: Telling someone senior that their feedback isn't actionable is
> awkward, because it can sound like you're dismissing them. It lands when you agree
> the problem is real, say exactly what you need, and then do the work alongside them.

*Follow-up: "How did she react when you said it wasn't actionable?"* She agreed it
made sense. Being clear about why helped: I wasn't rejecting the criticism, I was
asking for the version of it I could act on.

*Follow-up: "Isn't it her job to give clearer feedback?"* No. She's a lawyer, not a
product manager. Turning her judgment into requirements was my job. I just needed raw
material to work from.

*Follow-up: "Why categorize instead of fixing answers one by one?"* Fixing answers
one by one never ends. Each category pointed to one root cause and one fix, and a fix
covered every future answer in that group, not just the one we were looking at.

#### Q2: "Describe a time you lost trust with a stakeholder. How did you rebuild it?" (T)

> **Situation**: Kaamel is a startup, and early on our testing and release process
> wasn't standardized. That was fine with a couple of engineers. As more engineers
> started contributing at the same time, their changes began colliding. In one
> release, someone's new code overwrote our knowledge base indexes with older data.
> The knowledge base no longer matched the customers' documents, so the questionnaire
> answers came out wrong and strange. Several changes had gone out together, so we
> couldn't tell at first which pull request caused it. Customers told us we didn't
> look professional.
>
> **Task**: A senior engineer and I took on building a proper release process. For
> me, the goal was winning back customer trust. An apology wouldn't do it. Releases
> that stopped breaking would.
>
> **Action**: First, I was honest with customers about the cause. I didn't call it a
> glitch. I told them it came from collisions between different developers' changes,
> which meant our process was the problem, and that we were fixing the process.
>
> Then we fixed the root cause. We built a release pipeline where you can't move to
> the next stage until the one before it is done. If tests haven't passed, the change
> doesn't move. And nobody can skip the beta stage and go straight to production. The
> tests cover unit, integration, and load testing for anything on the request path.
>
> Every change goes through that pipeline on its own, as the smallest unit. That fixes
> the exact problem we had. If something breaks, we know which change did it, and we
> roll back only that one. Every change also has to be backward compatible, so a
> rollback is always safe, and it goes in a changelog: what changed and how to undo it.
>
> I also set the bar for what "done" means. A feature isn't done until it can be
> operated and maintained, with logs, metrics and alarms. If we take a shortcut to hit
> a date, we write it down as tech debt and clean it up quickly.
>
> **Result**: The number of incidents dropped, and since then we've had no incidents
> caused by this kind of mistake.
>
> **Learning**: You don't rebuild trust with a promise, you rebuild it with a track
> record. Being honest about the cause bought us time. The pipeline earned the trust
> back.

*Follow-up: "Didn't the gates slow the team down?"* Each release takes a little
longer, but debugging a batch is far slower. Small, gated changes are quick to verify
and quick to undo.

#### Q3: "Give an example of when you were vocally self-critical about a mistake you made." (T, your side)

> **Situation**: I was a founding engineer at Kaamel. With only a few engineers, an
> informal way of building and shipping worked fine. As the team grew, people's
> changes started colliding. In one release, someone's change overwrote our knowledge
> base indexes with older data, the questionnaire answers came out wrong, and
> customers told us we didn't look professional.
>
> **Task**: The change wasn't mine, so the easy version of the story was "one
> engineer shipped a bad change." But the real failure was mine. As a founding
> engineer I'd shaped how we built and shipped, and I never revisited that as the team
> grew.
>
> **Action**: I didn't point at the engineer whose
> change it was. Anyone could have made that mistake, because nothing in our process
> stopped it. I named my own mistake: I'd planned for the product to scale, but not
> for the team.
>
> Then I made fixing it my priority. I put the release process ahead of
> new features, and a senior engineer and I
> built a staged pipeline. A change can't move on until the step before is done: tests
> must pass, and nobody skips beta to go straight to production. Every change ships on
> its own, is backward compatible so it can be rolled back, and goes in a changelog.
>
> **Result**: Incidents dropped, and we've had no incidents from this kind of mistake.
>
> **Learning**: When a mistake could have happened to anyone, the fault is in the
> system, and whoever built the system should be the first to say so. Now, whenever a
> team grows, I ask what works at this size that will break at the next one.
