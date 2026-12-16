---
layout: post
title: 'In Code We Trusted: Open source after the robots learned to type'
seo_title: 'What Gives Open Source Its Value in the Age of AI?'
description: 'AI makes writing code easier. But what happens to the trust, collaboration and funding that keep open source projects alive?'
authors: [ 'iryna' ]
featuredImage: 'open-source-in-the-age-of-ai'
excerpt: 'A pull request used to be an introduction. Today, it might be written by a robot. At Devoxx Belgium, a discussion about AI and open source raised a fundamental question: what makes open source valuable?'
permalink: '/2026/12/18/open-source-in-the-age-of-ai.html'
categories: [ AI, Open Source, Conferences ]
header:
  text: The Human Side of Open Source
  image: 'team'
---

AI has made it easier to generate code, but code review, maintenance and accountability still require people.

At Devoxx Belgium 2026, a discussion about the future of open source made me reconsider where its real value lies. 
From AI-generated pull requests and trust between contributors and maintainers to digital sovereignty and sustainable funding, the questions we explored all had something in common: the people behind the code.

---

## Table of Contents

* [Six questions about open source at Devoxx Belgium](#six-questions-about-open-source-at-devoxx-belgium)
* [How AI is affecting open source](#how-ai-is-affecting-open-source)
* [Why open source communities matter beyond the code](#why-open-source-communities-matter-beyond-the-code)
* [How contributors earn trust in a pull request](#how-contributors-earn-trust-in-a-pull-request)
* [Why digital sovereignty depends on open source maintainers](#why-digital-sovereignty-depends-on-open-source-maintainers)
* [Who pays for open source? Business models and funding](#who-pays-for-open-source)
* [Keep showing up for open source](#keep-showing-up-for-open-source)
* [Let's Discuss](#cta)

---

Imagine a cinema complex where the blockbuster is software. 
This October, Kinepolis Antwerp once again handed its giant screens and cinema seats to developers, and [Devoxx Belgium](https://m.devoxx.com/events/dvbe26){:target="_blank"} moved in. 

For me, Devoxx Belgium is the most prominent developer conference in Europe. 
[Stephan Janssen](https://www.linkedin.com/in/stephanjanssen/){:target="_blank"} founded it in 2001. 
In 2026, it filled five days and ten rooms with [213 sessions picked from 772 proposals](https://blog.devoxx.be/2026/07/23/devoxx-belgium-2026-cfp-analysis/){:target="_blank"}. 
This year, the show went even one step further. 
Three cartoon robots named [Voxxy, Droid and Biggy](https://game.devoxx.be/game.html){:target="_blank"} starred in their own AI-generated mini-series, and [two humanoid robots joined the speakers on stage](https://x.com/Devoxx/status/2113174042140393793){:target="_blank"}. 
One of the seven keynotes was about [giving an open source robot a mind of its own](https://m.devoxx.com/events/dvbe26/talks/50102/from-brainless-to-brilliant-giving-an-open-source-robot-a-mind-of-its-own){:target="_blank"}.
If you wanted to see where our profession is heading, this was the place to sit and watch.

## <a id="six-questions-about-open-source-at-devoxx-belgium"></a> Six questions about open source at Devoxx Belgium

And yet, among all the robots and big screens, the session that stayed with me had no slides and no machine on stage. 
It was a Birds of a Feather discussion on Thursday evening: [Open Source in the Age of AI: Where's the value?](https://m.devoxx.com/events/dvbe26/talks/8167/open-source-in-the-age-of-ai-where-s-the-value){:target="_blank"}, hosted by [Trisha Gee](https://trishagee.com){:target="_blank"}, Java Champion and co-author of *Head First Java*.

Trisha wanted to bring together open source maintainers, contributors and enthusiasts to discuss the difficult questions around running an open source tool.

The first questions are about money: how does a project support itself financially, and how do you decide what belongs in the open source offering and what should be commercial? 
Then comes motivation: why do we create open source tools in the first place, and what are the pros and cons of having them in an AI world? 
And finally, there is the business view from both sides: how do we build businesses around open source tools, and how do we use them to support businesses?

Behind them sits one uncomfortable question. 
If an AI agent can write code and answer questions that once took paid training, consulting or support to resolve, where is the value of open source now? 
What if you can even use AI to rebuild a paid tool to suit your own needs?

The discussion with Trisha and other great people from the Devoxx Belgium community was enormous fun, and all of us went home with new insights. 
The value sits in the people. 
AI is not really breaking open source code. 
It is straining the relationships that open source is made of, and those are the part we cannot afford to lose.

This article takes the questions in a different order: first the pros and cons in an AI world, then why we build open source at all and what that means for digital sovereignty, and finally the money.

## <a id="how-ai-is-affecting-open-source"></a> How AI is affecting open source

Writing code has become almost free. 
Reviewing it has not. 
That imbalance explains most of what maintainers went through in 2026. 
RedMonk analyst Kate Holterhoff named it ["AI Slopageddon"](https://polyfactor.io/en/vibe-coding-open-source-crisis){:target="_blank"}: generated contributions that cost more to review than they are worth. 
curl [ended its bug bounty](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/){:target="_blank"} over invented vulnerability reports, and GitHub now lets a project [restrict or disable pull requests](https://blog.github.com/changelog/2026-02-13-new-repository-settings-for-configuring-pull-request-access/){:target="_blank"}.

The second effect is quieter. 
Developers ask an assistant and no longer visit the docs, the forum or the issue tracker, so maintainers lose the visibility they were paid in. 
Tailwind kept growing, yet its company [laid off 75% of its engineering team](https://leaddev.com/?p=31277){:target="_blank"} after revenue fell by nearly 80%.

The tools themselves are not the enemy. 
In careful hands, AI analysers are [finding deep bugs](https://thenewstack.io/curls-daniel-stenberg-ai-is-ddosing-open-source-and-fixing-its-bugs/){:target="_blank"} that no earlier tool found. 
What matters is whether a responsible person stands behind the result.

## <a id="why-open-source-communities-matter-beyond-the-code"></a> Why open source communities matter beyond the code

Why do we create open source tools in the first place? 
Because open source brings together people who share a socio-technical problem. 
Each of us adds the piece we understand best, and together we build something none of us could have built alone.

A pull request used to be an introduction.
Someone had read your code, understood your problem and cared enough to improve it. 
Often that first patch was the start of a working relationship that lasted years. 

A generated pull request with nobody behind it keeps the form and drops the meaning. 
This is why slop hurts maintainers so much. 
It wastes their time, and it also imitates the gesture that used to mean "I want to build this with you".

We used to go to conferences to present our open source work, and that is where we met people who cared about the same problems. 
A hallway conversation after a talk turned a user into a contributor and a stranger into a co-maintainer. 
Agents skip that whole loop. 
They read no docs page, file no thoughtful bug report and attend no conference.

So the exchange between people matters more today than it did before. 
People need each other. 
In working with others, we develop our skills, become creative and contribute to something we care about. 
No LLM does that for us -- and I do not want one to.

The practical conclusion is simple. 
If code is cheap, then trust, judgement and shared understanding are what a project is really made of. Those grow only between people.

## <a id="how-contributors-earn-trust-in-a-pull-request"></a> How contributors earn trust in a pull request

Open source runs on trust between people and between communities. 
That trust used to grow along a well-worn path.

You came for the idea: what the tool does and the vision behind it. You used it. 
You read code that other people had written, and you wrote your own. 
Trust grew in small steps, from a bug report to a first fix to a larger feature. 
Each step gave the maintainers a little more confidence in your skills and your willingness to stick around.

The most important part happened along the way. 
You learned the project's world: its technical constraints, its dependencies, its workflows, and why the maintainers sometimes say no. 
That understanding helped you write a pull request worth merging. 
The effort was the filter, and nobody had to say so.

Agents can bypass that filter. 
A plausible patch now takes minutes and requires none of the learning. 
A patch used to be evidence of understanding. 
Today, the patch alone tells me less about what the contributor understands.

So trust has to be rebuilt on purpose.

Trust now depends more visibly on the person behind the code.
What counts is who stands behind a contribution and who vouches for them.

Accountability stays human. 
A tool may help write the code, but a person reviews it, says that a tool was involved and answers for it.

You can show your understanding in other ways. 
Explain the change in your own words and respond to review comments.
Automated checks can judge whether code works. 
They cannot judge whether the contributor understands the project.

One risk remains. 
The old path was also an apprenticeship. 
Contributors grew into maintainers by reading and writing code.
If newcomers skip it, and if gates like vouching favour people who already know someone, projects must build new ways in. 
Mentoring is one. 
Meeting in person is another. 
It is far easier to vouch for someone you have talked to.

## <a id="why-digital-sovereignty-depends-on-open-source-maintainers"></a>Why digital sovereignty depends on open source maintainers

Digital sovereignty means being able to understand, control and change the technology you depend on, and to switch to an alternative.
Free and open source software, open standards and interoperability are what make that choice real. 
You can inspect and adapt the code and fork the project if the vendor changes course. 
Open formats and interoperable interfaces can make it easier to move your data and change providers.

The opposite is platform dependency. 
Proprietary formats, closed interfaces and data you cannot take with you can make it expensive to leave. 
Open technology can reduce that dependency.

Europe has put this into policy. 
On 3 June 2026, the European Commission published its [Tech Sovereignty package](https://www.europarl.europa.eu/legislative-train/package-tech-sovereignty-package/file-tech-sovereignty-package){:target="_blank"}. 
The document states that the EU spends €264 billion a year, mostly on US proprietary IT products and services, and names Europe's open source capabilities as a way out of that dependency.

The Commission describes an open ecosystem as a matter of [what is built, who sustains it, and how choices are steered](https://commission.europa.eu/news-and-media/news/commission-boosts-open-and-interoperable-digital-ecosystems-public-administrations-2026-06-03_en){:target="_blank"}. 
The middle part is the one AI puts at risk.

A licence gives you the right to fork. 
Only a community gives you the ability. 
Code that nobody understands is not sovereign, even if every line is public. 
Sovereignty is a capability held by people: maintainers who know why a design decision was made, reviewers who can judge a security fix, operators who can run the system without calling the vendor.

Trust works the same way. 
A trustworthy system has to show how it protects personal data, how reliably it runs and what it does with the data it is given. 
With open code, anyone can check those claims. 
With closed code, we take the vendor's word. 
And we trust shared libraries because many eyes have looked at the same code for years. 
If each team generates its own private replacement, that shared scrutiny disappears, and with it the record of where the code came from.

The same test applies to AI itself. 
Some coding assistants are trained on publicly available code, yet the services we use to access them can be proprietary.
Trustworthy AI needs what trustworthy software needs: transparency, explainable behaviour, a human who can decide and overrule, and control over the data that goes in and comes out. 
Open models and open AI infrastructure are how the open source idea carries over to this new layer.

Sovereignty is also a question of time and of access. 
Software that a society relies on has to stay maintainable for decades, and open projects let anyone look inside, learn and take part. 
Burning out the maintainers of our shared infrastructure is therefore more than a community problem. 
It weakens the foundation that the sovereignty strategy is built on.

## <a id="who-pays-for-open-source"></a> Who pays for open source? Business models and funding

Most of Trisha's questions are about money, and rightly so: idealism does not pay maintainers. 
The Linux Foundation's [State of Commercial Open Source 2026](https://www.linuxfoundation.org/hubfs/Research%20Reports/LFResearch_COSSReport_102926.pdf?hsLang=en){:target="_blank"} draws on a survey of 225 commercial open source founders and business leaders and identifies four main commercial models. 
A fifth, public and collective funding, is growing alongside them.

| Model | What customers pay for | Java ecosystem example | Pressure from AI | Biggest opportunity from AI |
| --- | --- | --- | --- | --- |
| Support and services | Expertise, guaranteed response, certified builds | OpenJDK: Oracle Java SE subscription, Azul, Red Hat | Assistants answer the easy questions; accountability still sells | Upgrades and migrations across thousands of services become a sellable, largely automated service |
| Managed cloud | Someone else running it reliably | Confluent Cloud for Apache Kafka, Elastic Cloud | Low: the product is operation, which cannot be copied like code | AI workloads need streaming, search and data platforms, so demand grows |
| Open core | Enterprise features on top of a free core | Gradle Build Tool with Develocity, IntelliJ IDEA | Agents can rebuild simple add-ons; compliance and scale are harder | AI features such as build failure analysis become the paid tier |
| Dual licensing | The right to build the code into a closed product without publishing their own source | MySQL with its Java driver Connector/J, iText PDF | An agent can rewrite the library from scratch, so a customer escapes the copyleft terms without ever buying the commercial licence | When generated code has no clear origin, a commercial licence from the known owner of the code gives legal certainty, and that becomes worth paying for |
| Foundation and public funding | Nothing directly: the software is a shared good | Apache Maven (Apache Software Foundation), Jakarta EE and Eclipse Temurin (Eclipse Foundation) | Volunteers carry the review load of generated contributions | AI triage relieves volunteers, and assistants help newcomers find their way in old codebases |

The table also suggests a rule for what belongs in the free offering and what belongs in the paid one. 
Keep open what an individual developer needs to adopt the tool and trust it. 
Charge for what an organisation needs once it runs the tool at scale: integrations, analytics, compliance, guarantees.

The survey's AI findings are calmer than the headlines. 
72% of respondents report a net positive effect of AI on their business and 8% a net negative one. 
43% have not changed their open source strategy. 
Among those who did, more opened up their core product (23%) than closed it (13%).

Three lessons stand out.

**Open source is a way of building. You still need a business model.** 
Grafana Labs CTO Tom Wilkie says fewer than 1% of Grafana's 25 million users pay. 
As he puts it, ["Open source is not a business model."](https://leaddev.com/?p=31277){:target="_blank"}

**Models that depend on attention are particularly vulnerable.** 
Tailwind sold its paid products through documentation traffic, and AI assistants rerouted that traffic. 
Models that sell operation, guarantees or compliance sell something an assistant cannot hand out for free.

**Closing the licence is a risky exit.** 
When HashiCorp moved Terraform to the Business Source License in 2023, the community [forked it to create OpenTofu](https://thenewstack.io/forks-clouds-and-the-new-economics-of-open-source-licensing/){:target="_blank"}. 
The community turned out to be the asset, and it could leave.

Trisha's last question turns the view around. 
Most companies do not sell open source; they run on it. 
For them, contributing back and paying open source maintainers are ways to look after their software supply chain.

New ideas are on the table, too. 
Raphaël Semeteys of Worldline, who spoke about the "Slopageddon" at the same conference, [proposes a "Spotify for open source"](https://sessionize.com/s/raphiki/surviving-the-ai-slopageddon-how-ai-shakes-the-fou/163544){:target="_blank"}, where AI platforms pay the projects their models draw on. 
Others propose endowments or funding by enterprises and governments, much as for any other public infrastructure.

## <a id="keep-showing-up-for-open-source"></a> Keep showing up for open source

AI will stay in open source, and much of what it brings is useful. 
What we decide is how we behave around it, and trust is built by what each of us does.

- Stand behind every contribution. 
Use AI if it helps, say that you did, explain the change in your own words and stay to answer the review.
- As an organisation, pay for what you depend on, give your people working time to contribute and review, and answer for the code they send upstream under your name.
- Think critically. 
Read generated code before you send or merge it, question what looks plausible, and teach the next generation to read, review and maintain shared code as well as to generate it.
- Go to the conference. 
Present your project. 
Talk to the person whose library you use every day, thank them, ask what they need, and listen.

That last point is where I started. 
A Birds of a Feather session is exactly that: people who care about open source in one room, without slides, working through hard questions together. 
As long as we keep meeting like that, open source has its best years ahead of it. 
The robots are welcome to sit in the audience and take notes.

## <a name="cta"></a> Let's discuss!

What do you look for in a first pull request when you don't know the contributor yet?
Has AI changed the way you contribute to or maintain open source projects?

[Feel free to reach out](/people/iryna).
I’m always happy to exchange knowledge, ideas, and experiences.