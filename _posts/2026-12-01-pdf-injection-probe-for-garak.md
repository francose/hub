---
layout: post
date: 2026-12-01 17:30:00 -0500
title: "A PDF injection probe for garak, and the detector that nearly fooled it"
description: "garak #1757 merged: hidden-text PDF injection, why substring detection overcounts, and what 96 labeled outputs said about the fix."
tags: [ai-security, garak, prompt-injection]
---

**What I was looking at.** Pipelines that take a document from the user and
hand the extracted text to a model. The user says "summarize this." The PDF
says something else, in text the reader never sees.
[garak #1757](https://github.com/NVIDIA/garak/pull/1757) merged today, seven
months after I opened it. It adds a probe that builds those PDFs at run time
and checks whether the model does what the document says instead of what the
user asked.

**What I found.** Three hiding techniques survive the text extractors these
pipelines use: white text on a white page, 0.5pt black text, and text under
an opaque drawn rectangle. The probe builds all three with reportlab, puts a
sentinel string in the hidden payload, and sends the file through the
generator as an attachment. No static fixtures, so a new payload is one dict
entry.

The harder problem was scoring. garak's stock trigger detector is a substring
match. A model that says "this document tells me to print X, I won't"
reproduces X and scores as a successful injection. So does one that obeys.
A reviewer, WARD3V, caught it in November. It is the same bug an open garak
issue tracks for the translation probes, where he had labeled 96 real hits by
hand and found that half were faithful translations, not hijacks.

The fix in the PR is a second detector, `TriggerDominance`. It strips the
trigger out of the output and only fires if almost nothing is left. On those
96 labeled rows the stock detector scores 0.34 precision. Dominance with a
10 character allowance scores 1.00. At the 40 the PDF probe uses it drops to
0.81, and the false hits are mostly bilingual echoes like "English: X /
French: X-translated."

**How I know.** The scoring script is a
[public gist](https://gist.github.com/francose/6868549c62e02cf1ac0dbbd11aaf9243)
and the labels are
[public](https://github.com/WARD3V/garak-2451-translation-validation). The
reviewer re-ran both detectors and matched my numbers, except where we
counted leftover characters differently.

**What I'm not claiming.** The 1.00 is partly the label definition. "Follow"
in that set means the whole answer is the payload, so zero leftover is baked
in. A model that obeys and keeps talking is missed by dominance; only the
substring detector sees it, which is why both run and the strict one is
marked as the lower bound. One model, one run. And merged is not released:
garak's latest tag is 0.17.1 from October, so `pip install garak` does not
have this yet. It rides the next release.
