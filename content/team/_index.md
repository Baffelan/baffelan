+++
title = "Team"
template = "team.html"
description = "The people on the rope with you: Baffelan's team of data scientists, statisticians and researchers."

[extra]
kicker = "Team"
heading = "The people on the rope with you."
intro = "On a serious climb, everyone is tied to the same rope. Each of us brings a different skill, and each of us is responsible for getting you to the top and back down safely."

# ---------------------------------------------------------------------------
# Core team, shown in this order with full bios. The first three also appear
# on the homepage.
#   photo    optional, e.g. "/images/team/giulio.jpg" (portrait, ~4:5).
#            While empty, the person's initials are shown instead.
#   links    optional list of { label, url }
# ---------------------------------------------------------------------------
[[extra.core]]
name = "Giulio"
initials = "GI"
role = "CEO & Lead Data Scientist"
credentials = "PhD, Mathematics"
summary = "PhD in Mathematics and 15+ years across data science, AI and statistics. Chooses the mountains worth climbing."
bio = "Giulio has a PhD in Mathematics and more than fifteen years of experience across data science, AI, statistics and innovation management. He has taught data science as a Senior Lecturer at the University of Canterbury in New Zealand, led a team building an AI-integrated data discovery platform, and today works on SDMX-based data systems for official statistics. He founded Baffelan to take data science where it can do the most good. As CEO, he chooses the mountains worth climbing and makes sure the right people are on the rope."
tags = ["Data systems & SDMX", "Data science & AI", "Data governance", "Complex networks"]
photo = "/images/team/giulio.jpg"
links = [
    { label = "Website", url = "https://www.gvdallariva.net/" },
    { label = "GitHub", url = "https://github.com/gvdr" },
]

[[extra.core]]
name = "Ahmed"
initials = "AH"
role = "Head of Methodology"
credentials = "PhD, Causal Machine Learning"
summary = "PhD in Causal Machine Learning. Makes sure the impact evaluation and the AI actually hold up."
bio = "Ahmed has a PhD in Causal Machine Learning. His personal mountain has always been bridging the gap between rigorous causal inference and AI, working out the right way to bring the two together in a statistical pipeline. Along the way he's built several open source tools that put those methods into practice. At Baffelan, he's the one making sure the impact evaluation work and AI integration actually hold up."
tags = ["Causal inference", "Impact evaluation", "AI in statistical pipelines", "Open-source tooling"]
photo = "/images/team/ahmed.jpg"
links = []

[[extra.core]]
name = "Mela"
initials = "ME"
role = "User Research"
credentials = "PhD, Human-Computer Interaction"
summary = "PhD in Human-Computer Interaction. Keeps asking who we're climbing for, at every stage."
bio = "Mela has a PhD in Human-Computer Interaction, with a focus on human-centred design and digital adoption. She knows that in data projects the maths can be pristine and yet nobody uses the tool that has been built. One of the reasons is that experts can get absorbed in the technical challenge and forget to fit the path to the people who'll walk it. Her job at Baffelan is to keep asking who we're climbing for, and to check in with them at every stage. She makes sure the client doesn't get abandoned at the parking lot after handing over the brief."
tags = ["Human-centred design", "Digital adoption", "User research"]
photo = "/images/team/mela.jpg"
photo_position = "50% 42%"   # which part of the photo shows when a card crops it (default 50% 20%)
links = []

# ---------------------------------------------------------------------------
# Wider team, shown as smaller cards. Fill in role and a one-line bio,
# then set show = true. People with show = false stay hidden.
# ---------------------------------------------------------------------------
[[extra.wider]]
name = "Connor"
show = false
initials = "CO"
role = "[Role]"
summary = "[One-line bio]"
photo = ""

[[extra.wider]]
name = "Hussain"
show = false
initials = "HU"
role = "[Role]"
summary = "[One-line bio]"
photo = ""

[[extra.wider]]
name = "Reilly"
show = false
initials = "RE"
role = "[Role]"
summary = "[One-line bio]"
photo = ""

[[extra.wider]]
name = "William"
show = false
initials = "WI"
role = "[Role]"
summary = "[One-line bio]"
photo = ""

# --- Collaborators. Sara and Tomás are PREVIEW-ONLY fakes (AI-generated faces) ---
[[extra.wider]]
name = "Zak"
initials = "ZA"
role = "Subsurface & Spatial Modelling"
summary = "Over a decade in geoscience: ore bodies, groundwater, and surface change mapped from satellite imagery. Delves under the mountain and maps where dragons may lie."
photo = "/images/team/zak.jpg"
show = true

[[extra.wider]]
name = "Samantha"
initials = "SA"
role = "Earth Observation & Data Governance"
summary = "Reads coasts and forests from satellite imagery, and has wrangled spatial data from the Netherlands to the Pacific. Surveys the mountain from orbit and keeps our route maps in check."
photo = "/images/team/samantha.jpg"
show = true

[[extra.wider]]
name = "Sara"
initials = "SA"
role = "Survey Statistician"
summary = "Designs samples and weights for official surveys. On the rope for statistics projects."
photo = "/images/team/example-sara.jpg"
show = true

[[extra.wider]]
name = "Tomás"
initials = "TO"
role = "Data Engineer"
summary = "Tames streaming data and fragile pipelines so the analysis stays right."
photo = "/images/team/example-tomas.jpg"
show = true
+++
