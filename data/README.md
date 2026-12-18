# Data Files

This folder contains the three datasets used in my COMM 1280 final data project on social media bots. All three files are the original downloads. I did not save cleaned copies. All cleaning was done in Python inside the analysis notebooks.

## Files

### `which_social_media_platforms_are_most_popular_data...csv`
- **Source:** Pew Research Center, social media fact sheet (U.S. adults)
- **Contents:** Percent of U.S. adults who use each social media app, with one row per survey year and one column per app. The latest row is 2026.
- **Cleaning (in the notebook):** Removed footnote rows, converted percentages stored as text (like "84%") into numbers, and selected the 2026 row.

### `chart_data_2025-05-23.csv`
- **Source:** Pew Research Center, "How often teens visit online platforms"
- **Contents:** Percent of U.S. teens ages 13 to 17 who visit each of five platforms (YouTube, TikTok, Instagram, Snapchat, Facebook), by how often they visit, plus a "Do not use" column. Survey conducted Sept. 18 to Oct. 10, 2024.
- **Cleaning (in the notebook):** Skipped the title row, removed footnote rows, converted percentages into numbers, and calculated "ever use" as 100 minus "Do not use" (approximate, since non-responses are not shown).

### `CSER-2026_Q2.csv`
- **Source:** Meta, Community Standards Enforcement Report (Q2 2026)
- **Contents:** Enforcement data by app, policy area, metric, and quarter, with the columns app, policy_area, metric, period, and value.
- **Cleaning (in the notebook):** Converted values stored as text with commas into numbers, then filtered to 2026, the Spam and Fake Accounts policy areas, and the "Content Actioned" metric. Fake Accounts data exists only for Facebook, because Meta says it cannot currently estimate that metric for Instagram.

## Data without a file

TikTok and YouTube publish their enforcement numbers as interactive charts, not downloadable files, so I recorded those figures directly from each report.

- TikTok: accounts removed and videos removed from fake accounts, by quarter (2020 to 2026)
- YouTube: channels removed and comments removed by reason, July to September 2026

## Limitations
- The adult Pew data is from 2026 and the teen data is from 2024.
- Platform numbers measure enforcement, not how many bots exist, and each company defines and counts differently.

## Sources
**Research studies**
Luceri, L., Salkar, T. V., Balasubramanian, A., Pinto, G., Sun, C., & Ferrara, E. (2026). Coordinated inauthentic behavior on TikTok: Challenges and opportunities for detection in a video-first ecosystem. Proceedings of the International AAAI Conference on Web and Social Media (ICWSM). https://ojs.aaai.org/index.php/ICWSM/article/view/42711/50271
Ng, L. H. X., & Carley, K. M. (2025). A global comparison of social media bot and human characteristics. Scientific Reports, 15, 10973. https://pmc.ncbi.nlm.nih.gov/articles/PMC11958817/
Stieglitz, S., Brachten, F., Berthelé, D., Schlaus, M., Venetopoulou, C., & Veutgen, D. (2017). Do social bots (still) act different to humans? Comparing metrics of social bots with those of humans. In Social Computing and Social Media: Human Behavior (pp. 379-395). Springer. https://doi.org/10.1007/978-3-319-58559-8_30
Factcheck LT. (2025). How bots affect discussions: A study of YouTube comments in March 2025. https://factcheck.lt/eng/news/youtube_botnet_march2025/
**Platform data**
TikTok. (n.d.). Community Guidelines Enforcement Report. https://www.tiktok.com/safety/en/transparency/cg-report
Meta. (2026). Community Standards Enforcement Report, Q2 2026 [Dataset: CSER-2026_Q2.csv]. Fake Accounts page: https://transparency.meta.com/reports/community-standards-enforcement/fake-accounts/ and Spam page: https://transparency.meta.com/reports/community-standards-enforcement/spam/
Google. (n.d.). YouTube Community Guidelines enforcement: Removals. Google Transparency Report. https://transparencyreport.google.com/youtube-policy/removals
**Survey data**
Pew Research Center. (n.d.). Social media fact sheet. https://www.pewresearch.org/internet/fact-sheet/social-media/
Pew Research Center. (n.d.). How often teens visit online platforms. https://www.pewresearch.org/chart/how-often-teens-visit-online-platforms/
Cybersecurity and Infrastructure Security Agency. (n.d.). Social media bots infographic set. https://www.cisa.gov/sites/default/files/publications/social_media_bots_infographic_set_508.pdf
**Images**
Unsplash, blue plastic robot toy: https://unsplash.com/photos/blue-plastic-robot-toy-R4WCbazrD1g. Credit the photographer as "Photo by [name] on Unsplash." I can't see the name from the link, so grab it from the page.
Cloudflare. (n.d.). What is a bot? https://www.cloudflare.com/learning/bots/what-is-a-bot/
Buffer. (n.d.). Bot or not? Identifying Twitter bots with machine learning. https://buffer.com/resources/bot-not-identifying-twitter-bots-machine-learning/
