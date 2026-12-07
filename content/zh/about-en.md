+++
title = "Profile & Portfolio"
layout = "about"
ui_lang = "en"                            # 页面语言（zh / en），用于模板选择 UI 文案
url = "/en/about/"                        # 英文版固定 URL
date = 2026-01-30T10:00:00+08:00
draft = false

# ======================================================================== Profile
name = "Mingming Ruyue"                   # display name (mock)
nickname = "Simons"
job_intent = "Professional interjection artist"   # headline
bio = "Inserting every remark that should stay unsaid, at every moment it should stay unsaid."
job_status = "Employed"
expected_city = "Yiwu / Remote"
expected_salary = "Negotiable"
birth = "2002.01"
gender = "Male"
website = "https://simons.qzz.io"
motto = "Difficult things are done from the easy; great things from the small."
address = "Yiwu, Zhejiang"
avatar = "/about/avatar.jpg"

# ======================================================================== Self evaluation
[[self_eval]]
text = "3 years of full-stack experience, fluent in the React stack; led performance work on single-page apps and cut first paint time by 40%."

[[self_eval]]
text = "Design-minded engineer: collaborates closely with design teams and cares about detail and user experience."

[[self_eval]]
text = "Comfortable with front-end tooling and CI/CD; experience building component libraries and improving team efficiency."

# ======================================================================== Skills (icons are Font Awesome 4 names)
[[skills]]
name = "Front-end Development"
icon = "fa-code"
description = "Building fast, responsive modern web pages with both experience and performance in mind"
tags = ["HTML/CSS", "JavaScript", "Vue", "React", "TailwindCSS"]
level = 7

[[skills]]
name = "UI/UX Design"
icon = "fa-paint-brush"
description = "Designing clean, usable product interfaces from the user's point of view"
tags = ["Figma", "Prototyping", "Visual design", "User research"]
level = 7

[[skills]]
name = "Back-end Development"
icon = "fa-server"
description = "Lightweight back-end services and front-end/back-end data exchange"
tags = ["Go", "Node.js", "MySQL", "Redis", "RESTful API"]
level = 3

[[skills]]
name = "Tools & Productivity"
icon = "fa-cogs"
description = "Fluent with development tooling to raise efficiency and keep quality"
tags = ["Git", "Docker", "CI/CD", "VS Code", "Performance"]
level = 5

[[skills]]
name = "Graphic Design"
icon = "fa-picture-o"
description = "Visual design skills for posters, brand materials and other print work"
tags = ["Photoshop", "Illustrator", "Layout", "Brand visuals", "Color theory"]
level = 6

[[skills]]
name = "Typography & Layout"
icon = "fa-align-left"
description = "Grid and typographic principles that balance hierarchy and readability"
tags = ["Grid systems", "Typography", "Information hierarchy", "Visual rhythm"]
level = 6

[[skills]]
name = "Photography"
icon = "fa-camera"
description = "Composition and lighting for product and scene shoots, including post-processing"
tags = ["Composition", "Lighting", "Lightroom", "Retouching", "Product shots"]
level = 5

[[skills]]
name = "Video Production"
icon = "fa-film"
description = "Shooting and editing workflow, able to deliver short films end to end"
tags = ["DaVinci Resolve", "After Effects", "Editing", "Color grading", "Storyboards"]
level = 7

[[skills]]
name = "Directing"
icon = "fa-video-camera"
description = "An eye for audio-visual language and storytelling, coordinating set and content"
tags = ["Storyboards", "Mise-en-scène", "Narrative structure", "Teamwork"]
level = 4

# ======================================================================== Experience
[[experiences]]
title = "Deployment Solution"
company = "T** Foundation"
period = "2024.07 - 2024.08"
details = [
    "Fixed the foundation's website deployment and improved desktop and mobile layouts"
]
[[experiences]]
title = "Front-end Solution"
company = "Wuxiang (Nantang DAO)"
period = "2025.04 - 2025.05"
details = [
    "Built and deployed the rural map project for the Chengdu and Ya'an regions"
]

[[experiences]]
title = "Front-end Development Intern"
company = "Sample Internet Co."
period = "2022.07 - 2022.12"
details = [
    "Helped build the company website and campaign pages with multi-device support",
    "Took part in front-end code review, fixed 30+ production bugs and improved stability",
    "Learned and applied TailwindCSS, Pinia and related tools, shipping independent modules"
]

[[experiences]]
title = "Personal project — Minimal blog"
period = "2025.01 - 2026.01"
details = [
    "Static blog built with Hugo + TailwindCSS, with categories, tags and search",
    "Custom theme styles and responsive layout for desktop, tablet and phone",
    "Deployed to GitHub Pages with automated builds on every push"
]

# ======================================================================== Selected works
[[projects]]
name = "Corporate Website Rebuild"
desc = "React + Tailwind, responsive design, 60% faster first paint"
tags = ["React", "Performance", "Responsive"]
svg = '''<svg viewBox="0 0 100 100" fill="currentColor">
  <rect x="10" y="10" width="80" height="80" rx="4" stroke="currentColor" stroke-width="2" fill="none"/>
  <line x1="30" y1="30" x2="70" y2="30" stroke="currentColor" stroke-width="1.5"/>
  <line x1="30" y1="50" x2="80" y2="50" stroke="currentColor" stroke-width="1.5"/>
  <line x1="30" y1="70" x2="60" y2="70" stroke="currentColor" stroke-width="1.5"/>
</svg>'''
cover = "/images/project-mock-1.png"
url = "https://example.com/project/1"
intro = "Corporate website rebuild (mock): a refresh around brand image and access performance, with a new information architecture, a unified design language and multi-device support."
[projects.star]
situation = "The old site loaded slowly, styles were inconsistent and mobile was poor"
task = "Rebuild the site and improve first paint without disrupting the business"
action = "Rebuilt the page structure with React + Tailwind, split routes and components, added lazy loading and code splitting"
result = "First paint down 60%, with a clear drop in mobile bounce rate"

[[projects]]
name = "E-commerce Mini Program"
desc = "Vue3 + UniApp, with categories, cart and payment integration"
tags = ["Vue3", "UniApp", "Mini program"]
svg = '''<svg viewBox="0 0 100 100" fill="currentColor">
  <rect x="20" y="15" width="60" height="70" rx="6" stroke="currentColor" stroke-width="2" fill="none"/>
  <circle cx="35" cy="30" r="2" fill="currentColor"/>
  <circle cx="45" cy="30" r="2" fill="currentColor"/>
  <circle cx="55" cy="30" r="2" fill="currentColor"/>
  <circle cx="65" cy="30" r="2" fill="currentColor"/>
  <rect x="30" y="45" width="40" height="35" rx="2" stroke="currentColor" stroke-width="1.5" fill="none"/>
</svg>'''
cover = "/images/project-mock-2.png"
url = "https://example.com/project/2"
intro = "E-commerce mini program (mock): a lightweight mobile shopping app covering browsing, cart and checkout."
[projects.star]
situation = "Needed a reusable e-commerce mini program quickly"
task = "Ship the core shopping flow and basic operations features"
action = "Built pages and state management with Vue3 + UniApp, packaged reusable product cards and cart logic, integrated a sample payment API"
result = "Delivered multi-platform support and launch on time; core flows passed acceptance"

[[projects]]
name = "Data Visualization Platform"
desc = "ECharts + TypeScript, multi-dimensional views with custom filters"
tags = ["TypeScript", "ECharts", "Data visualization"]
svg = '''<svg viewBox="0 0 100 100" fill="currentColor">
  <rect x="10" y="10" width="80" height="80" rx="4" stroke="currentColor" stroke-width="2" fill="none"/>
  <polyline points="20,70 30,50 40,60 50,30 60,45 70,20 80,35" stroke="currentColor" stroke-width="2" fill="none"/>
  <line x1="20" y1="80" x2="80" y2="80" stroke="currentColor" stroke-width="1.5"/>
</svg>'''
cover = "/images/project-mock-3.png"
url = "https://example.com/project/3"
intro = "Data visualization platform (mock): dashboards for operations and business analysis, with filters, linked charts and export."
[projects.star]
situation = "Business data was scattered with no shared analysis entry point"
task = "Build a configurable dashboard supporting common filter dimensions"
action = "Modelled data with TypeScript, packaged chart components on top of ECharts, added filters and cross-chart linking"
result = "A reusable dashboard template that cut repetitive development work"

[[projects]]
name = "Personal Blog System"
desc = "Hugo + Tailwind, statically deployed, with search and categories"
tags = ["Hugo", "Static site", "TailwindCSS"]
svg = '''<svg viewBox="0 0 100 100" fill="currentColor">
  <rect x="15" y="15" width="70" height="70" rx="4" stroke="currentColor" stroke-width="2" fill="none"/>
  <line x1="25" y1="30" x2="65" y2="30" stroke="currentColor" stroke-width="1.5"/>
  <line x1="25" y1="40" x2="75" y2="40" stroke="currentColor" stroke-width="1.5"/>
  <line x1="25" y1="50" x2="60" y2="50" stroke="currentColor" stroke-width="1.5"/>
  <line x1="25" y1="60" x2="70" y2="60" stroke="currentColor" stroke-width="1.5"/>
</svg>'''
cover = "/images/project-mock-4.png"
url = "https://example.com/project/4"
intro = "Personal blog system (mock): a writing and portfolio site based on a static site generator, focused on load speed and reading experience."
[projects.star]
situation = "Needed a low-maintenance personal publishing site"
task = "Implement categories, tags and search with a good experience on every device"
action = "Generated static pages with Hugo, customised the Tailwind theme and responsive layout, set up automated build and deploy"
result = "Stable static deployment with an automated content update flow"

# ======================================================================== Open source
[[opensource]]
name = "GitHub"
desc = "Personal repositories and project sources"
url = "https://example.com/github"

[[opensource]]
name = "Tech Blog"
desc = "Articles on front-end tooling and performance"
url = "https://example.com/blog"

# ======================================================================== Education
[[education]]
school = "Chengdu University"
major = "Art Design"
degree = "Associate"
period = "2019.09 - 2023.06"
rank = "Top 30% of major"
details = [
    "Core courses: graphic design, two-dimensional composition",
    "GPA 3.6/4.0, university scholarship two years running",
    "Graduation project: brand advertising design for \"Qixiangzi kudzu root pastry\""
]


[[education]]
school = "Sample Exchange College (exchange)"
major = "Software Engineering"
degree = "Exchange student"
period = "2021.09 - 2022.01"
rank = "Top 10% of major"
details = [
    "Joined an international exchange program studying HCI and front-end tooling",
    "Built a mobile app with a team; won first prize in the course project"
]

# ======================================================================== Awards
[[awards]]
name = "University First-class Scholarship"
period = "2021 - 2022"

[[awards]]
name = "University Outstanding Thesis"
period = "2023.06"

[[awards]]
name = "Course Project First Prize (mobile app development)"
period = "2022.01"


# ======================================================================== Certificates
[[certificates]]
name = "2022 Future Designer Competition"
score = "National second prize"
date = "2022.12"

[[certificates]]
name = "Sichuan Creative Competition"
score = "Sichuan provincial third prize"
date = "2023.6"

# ======================================================================== Contact
[[contacts]]
name = "Email"
icon = "fa-envelope"
value = "reggiesimons2cy@gmail.com"
url = "mailto:reggiesimons2cy@gmail.com"

[[contacts]]
name = "GitHub"
icon = "fa-github"
value = "caoyang2002"
url = "https://github.com/caoyang2002"

[[contacts]]
name = "X"
icon = "fa-twitter"
value = "@reggiesimons"
url = "https://x.com/reggiesimons"

[[contacts]]
name = "Telegram"
icon = "fa-telegram"
value = "@Simons_Reggie"
url = "https://t.me/Simons_Reggie"
+++
