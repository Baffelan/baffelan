+++
title = "Baffelan — Data Climbing"
template = "index.html"

# ---------------------------------------------------------------------------
# All homepage copy lives here, so it can be edited without touching HTML.
# ---------------------------------------------------------------------------

[extra]
hero_kicker = "Consultants in data science, official statistics and AI"
hero_title = "Experienced guides for your data journey."
hero_text = "Baffelan is a boutique data science consultancy. We take on the wicked problems: bringing AI into statistical pipelines the right way, making official data interoperable, modelling the world in space, and taming data nobody else wants to touch. We stay with you from the brief to the summit, and safely back down. Once the route is open, we can train you to climb it on your own."
hero_caption = "Baffelan, Piccole Dolomiti — the peak we are named after"

services_title = "What we guide you through"
services_text = "Most projects need more than one of these. We bring the right mix of specialists onto the rope for each climb."

approach_title = "Every data project is a mountain. Here is how we climb it."
approach_text = "The summit is not the end of the job. Most projects fail on the way down, when the result meets the people who have to use it."

ethics_title = "Your values set the route. The tools follow."
ethics_text = "Before we choose a model, a pipeline or an LLM, we learn what your organisation stands for: its ethics, its policies, and its duties to the people its data describes. Those values become design requirements, and every tool we build is checked against them."

team_title = "On a serious climb, everyone is on the same rope."

# Show/hide switches. Content below is kept; flip to true once it's real.
show_cases = false     # the three case studies
show_clients = false   # client logos strip

work_title = "Summits we've reached with our clients."

contact_title = "Start your data journey."
contact_text = "Tell us where you want to go. We'll tell you honestly whether there's a route, and how we'd climb it."

# Client logos: add entries like { name = "Org", logo = "/images/clients/org.svg" }.
# While the list is empty, five dashed placeholders are shown.
clients = []

# --- The four principles (icons: route, compass, streams, shield) ----------
[[extra.pillars]]
icon = "route"
title = "Beyond the beaten route"
text = "You deserve more than a cookie-cutter solution or the latest AI hype. We design the approach around your problem, not the other way round."

[[extra.pillars]]
icon = "compass"
title = "No map? No problem"
text = "We specialise in wicked problems and uncharted territory. However hard the maths gets, we can handle it and explain it."

[[extra.pillars]]
icon = "streams"
title = "Taming the monsters"
text = "No source, pipeline or stream is too messy. Yes, even that dataset you had given up on."

[[extra.pillars]]
icon = "shield"
title = "A safe journey"
text = "We commit to ethical approaches, community engagement, responsible solutions and sustainable design."

# --- Ethics: how values shape the tools we build --------------------------
[[extra.ethics]]
title = "Values first, technology second"
text = "We start by mapping your organisation's ethical commitments and legal obligations, and turn them into concrete requirements for the system. If a tool can't meet them, we don't build it that way."

[[extra.ethics]]
title = "People stay accountable"
text = "AI and LLMs assist; they don't decide on their own. Where an output affects people, we design clear points for human review, override and escalation."

[[extra.ethics]]
title = "Transparent by design"
text = "Documented data sources, model choices and known limitations. You and your stakeholders can see how a result was produced and where it should not be trusted."

[[extra.ethics]]
title = "Your data stays yours"
text = "Privacy and data protection are built in from the first sketch. We respect data sovereignty and keep sensitive data where it belongs, never feeding it to third-party services without your consent. Everything we build is designed to be GDPR-compliant, and AI systems are built to meet the requirements of the EU AI Act."

# --- Services (order = order on the page and in the contact form) ----------
[[extra.services]]
title = "AI integration"
text = "Bringing machine learning and LLMs into statistical and decision pipelines properly: validated, reproducible, and honest about uncertainty. Not a demo that works once."
tags = ["LLMs in production", "Model validation", "Statistical pipelines"]

[[extra.services]]
title = "Official statistics & SDMX"
text = "We model, build and publish statistical data with SDMX, the international standard for exchanging official statistics, so your data is comparable, machine-readable and easy for others to reuse."
tags = ["SDMX data modelling", ".Stat & dissemination", "Data governance"]

[[extra.services]]
title = "GIS & spatial data modelling"
text = "Where things happen matters. We build spatial datasets, maps and models, from geospatial pipelines to spatial statistics, to answer questions about places, regions and territories."
tags = ["GIS", "Spatial statistics", "Geospatial pipelines"]

[[extra.services]]
title = "Data engineering for wild data"
text = "Messy sources, fragile pipelines, streams that never stop. We build the foundations the analysis stands on, so the answer is still right next quarter."
tags = ["Pipelines", "Streaming data", "Data quality"]

# DRAFT copy for Training: to be confirmed by the team
[[extra.services]]
title = "Training"
text = "Once the route is open, we teach your team to climb it on their own. Hands-on courses and coaching in data science, statistics, SDMX and responsible AI, built around your own data and tools."
tags = ["Hands-on courses", "Coaching & mentoring", "Your data, your tools"]

[[extra.services]]
title = "Impact evaluation & causal inference"
text = "Did the programme, policy or product change actually cause the result? We design evaluations and causal models that answer that question and survive scrutiny."
tags = ["Experiment design", "Quasi-experimental methods", "Heterogeneous effects"]

# --- The route: six camps -------------------------------------------------
[[extra.camps]]
label = "Camp 01 · Base camp"
title = "Understand the question"
text = "Your question, your constraints, and the people who will use the result. First we ask: who are we climbing for, and which mountain do they want to climb?"

[[extra.camps]]
label = "Camp 02 · Route planning"
title = "Design the approach"
text = "We audit the data and choose the methods and success criteria before anyone writes production code."

[[extra.camps]]
label = "Camp 03 · The ascent"
title = "Build and test"
text = "Pipelines, models and analyses, built in short stages and checked with you at every one. We don't leave you at the parking lot."

[[extra.camps]]
label = "Camp 04 · The summit"
title = "Deliver the answer"
text = "Findings you can defend, tools you can run, and an honest account of what the data can and cannot say."

[[extra.camps]]
label = "Camp 05 · The descent"
title = "Document the route"
# DRAFT copy for Camp 05: to be confirmed by the team
text = "Clear documentation written for the people who will run and maintain what we built: how it works, how to update it, its known limits, and where the code and data live. Versioned and kept next to the code."

[[extra.camps]]
label = "Camp 06 · The climbing course"
title = "Climb it on your own"
text = "If needed, we provide a climbing course so you can reach the top of the mountain on your own next time."

# --- Case studies: replace the [placeholders] before going live ------------
[[extra.cases]]
kicker = "[Sector] · GIS & spatial modelling"
title = "[Case study title: the question the client needed answered]"
text = "[Two sentences: the situation, what we did, and the outcome in the client's terms.]"
client = "[Client name or \"An international organisation\"]"

[[extra.cases]]
kicker = "[Sector] · Official statistics & SDMX"
title = "[Case study title]"
text = "[Two sentences: the situation, what we did, and the outcome in the client's terms.]"
client = "[Client name]"

[[extra.cases]]
kicker = "[Sector] · AI integration"
title = "[Case study title]"
text = "[Two sentences: the situation, what we did, and the outcome in the client's terms.]"
client = "[Client name]"

+++
