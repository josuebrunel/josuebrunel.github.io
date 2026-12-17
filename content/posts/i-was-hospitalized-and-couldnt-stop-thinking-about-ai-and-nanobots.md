---
title: "I Was Hospitalized and Couldn't Stop Thinking About AI and Nanobots"
date: 2026-12-17
description: "After emergency digestive surgery, I kept circling one idea: upload a scan, see the problem in 3D, and simulate microrobots helping fix it, so here's what's real today, what's still lab work, and what I'd build first."
tags: ["medtech", "ai", "microrobots", "digital-twins", "healthcare"]
---

The ceiling of a hospital room has a lot of empty space. I spent my hospital stay
looking at mine after emergency digestive surgery, and one thought kept circling
back: I wanted to see what was wrong.

Not a report. Not a paragraph. A picture: here is the organ, here is the problem,
here is what the operation will change.

I've been drawn to health tech for a while because the impact is direct. Lying
there, the pull got personal. **What I wanted was a platform where you upload a
scan, see the problem in 3D, and watch a simulation of how it gets fixed.** Not
only the cut, the whole plan: where the instruments go, what a drug or a tiny
robot could reach, what changes if the surgeon picks one plan over another.

Most of that idea isn't original, which is good news. Once I was home, I went
looking. The 3D half already lives in hospitals. The nanobot
half is closer than the headlines suggest and further than the demo videos look.
AI is the part that makes both a little less imaginary.

## The 3D half is already in the room

Emergency abdominal surgery is not a small thing. A systematic review of
emergency laparotomy outcomes found 30-day mortality ranging from 5.3% to 21.8%
across studies ([World Journal of
Surgery](https://onlinelibrary.wiley.com/doi/10.1007/s00268-021-06385-w)). That
was the context I woke up in. Anything that makes the anatomy clearer before the
first incision is worth something.

Patient-specific 3D models are already part of surgical planning. [3D
Slicer](https://slicer.org/), free open-source software, turns CT and MRI scans
into models that surgeons can rotate, measure, and navigate against. AI has made
the slow part, labelling organs and tumours slice by slice, much faster.

The evidence is not only anecdotal. A randomized trial published in *npj Digital
Medicine* in 2025 tested AI-enhanced 3D-printed liver models for hepatobiliary
surgery ([the
paper](https://link.springer.com/article/10.1038/s41746-025-01571-9)). Sixty-four
patients took part. AI-assisted reconstruction cut model preparation from 557
minutes to 303 minutes, and the physical models took about 3.5 hours and $152
each. Patients planned with them lost less blood during surgery. Other outcomes
were similar, so this isn't a miracle. It's a sharper map.

Digital twins push the idea further: a virtual copy that updates with live
patient data. A 2025 perspective in *npj Digital Medicine* proposes [digital
twin-assisted
surgery](https://www.nature.com/articles/s41746-024-01413-0), where the model is
fed heart rate, blood pressure, imaging, and other signals to help plan, guide,
and rehearse an operation. Most of that is still experimental. A [pilot from the
Champalimaud
Foundation](https://www.fchampalimaud.org/news/improving-breast-surgery-accuracy-through-patient-specific-digital-twins)
used patient-specific 3D models and augmented reality in four breast-conserving
surgeries, so the team could see where the tumour sat inside the breast before
making the first cut. Small study, early stage, real patients.

The takeaway from the hospital bed: the scan-to-3D-model step is no longer the
hard part.

## The nanobots are real, and they're mostly microrobots

Back at a keyboard, I went looking for the tiny robots. The honest summary is
that most advanced work happens at the microscale, and most of it is still in
labs and animals. That doesn't make it less exciting. It makes it easier to see
what's actually happening.

**The closest thing to clinic-ready is magnetic.** In *Science* in 2025, Landers
et al. described a microrobot drug delivery platform built from three parts: an
electromagnetic navigation system, a release catheter, and dissolvable capsules
loaded with a drug ([the
paper](https://www.science.org/doi/10.1126/science.adx1708)). The team navigated
the robots through models of human blood vessels, tracked them under X-ray
fluoroscopy, and steered them in large animal models. A [commentary in *Nature
Reviews Materials*](https://www.nature.com/articles/s41578-025-00867-2) called it
a step toward the clinic. Humans are still ahead of us.

**Others swim on chemistry, sound, or borrowed cells.** A [2026 paper in *Nature
Nanotechnology*](https://www.nature.com/articles/s41565-025-02109-6) built
microbubble robots with protein shells coated in urease. They break down urea in
their surroundings to move, carry a microbubble that shows up on ultrasound, and
collapse when focused ultrasound hits to push their payload deeper into tissue.
In an orthotopic bladder tumour model, they reduced tumour growth. A [2026 paper
in *Science Advances*](https://www.science.org/doi/full/10.1126/sciadv.aef9412)
went biohybrid instead: CAR-NK immune cells were turned into magnetic
microrobots, steered as swarms through the spinal canal toward the brain in mice
and nonhuman primates, at a therapeutic dose of roughly one million cells.

Then there is DNA. DNA origami folds strands into shapes that carry drugs and
respond to their surroundings. One [logic-gated DNA
nanorobot](https://onlinelibrary.wiley.com/doi/10.1002/anie.202423004) only
activates when potassium and acidity mark a cancer cell, then delivers cargo to
the lysosome. Another [detects a mitochondrial
microRNA](https://thno.org/v15p4638.htm) and releases doxorubicin. At that scale,
the robot and the drug are built from the same molecules.

**The gap to patients is not a small one.** A [2026 review of biomedical
nanorobots](https://link.springer.com/article/10.1186/s12951-026-04667-w) says no
fully autonomous nanoscale nanorobot has entered Phase I or II human trials yet.
The barriers are unglamorous: immune clearance, retrieval and degradation,
manufacturing at scale, and no settled regulatory path. Magnetically guided
microdevices and imaging-assisted microrobots are closest to patients for a
simple reason. We already know how to steer them and see them.

So when I say nanobots, I mean the vision. When a paper says microrobots, that's
the thing with a date on it.

## Where AI actually earns its place

AI isn't what makes a tiny robot swim. It's what makes the messy parts
manageable: turning scans into models, predicting where a particle will land, and
flagging who might get worse before they do.

**Seeing the anatomy.** Deep learning segmentation is what turns a stack of scan
slices into labelled organs and tumours in minutes. The liver trial above is one
example: AI cut reconstruction time almost in half. That's the unglamorous step
that makes 3D planning fit a real surgical schedule.

**Predicting where things go.** A [University of Illinois
team](https://www.igb.illinois.edu/article/simulating-blood-flow-dynamics-improved-nanoparticle-drug-delivery)
built a model that simulates blood flow and nanoparticle adhesion in
patient-specific artery geometry, using MRI or CT, blood pressure, and blood
composition. It runs in 24 to 48 hours on a supercomputer, and it found that
larger particles stick and stay better than expected. A [2025 numerical
study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12499408) simulated steering
magnetic microrobots through a patient-specific neurovascular network to reach
vessels blocked by stroke. In a majority of simulated scenarios, robots 250 µm
and larger reached their target. This is the kind of simulation the hospital-bed
idea needs: less a movie of swimming robots, more a map of where they get stuck.

**Watching the patient.** Other models read routine data. One trained on
intraoperative vital signs from 10,719 procedures predicted postoperative
infections at the end of surgery with an AUROC of 0.88, a score where 1.0 is
perfect, against 0.81 from preoperative data alone ([npj Digital
Medicine](https://link.springer.com/article/10.1038/s41746-026-02707-1)). That is
a real signal. It is also not yet standard care.

**The limits are just as clear.** A [2026 systematic review of AI in
robot-assisted
surgery](https://link.springer.com/article/10.1007/s11701-026-03880-x) found 17
studies, mostly technical feasibility and only one at low risk of bias. [A review
of 45 studies](https://pmc.ncbi.nlm.nih.gov/articles/PMC13707063) on predicting
complications after major abdominal surgery concluded the evidence isn't
sufficient for routine use. These tools help most when they sit under a
clinician's judgment. In the operating room, small pieces are already there: an
[IDEAL 2a study of 45 abdominal
procedures](https://link.springer.com/article/10.1007/s00464-025-12271-6) used an
AI camera assistant that follows the surgeon's instrument, with no
device-related adverse events. Higher autonomy depends on the anatomy. Rigid
structures like bone and the eye can use higher levels today. Soft tissue is
still preclinical, with systems like STAR and SRT-H confined to lab and animal
work ([Nature Reviews
Urology](https://www.nature.com/articles/s41585-026-01153-8)).

## What I'd build first

The platform stays a sketch for now, but a concrete one. It has three stages:
scan in, model out, simulation on top.

{{< figure src="/img/nanobots/from-scan-to-simulated-fix.svg" alt="Three-step diagram of a proposed platform: scan in imaging, use AI to build a patient-specific 3D twin, then simulate a microrobot or drug delivery route" caption="The platform sketch: three stages. The first two already show up in surgical planning. The third is where the research gets interesting." >}}

**Scan in.** Start with a CT or MRI, de-identified. [3D Slicer](https://slicer.org/)
handles viewing and segmentation today, and MONAI and similar libraries bring the
AI models. The goal is a labelled 3D scene a surgeon can rotate, not a flat
report.

**Build the twin.** The output is patient-specific geometry: organs, vessels,
the problem area. This is the part with clinical evidence behind it. The tool
should show its assumptions too, such as which structures were segmented
automatically and where the model is uncertain.

**Test the fix.** Pick a candidate: a magnetic microrobot, a drug carrier of a
given size, a route through the vessels. Run a transport model on that geometry
and show where the payload lands, where it gets washed away, and where the margin
is thin. Put two or three options side by side. The surgeon decides.

**What it shouldn't call itself is a clinical decision tool.** A sketch is
allowed to be a sketch. The moment it suggests a treatment for a real patient, it
needs validation, clinical evidence, a regulatory path, and a workflow study. The
digital twin papers say as much: most work is proof of concept, and the missing
piece is evidence, not a prettier render. So the honest first version is a
research and education tool. Take public scans, build the geometry, simulate
delivery, and let researchers and trainees change the parameters. Prove the
simulation matches reality before it goes near a patient.

I've written about healthcare software before, mostly from the developer side:
fake patients, an EMR that ships empty, and the glue code that makes a system
useful ([Go for Healthcare Software]({{< ref "go-for-healthcare-software.md" >}})).
This is the same pull, with a hospital wristband still on it. The data is already
there, the scans are already taken, and the models are good enough to show you
something true. Lying on that bed, I didn't need a swarm of nanobots. I needed to
see what was wrong and what would happen next. I'd like to build the screen that
shows that to the next person.
