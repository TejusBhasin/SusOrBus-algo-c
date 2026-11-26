# Sus Or Bus

**Sus Or Bus** is an evidence-based website safety, privacy, and risk analyzer. Paste any link before clicking to receive a transparent 0–100 risk score, verdict (`BUS`, `MILDLY SUS`, or `SUS`), granular technical evidence, tracker disclosures, terms & privacy analysis, and an isolated sandbox preview.
        -
Sus Or Bus analyzes a submitted website using deterministic, rule-based checks; it does not use an AI model to decide the result. It validates the URL and safely fetches the page, then inspects its HTML and security headers for signals such as insecure or cross-origin password forms, third-party scripts and trackers, iframes, suspicious domain patterns, and scam-related phrases. It also checks the page for links to privacy and terms policies, fetches those policies when available, and looks for disclosure language. Findings are deduplicated and combined using configured severity, confidence, and finding-specific weights (with an additional tracker penalty) to calculate the 0–100 risk score and verdict. The report includes the evidence behind the findings. Optional runtime browser analysis is performed only when an isolated browser worker is configured; otherwise it is reported as unavailable. The scanner examines the submitted page and discovered policy pages—it does not crawl Google Search Console or every page on the site. These automated heuristics can miss issues or produce false positives, so a score is not a guarantee that a site is safe.

Please note that this project is not vibe coded, but I like the round, glossy look better. Additionally, this project is not authorized for commercial use and is not compliant with HIPPA regulations. Please do not submit sensitive information to Sus Or Bus. 

The original prototype for Sus Or Bus was vibe coded, but the algorithm and non-vibe-coded project were developed at the Capital Hackathon by a hack club, which took place from Friday, October 16, to Sunday, October 18, 2026. I have now removed the AI-only black box from the previous prototype and have created an automation to sync changes on this repository to the algorithm and the more refined and better-looking Sus Or Bus that is partially vibe coded in terms of CSS and design. 

For reference, I did not transfer the CSS and design to VS Code and swap it to vercel because the Chrome extension and the iOS app rely on the same host for data coordination and datasets, making it hard to migrate.

Just for a last piece of clarification, this is not vibe coded, and the mainstream site is only vibe coded in terms of design. 

The Build-Base44-Bundle.js file helps sync base44 to this current repository for a different version of Sus Or Bus, which I am not planning on submitting to Capital. I do this because I want them to have the same backend algorithm, which is relatively simple. 
