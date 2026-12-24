"scraping bot"
Web-scraping ai bots disrupt databases and journals https://www.nature.com/articles/d41586-025-01661-4

LLMs applied to web scraping and web crawling: a systematic review https://link.springer.com/content/pdf/10.1007/s00607-026-01666-5.pdf

Scrapers Selectively Respect robots.txt Directives: Evidence From a Large-Scale Empirical Study https://dl.acm.org/doi/pdf/10.1145/3730567.3764471

Ad Click Fraud Detection Using Machine Learning and Deep Learning Algorithms https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10847816
* Most effective method was a decision tree with mouse-related features

"bot detection"
Results only talk about social media bot detection

"scraper bot detection"
Detecting and Mitigating the New Generation of Scraping Bots - Elisa Chiapponi https://theses.hal.science/tel-04443915/document
* Server-side detection of residential proxies using RTT
* Detection using Retransmission Protocols (MRP)
* Honeypot

Detecting scrapers on E-commerce websites using a reduced feature set - Umberto Fontana et al. https://hal.science/hal-05319353/file/124_POSTER.pdf
* ML classification using request-derived features
* Good results but in controlled environment (three online stores)

Online bot detection using real-time Machine Learning classification - Robin-Gilles BECKER https://thesis.dial.uclouvain.be/server/api/core/bitstreams/cc5e40f6-05d9-4cb8-94a4-854b8a9b544e/content
* Used honeypot pages to identify bots for dataset creation
* ML classification using request-derived features

Detecting of Robotic Imitation of Human on-the-Website Activity With Advanced Vector Analysis and Fractional Derivatives - Ivan P. Malashin et al. https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10505309
* Analysis of mouse dynamics leveraging fractional derivatives (no ml) using clusterisation models

Ghost Cursor - Xetera https://github.com/Xetera/ghost-cursor
* Enables generation of human-like movements

Identifying AI Web Scrapers Using Canary Tokens - Steven Seiden et al. https://arxiv.org/pdf/2605.13706
* Measures AI scraper systems rate of identification in their User-Agents, some chatbots like Grok impersonate Googlebot

 No bot allowed: detection of automated traffic on modern
booking platforms. Methods, insights, and current challenges - Umberto Fontana et al. https://hal.science/hal-05470994v1/file/ANUBIS2025_No_Bot_Allowed.pdf
* ML (XGBoost) classification using request-derived features




"bot detection mouse movement"
How Effective Is Mouse Dynamics Against Web Bots? A Study Across Different Sophistication Levels - Oguzhan Salman et al. https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11474814
* Automation-Based Attacks, Artificial Mouse Event Injection, Replay Attacks
* Short-Window DTW (dynamic time warping) Defense against replay attack: Session is compared against a short term history of sessions, infinite-window = a history of all the sessions on the website
* "extracted feature sets cannot fully capture complex behavioral patterns, favoring deep learning architectures like 1D-CNNs and LSTMs for their automatic feature extraction capabilities"
* "Acien et al. explored GAN-based approaches, showing how generative adversarial networks can produce near human mouse trajectories"
* Used unsupervised (**autoencoder** & isolation forest) andau supervised (random forest)
* Random forest worked better but was trained with the author's generated synthetic mouse movements vs human movements
* Controlled environment (two manually created websites)
* "demonstrates that a truly robust defense against sophisticated bots cannot rely on a single technology. Instead, it requires a hybrid, defense-in-depth approach that combines the strengths of behavioral modeling to detect anomalies, historical analysis like DTW to prevent session replay and deterministic, context-aware rules to validate the logic of user interactions"
* mouse dynamics ARE effective when combined with other detections

SCRAP: Synthetically Composed Replay Attacks vs. Adversarial Machine Learning Attacks against Mouse-based Biometric Authentication https://dl.acm.org/doi/epdf/10.1145/3411508.3421378
* SCRAP, is an ad-hoc technique, which compiles a subset of recorded mouse data history to build a sample that passes through specific target points.
* which moves beyond simple generation by combining short, genuine segments of mouse movements from historical datasets to create novel trajectories. These processed replays can bypass both behavioral models and historical comparison defenses like DTW

Fusion of Trajectory-Based and Behavioral Features for Session-Replay Bot Detection in Mouse Dynamics https://pdf.sciencedirectassets.com/280203/1-s2.0-S1877050926X20154/1-s2.0-S1877050926029509/main.pdf
* suggests spatial 2D Convolutional Networks instead of LSTM and RNN
* uses a fusion model of spatial 2d CNN named VGG16 + XGBoost, uses features extracted by the CNN + handcrafted to pass into XGBoost. Results were very good
* uses SapiMouse dataset, VERY small and taken in a controlled environment
* didn't use very sophisticated synthetic generation techniques

**Thoughts:**
Most research treats the problem as classification instead of anomaly detection, however classification can fail to detect new and more sophisticated attacks it has never seen, you never know what synthetic generation method the attacker is using. Also most research doesn't use the popular libraries used by scraping bot operators like ghost-cursor, instead they mostly create their own synthetic mouse movement generation, which differs from paper to paper.

BotGraph: Web Bot Detection Based on Sitemap https://arxiv.org/pdf/1903.08074
* Sitemap --> image --> CNN to classify crawlers and humans

Machine Learning Classification to Detect Bots Using Mouse Movement https://ieeexplore.ieee.org/abstract/document/11302154
* LR, SVM, KNN, RF, no deep learning, common kinematic features, 97% precision with RF

Boğaziçi University Mouse Dynamics Dataset https://data.mendeley.com/datasets/w6cxr8yc7p/2
* Dataset of OS mouse dynamics of 24 users

What Does It Take to Detect an AI Agent? Minimal Feature Sets
for Behavioral Detection under Browser Automation https://arxiv.org/pdf/2607.26935
* Uses human replay from CaptchaSolve30k warped via KD-tree matching to fit required movements
* XG-Boost achieves 100% detection, but via coincidental features (missing scroll events, empty raw mousemove streams before clicks, absent wheel events) rather than agent-specific signals
* Classifies between labels: human, bot, **agent**
* SAINT Transformer architecture achieves 100% detection with three labels
* Detection is easy under API-driven automation because automation APIs do not emit the raw pointer-move and wheel-delta streams that a physical input device produces.



"scraper bot detection" (review only)
Automation in Web Data Extraction: Opportunities, Challenges, and Ethical Considerations https://rjsaonline.com/journals/index.php/ijcds/article/download/541/685
* Differentiates web scraping vs data mining
* Amazing introduction and definition of scraping
* Lists different applications of web scraping

"bot detection mouse dynamics"
BOT DETECTION THROUGH BEHAVIOURAL SIGNALS https://polen.itu.edu.tr/server/api/core/bitstreams/60ed5f7d-03b0-4abf-ad93-43998d3d2eeb/content
* "To avoid detection, sophisticated bots are now using
machine learning to mimic human behavior"
* "Replay Attacks: It's likely that the majority of detection systems in use today
aren't built for dealing with replay attacks"
* Talks about keystroke dynamics (!)
* Detection is based on classifying JA4 fingerprints from the FoxIO JA4DB dataset. This fingerprint gives us features like protocol, tls version, etc
* Used XGBoost and Catboost with supervised learning, obtained 99% both models, catboost slightly higher recall
