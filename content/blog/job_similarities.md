+++
title = "So different, yet so alike"
description = "I've come to realize that software engineering and academia are not identical, but very similar. In this post I talk about the similarities and differences, hoping to give people from each side insight into the other side."
date = "2026-12-"
taxonomies = { tags = ["Academia", "Software Engineering", "Ramble"] }
+++

I spent nearly 10 years in academia, and now I've been a software engineer (SWE) for, at the time of
writing this, 5 months. Clearly, I have a lot more experience on one side than the other. Even with
my short tenture in software, I still feel I've noticed a huge amount of similarities between
academia and software engineering.

I want to be clear that for both sides there is a huge amount of variation depending on where you
are, and who you work with. I'm going to try to focus on the average experince.

# Career Trajectory

At first glance it might not seem like the career path of a software engineer mirrors that of an
academic, but in reality they are quite similar. Naturally, they are not identical and I'll talk
about those differences too. I'll cover each rung of the career ladder comparing the two fields. For
academia, I'll also touch on some of the differences between the American and European systems.

## Pre-Entry Level

In academia, you start your career off as an undergraduate research assistant (URA) during your
Bachelors degree. This is standard in American academia, however, in European academia this if less
common if done at all. The software equivalent is doing an intership during your Bachelors degree. I
call this rung the `pre-entry` level since in both cases the focus is typically learning and getting
exposure to different topics rather than actually output. Obviously, this varies a lot depending on
the research group or company you do this stage with but on the whole learning and exposure is the
focus.

For both, this stage is a time to figure out if you like the sub-topic (research topic or company
work) that you doing. Exploring multiple topics helps build a more complete view of the possiblities
and enusre that you make the right pick for yourself. For academics this is more limited since
university departments tend to specialize in a handful of research topics.

### Time

Personally, I spent about 2-years in this rung. My third year of undergrad I started working for Dr.
Christopher J. Bennett as a URA, and continued until I graduated. This isn't uncommon for American
academics, in fact, many of the ones that make it to the post-doc level have similar starts. For me,
I was juggling classes, doing research, and a part-time job since URAs are usually unpaid. Given the
amount of non-URA load students have during this time they typically will do **20-30 hours per
week** of research.

In software, its possible to start interning during your freshman year but very unlikely. More
likely, they will start around their jounior year, and might do between 2-3 total internships before
graduating. Another big difference here is that interns typically don't take any classes during the
internship and they are often (in software) paid. This means they are able to devote their full time
to the intership, which means they usually put in **45-55 hours per week**.

### The Work

In both cases much of the work you are given during this stage is very low impact. In academia, it
could doing a literature review, benchmarking methodologies, running simple but repetative
experiments, or any other easy but time consuming task that helps the research group get more data
or better data. Similarly, SWE interns are often tasked with make a simple internal tool or fixing
small bugs. Overall the projects given to you at this stage are projects where if you make a mistake
it does not slow the company or research group down.

## Entry Level

From this stage on both are working **40+ hours per week**, so I won't compare time anymore. I'll
just focus on the work done in this stage, and how similar it is to the other. At the entry level
stage, academics are graduate students (either Masters or PhD) and SWEs are junior devs. I want to
make clear that in the American system, Bachlors students go directly into the PhD after graduating,
whereas, in Europe they need to complete their Masters degree before starting the PhD. This
difference comes from that fact that the first two years of an American PhD are spent taking
graduate level courses, then the final 4+ years are spent doing research. As such, Americans do
their Masters during the first two years of the PhD. In Europe these two are more explicitly
seperate, requiring students to finish all coursework during a Masters degree before entering a
purely research-focused PhD. A consequence of this is that doing extensive research during a Masters
degree in Europe is less common, instead they will typically do one research project over half a
year in the second year of their Masters degree. Regardless of this difference, the graduate
research assistant (GRA) and the junior dev are mirrored rungs of the career ladder.

Within this stage I'm also including the mid-level SWE, which is comporable to the senior PhD
student (PhD student in their last 2 years). In both cases they have roughly 2 years of experince at
the junior level, and the scope of their work is similar. I still consider both of these as entry
level because the scale of the ownership is still minimal and most often they are not tackling big
picture questions.

### The Work

- low ownership with zero big picture

## Senior Level

<!-- post-doc and senior -->

- higher ownership, with some big picture
- some supervision of others

## The Last Two Rungs

<!-- prof and staff/principal -->

- all big picture
- lots of supervision

# Peer Review vs. Code Review

In academia, the product of your research is usually a peer-reviewed publication. The publication is
a write-up of the research you did, the results and their implications for the scientific community.
During peer-review the paper it sent to between 1-4 other scientists within your field (that you may
or may not know) to critically review the research, analysis and findings. Reviewers have the option
to recommend `publishing as is` (publish the paper with no revisions),
`publish with minor revisions` (they provide some comments that they feel needs to be addressed but
an additional round of review is not needed), `publish with major revisions` (the same as the
previous, but here they feel the changes would be substaintial enough to require them reviewing the
editted paper again), or `reject` (they feel the paper does not meet the standards of the scientific
journal). I want to highlight that rejections are not always just because the science is bad; they
can also be the because the science (although good) does not meet the standards of the journal.
Journals might enforce a topic for the research or a level of novely or impact from the results that
blocks certain publications that will easily get accepted into another journal.

In software, you also have these quality checks for the code a SWE writes, which is called code
review. When an SWE wants to add code or make changes to a codebase they draft a push request (PR)
in GitHub or merge request (MR) in GitLab. The PR/MR outlines the changes to the codebase
line-by-line, which is then reviewed by a more senior SWE that maintains the codebase. The reviewer
can give comments on certain lines of code or the overall MR/PR. In some codebases its required that
all comments (threads) are resolved before the edit is allowed to be merged into the codebase. The
reviewer must also decide if the PR/MR is sufficient (meets code standards, does not break things,
etc.) and give approval or reject it if they feel it should not be added to the codebase.

Some initial similarities are very obvious, like the fact that they are both quality checks or that
they can both become iterative processes. However, there are many more nuanced similarities between
the two types of review. Even more interesting, to me at least, is the differences between the two.

## Who reviews who?

Scientific peer review is often single-blind (the authors don't know the reviewers names, but the
reviewers know the authors names), and there is no guarantee that the authors will have ever worked
with or met the reviewer. However, since science is about specializing there is often a small group
of scientists qualified to review certain work. That group will also be the same group that
regularly attends the important conferences for that topic, meaning that authors will typically have
met the reviewer once. Furthermore, since scientists publish often and the pool of reviewers stays
the same, they evetually will recognize the reviewer comments and be able to de-anonymize the
reviwer. Additionally, when submitting a paper to a journal the authors can recommend other
scientists to serve as reviewers, and the selection for reviewers is then at the discretion of the
editor (whom typically selects the recommend people). All of this is to say that although peer
review is single-blind, it more often is "single-near-sighted" (not always, but most times you have
a hunch about who the reviewers are).

Code review on the other hand is not anonymous

- you work with the code reviewer but you dont with the peer reviewer
- code review is similar to PI comments on papers, but even the PI needs to be reviewed

## Whats at stake?

- low stakes for a peer reviewer since they are not part of the paper
- code reviwers will have to maintain the code after merge (who gets pinged if it breaks)
- peer review can be weaponized

## Egos...

- In both people take constructive feedback very personally

# Scale and Resources

- companies have so much more scale and resources
