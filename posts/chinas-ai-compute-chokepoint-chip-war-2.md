================================================================================
CHINA'S AI COMPUTE CHOKEPOINT: HOW THE CHIP WAR 2.0 IS BEING FOUGHT
================================================================================

A NOTE ON AUTHORSHIP AND METHOD
--------------------------------------------------------------------------------

This document was not written from a single source. It emerged from an extended
dialogue in which the argument was tested repeatedly: claims were challenged,
weak points were probed, and figures were checked against published reporting
and analyst estimates. Where the dialogue pushed a claim to its limit, the text
says so. Where a figure is disputed or unverified, it is labelled as such.

The sources cited inline are the ones that surfaced in that process. They are
not exhaustive, and some are secondary reporting rather than primary documents.
Readers should treat analyst estimates (Morgan Stanley, Maybank, Bernstein,
JPMorgan, HSBC, RAND, the Centre for Technology & Statecraft) as estimates, not
measurements, and treat self-reported figures from companies and governments
with the usual caution. The two books named in section 16 are real and
independently published; they are used here as framing, not as evidence for
current figures.

================================================================================
EXECUTIVE SUMMARY (for readers in a hurry)
================================================================================

The United States and China are in a long contest over who can make the most
advanced computer chips. The most important bottleneck is a lithography machine,
which prints microscopic circuit patterns onto silicon wafers. One company, ASML
of the Netherlands, makes the best of these machines, and export controls have
kept the most advanced ones out of China.

China has no extreme-ultraviolet (EUV) machines at all, and only a small number
of the newest deep-ultraviolet (DUV) machines. It does have about 270 older DUV
machines, and it is using them, through a costly trick called multiple
patterning, to make advanced AI chips for Huawei and others. This is a
time-buying strategy: keep making good-enough chips until China can build its own
advanced lithography machines.

The risk is that the equipment China already owns will wear out and lose
official support before domestic replacements are ready. A proposed U.S. law,
the MATCH Act, would cut off ASML's maintenance and spare parts for machines
already sold to China. If that happens around 2027-2028, and China's own EUV
machines are still years away (most estimates say 2030 or later), China's
advanced chip capacity will shrink rather than collapse.

A second bottleneck is high-bandwidth memory (HBM), the fast memory that AI chips
need. China's domestic HBM works but has low yield and is years behind the
leaders. A third, quieter problem is that chips and machines wear out: GPUs fail
under heavy use, and lithography machines lose precision without maintenance.

China is not passive. It has stockpiled machines and spare parts, built a local
maintenance industry, and is pouring money into domestic lithography. It also
has leverage of its own, especially control of gallium and germanium, which are
needed for many chips and optical devices.

The most likely outcome is not that China's chip industry collapses, but that it
splits: a domestic industry that survives and improves slowly, while the very
frontier stays out of reach until China can make its own EUV machines and HBM.
The historian's parallel is the 1980s U.S.-Japan chip war, but China is a very
different opponent from Japan, and the ending is unlikely to be the same.

================================================================================
THE FULL STORY
================================================================================

1. WHAT A LITHOGRAPHY MACHINE DOES, AND WHY IT MATTERS

A computer chip is built in layers, like a very complicated stencil. Each layer
is printed onto a silicon wafer by shining light through a mask. The machine that
does this is called a lithography machine, and it is the most important tool in a
chip factory. The smaller the features it can print, the more advanced the chips
it can make.

There are two main kinds of lithography machine in use today. The older kind
uses deep-ultraviolet light, or DUV, with a wavelength of 193 nanometres. The
newer kind uses extreme-ultraviolet light, or EUV, with a wavelength of 13.5
nanometres, more than fourteen times shorter. Shorter wavelength means finer
detail, so EUV is the key to the most advanced chips.

One company, ASML of the Netherlands, makes both kinds. It is the only company in
the world that sells EUV machines commercially, and it dominates the market for
high-end DUV machines. This makes ASML a chokepoint in the global chip industry.

2. WHAT CHINA HAS, AND WHAT IT DOES NOT HAVE

China has no EUV machines. It has never been sold any. There are roughly 314 EUV
machines in the world, all outside mainland China, and ASML tracks every one of
them. An EUV machine weighs about 150 tons and cannot be smuggled.
[Sources: ASML statements to the U.S. government; ASML CEO Christophe Fouquet's
public remarks; Centre for Technology & Statecraft estimates.]

China does have DUV machines, but the picture is uneven. The newest and best DUV
machines, models called the NXT:2000i and above, have been export-controlled
since 2023. China holds perhaps 28 of the 2050i and 2100i models, bought before
the controls tightened, and new shipments are essentially cut off.
[Sources: Centre for Technology & Statecraft inventory estimate, early 2026;
Dutch export licensing rules; ASML statements that new NXT:2000i-and-above
shipments to China are effectively blocked.]

What China has in quantity is the older NXT:1980i. It holds roughly 270 of them,
and they are the workhorses of its advanced production.
[Source: Centre for Technology & Statecraft.]

3. WHY OLDER DUV MACHINES CAN STILL MAKE ADVANCED CHIPS, AT A COST

A single exposure from a DUV machine can print features down to about 38
nanometres, with a spacing between lines of about 76 to 80 nanometres. Advanced
chips need much finer spacing: around 40 nanometres for metal lines and 30
nanometres for the fins that form transistors.
[Sources: Rayleigh-limit calculations for 193nm immersion lithography; TSMC N7
process specifications as reported by third-party teardown analysts.]

The trick that bridges the gap is called multiple patterning. Instead of printing
a pattern once, the factory prints it several times with small shifts, and the
overlapping patterns produce finer features. This works, and it has taken DUV to
7nm and even to a 5nm-class process, as SMIC, China's leading chipmaker, has
shown.
[Sources: TechInsights teardowns of SMIC N+2 and N+3 processes; SemiAnalysis
analysis of SMIC N+3 transistor density.]

But multiple patterning is expensive and unreliable. Each extra exposure adds
chances for error, so yields fall. Industry estimates put yields at 20 to 30
percent, against much higher figures for EUV-based processes, and costs 40 to 50
percent higher than the equivalent TSMC process.
[Sources: analyst estimates widely reported in 2025-2026; TechInsights
assessments. These are estimates, not disclosed figures from SMIC.]

This is why the newest DUV models matter. They do not print finer features than
the older ones. What they do better is line up each layer precisely and run
faster. The NXT:2100i holds overlay error to about 1.3 nanometres, against 2.5
nanometres for the 1980i, and runs at 295 wafers per hour against 275. In a
process that stacks dozens of exposures, those differences decide whether the
factory gets acceptable yield or a pile of defective chips.
[Sources: ASML product specifications for the NXT:1980Di, NXT:2000i, NXT:2050i,
and NXT:2100i.]

4. CHINA'S TIME-BUYING STRATEGY

China's plan is straightforward. Use the ASML machines it already has to keep
making advanced AI chips, especially Huawei's Ascend 950 series, on SMIC's
advanced processes, until China can build its own EUV machines. Ascend gets
priority over Huawei's Kirin phone chips for the same limited capacity, a
competition that Huawei executive Richard Yu has acknowledged.
[Sources: Richard Yu's public remarks on capacity competition; reporting on
Ascend 950 production at SMIC; Counterpoint Research estimates on China's
advanced chip supply shortage.]

The strategy is coherent, but it depends on a fleet that is itself aging, and on
a maintenance relationship that is politically fragile.

5. THE MATCH ACT: THE MAIN POLICY RISK

The most direct threat to China's existing fleet is a proposed U.S. law called
the MATCH Act. It has been folded into the FY2027 National Defense Authorization
Act, a must-pass defense bill, and was likely to be signed into law in early
2027 after stalling in the House in December 2026.
[Sources: congressional reporting on the FY2027 NDAA; Chinese Ministry of
Commerce statements in December 2026; Bernstein and HSBC analyst notes on the
legislative timeline.]

The key provision would cut off after-sales maintenance, repair, and software
updates for advanced DUV machines already sold to China. That matters because
lithography machines are not like toasters. They need constant calibration,
replacement parts, and software updates to hold their precision. Without them,
they do not stop working, but they gradually become less accurate and less
productive.
[Sources: ASML and industry descriptions of lithography maintenance requirements;
former BIS officials' public comments on the expected effects of a maintenance
cutoff.]

The timeline is not immediate. After the law is signed, there is a 150-day
consultation with allies on whether they are aligned, and a compliance window
capped at 240 days, with a possible 90-day extension. That puts actual
enforcement somewhere between mid-2027 and mid-2028.
[Sources: text of the MATCH Act as incorporated into the NDAA; Bernstein and
HSBC timeline estimates.]

The Netherlands is resisting. The Dutch government has lobbied against the bill,
and a December 8 draft removed the presumption that maintenance licenses would be
denied, leaving more discretion to regulators. The rules may be softened. But the
direction is clear.
[Sources: Dutch trade ministry statements; HSBC analysis of the December 8 text;
Dutch parliamentary questions on forced breach of contract.]

6. WHAT CHINA HAS DONE TO PREPARE

China has not been idle. By early 2026 it held roughly 343 immersion DUV
machines, having spent over $13 billion in 2024 and 2025 on about 180 NXT:1980i
systems. Some memory makers, including CXMT and YMTC, are reported to hold
three-year reserves of spare parts.
[Sources: Centre for Technology & Statecraft inventory estimate; Chinese customs
data on lithography imports; reporting on CXMT and YMTC spare parts reserves.]

A local maintenance ecosystem is also forming, built around third-party repair
teams, former ASML engineers, and vocational training programs that graduate
about 80 people a year in Shanghai. This can extend the life of machines, but it
cannot restore the original factory-level precision and yield. Production will
not stop, but yield and throughput will decline, and the effect is expected to
appear six to twelve months after a cutoff.
[Sources: reporting on Shanghai lithography maintenance training programs;
former BIS officials' public comments; industry analysts' assessments of
third-party maintenance limits.]

7. CAN CHINA BUILD ITS OWN MACHINES?

Domestic alternatives exist on paper but remain work in progress. Reports of mass
production of domestic immersion DUV machines, five units in 2026 and twenty in
2027, are disputed, and there is no evidence they have been adopted by commercial
chip factories for high-volume production. A domestic model called the SSA800 is
reportedly still in testing, with overlay around 2.3 to 2.5 nanometres and
throughput of 150 wafers per hour, against ASML's 275.
[Sources: The Information and Reuters reports on domestic DUV production claims;
TechInsights analysts' public skepticism; Chinese media debunking of "28nm
immersion DUV first batch delivery" rumors; SEMICON China reporting.]

Domestic EUV is further behind. A light-source prototype from a company called
Langdao Silex produces more than 15 watts, against the 250 watts ASML has run in
commercial production since 2018. The company itself speaks of three to five
years to mass production. RAND Corporation's expert survey puts the probability
of commercial EUV mass production in China by 2030 at roughly 10 percent.
[Sources: Langdao Silex public statements and prototype demonstrations; ASML
light source specifications; RAND Corporation Delphi expert survey on China's
EUV prospects; UBS and Nvidia CEO Jensen Huang's public assessments, which
differ on timing.]

The overall assessment is that China's lithography industry sits near ASML's
mid-2000s level, and that full replacement may take seven to ten years.
[Sources: analysts' public assessments, including TechInsights and industry
consultants.]

8. HBM: THE SECOND BOTTLENECK

AI chips need fast memory, and the fastest kind is called high-bandwidth memory,
or HBM. Making HBM also requires DUV lithography, and China's domestic HBM, from
CXMT, uses the same multiple-patterning approach.
[Sources: TechInsights and SemiAnalysis analyses of CXMT HBM processes.]

The results are not yet competitive. Front-end yield is around 30 percent and
overall yield around 40 percent, against roughly 70 percent for SK Hynix, the
Korean leader. Performance is closer to the previous-generation HBM3 than to
current HBM3E.
[Sources: Reuters reporting on CXMT HBM yields; TechInsights and SemiAnalysis
performance assessments. Yield figures are estimates and have not been disclosed
by CXMT.]

China's stockpiled HBM was essentially used up by the end of 2025. Morgan Stanley
expects the shortage to continue until 2027, with domestic supply then supporting
only about 800,000 AI chips. Maybank is more pessimistic, estimating that only
about 240,000 Ascend 950DT chips can be supported, forcing some 750,000 Ascend
950PR units onto slower LPDDR5 memory.
[Sources: Morgan Stanley and Maybank analyst estimates as reported in 2025-2026;
TechNews reporting on HBM inventory depletion.]

The consequences show up in prices. The Ascend 950DT costs more than 250,000
yuan, domestic AI chip prices are up 20 to 50 percent, and DeepSeek's order for
160,000 chips faces a wait of over a year.
[Sources: Chinese media and industry reporting on Ascend pricing and DeepSeek's
procurement order.]

9. THE QUIET PROBLEM: CHIPS WEAR OUT

A point that is easy to miss is that chips and machines wear out. GPUs age through
transistor degradation, silent data corruption, and memory errors. Meta's
training of its Llama 3 model on 16,384 H100 GPUs recorded 419 interruptions in
54 days, roughly one every three hours, with faulty GPUs responsible for 148 of
them, or 30.1 percent.
[Source: Meta's published Llama 3 training report, which documents the
interruption statistics.]

Typical operational lifespan is about three years, one to two under heavy use,
and the economic replacement cycle is 18 to 36 months. The implication is that
stockpiled GPUs and DUV machines are consumables. Without maintenance and
replacement channels, effective computing power declines year by year.
[Sources: Nature sub-journal study on accelerator aging; long-term study of
18,688 Nvidia GPUs; industry estimates reported by CNN and other outlets.
Lifespan figures vary by source and should be treated as ranges.]

10. SMUGGLING: A MARGINAL ESCAPE ROUTE

HBM and AI chips can be smuggled because they are small, valuable, and easy to
disguise or reroute through third countries. Nvidia's CEO Jensen Huang has
acknowledged that some chips reached China through smuggling, and the research
group Epoch AI estimates that between 290,000 and 1.6 million H100-equivalent
chips had been smuggled by the end of 2025. RTX 5090 graphics cards have been
dismantled at scale, their GPU cores and memory re-soldered onto custom server
boards; a specific figure of 60,000 is unverified.
[Sources: Jensen Huang's December 2026 congressional testimony; Epoch AI
smuggling estimates; HKEPC video reporting on RTX 5090 modification; Reuters
reporting on the Megaspeed case. The 60,000 figure and the "over one million"
chip figure were both raised in our discussion and could not be corroborated by
public sources, so they are flagged as unverified.]

Lithography machines cannot be smuggled. An EUV machine weighs 150 tons, a DUV
machine more than 18, and ASML tracks every unit.
[Sources: ASML public statements; ASML CEO remarks that shipping an EUV system
requires several 747 aircraft and that smuggling is not feasible.]

11. WHAT HAPPENS IF CHINA'S OWN MACHINES ARE NOT READY IN THREE YEARS?

If domestic DUV and EUV machines do not become viable within about three years,
around 2029, China's AI industry faces what might be called a capacity cliff.
Advanced training capacity shrinks, high-end inference is forced to downgrade,
and growth shifts from building more computing power to squeezing more out of
what exists.
[Sources: Morgan Stanley and Bernstein assessments of China's capacity windows;
IDC and Chinese industry reports on AI compute demand-supply gaps.]

This is better described as a slowdown than a shutdown. Mature processes,
advanced packaging techniques such as Chiplet, and domestic HBM provide buffers.
But the ceiling for frontier model training and top-tier inference is pressed
down. Industry estimates suggest the structural tension may not ease until 2028.
[Sources: Counterpoint Research estimates; Morgan Stanley and JPMorgan analyses;
IDC reports on global AI compute demand satisfaction rates.]

12. CHINA'S LEVERAGE BEYOND RARE EARTHS

China's leverage is real but limited. It controls 98.9 percent of primary gallium
and 68.6 percent of germanium, and prices outside China are nine to ten times
their 2023 levels. Its expansion in mature-process chips threatens Western
profitability. And the Western camp has internal contradictions: ASML and the
Dutch government resist U.S. restrictions, and China's 23 percent share of ASML's
third-quarter 2026 sales strengthens Dutch business opposition to decoupling.
[Sources: U.S.-China Economic and Security Review Commission reports; S&P Global
commodity analyses; ASML quarterly results and Dutch government statements;
JPMorgan analysis of ASML's China exposure.]

These are levers for causing asymmetric damage, not solutions to the lithography
bottleneck.

13. WHY CHINESE COMPANIES GIVE AWAY THEIR MODELS

Chinese AI labs such as DeepSeek, Kimi, Qwen, and Zhipu release open-weight
models, meaning anyone can download and run them. This is often read as a
deliberate attempt to starve OpenAI and Anthropic of revenue. The effect is real:
Chinese open-weight models have contributed to price cuts of 40 to 50 percent on
some products, and OpenAI's enterprise sales are reported to be 42 percent below
expectations.
[Sources: MIT Technology Review and Jefferies analyses of open-weight competition;
reported OpenAI enterprise sales shortfalls; Anthropic IPO filing language on
pricing pressure.]

But the motive is better understood as a forced change of battlefield. Chinese
labs cannot follow the American path of unlimited computing power and closed-source
high prices, so they release weights and compete on cost. Their total AI revenue
is only about 10 percent of OpenAI and Anthropic combined, and DeepSeek captures
only about 8 percent of spending on its own models.
[Sources: industry revenue estimates reported in 2025-2026; OpenRouter usage
data. These are estimates and vary by source.]

Open weights are also not the same as open-source collaboration. Overseas users
run the models on third-party services that often promise not to retain data, so
the labs cannot collect prompts. Feedback comes from public evaluations, papers,
and GitHub issues, which is discrete and delayed.
[Sources: OpenRouter endpoint documentation and zero-data-retention policies;
GitHub repositories for DeepSeek and Qwen inference code.]

14. PHOTORESIST: A CHOKEPOINT THAT IS OFTEN OVERSTATED

Photoresist is the light-sensitive chemical used in lithography. Japan, through
companies such as Tokyo Ohka, JSR, Shin-Etsu, and Fujifilm, controls about 80
percent of the global market and more than 90 percent of the high-end ArF and EUV
types. That sounds like a fatal chokepoint, but the reality is more nuanced.
[Sources: industry market share estimates; Japanese trade press reporting.]

Reports in June 2026 of a Japanese cutoff were disputed. Customs data shows China
imported more than 8,900 tons of photoresist from Japan between January and May
2026, with no cliff-like drop, and Japanese officials had denied similar rumors
in December 2025. Japan is also tied down by market dependence: China accounts
for about 28.2 percent of global photoresist demand, in a market worth roughly
$7.71 billion in 2024.
[Sources: Chinese customs data; Observer Network verification of the June 2026
reports; Japanese Chief Cabinet Secretary's December 2025 denial; market size
estimates from Chinese industry reports.]

China's preparations are real. KrF photoresist self-sufficiency passed 15 percent
in 2025, and ArF from Nanda Optoelectronics has passed SMIC's 14nm line
verification with small-batch supply. The truly fatal chokepoints remain
lithography, especially EUV, and HBM, not photoresist.
[Sources: Chinese industry reporting on photoresist localization; Nanda
Optoelectronics announcements; "02 Special Project" reporting.]

15. THE BOTTOM LINE

The situation is asymmetric. ASML loses revenue but not survival. China loses
actual production capacity.
[Sources: ASML quarterly results and guidance; JPMorgan and Morgan Stanley
analyses of ASML's China exposure; the structural argument developed throughout
our discussion.]

China's highest risk is the overlap between the DUV stockpile window, which runs
to about 2028, and the domestic EUV timeline, which is after 2030. The two-to-three-year
gap is the most dangerous period. The MATCH Act is the most direct policy risk,
but its fuse is long and the Netherlands is still contesting it.
[Sources: Morgan Stanley's "hold out until 2028" assessment; RAND and UBS EUV
timeline estimates; MATCH Act legislative timeline as reported by Bernstein and
HSBC.]

There is also a tension between state and market. The state pushes domestic
substitution, through the H200 ban and a 50 percent domestic equipment
requirement with exemptions for advanced processes. Labs and factories prefer
high-end Nvidia and ASML equipment because domestic alternatives remain work in
progress.
[Sources: Nvidia's confirmation that it will not ship H200 to China; Chinese
regulatory guidance on domestic equipment requirements and advanced-process
exemptions; industry reporting on fab preferences.]

16. IS THIS REALLY "CHIP WAR 2.0"?

The label is useful but imperfect. The parallel with the 1980s U.S.-Japan chip war
is real: a rising challenger, an incumbent that retaliates through supply-chain
chokepoints, and a long attrition. Fred Warshofsky's 1991 book, The Chip War: The
Battle for the World of Tomorrow, was written from the front lines of that
struggle, and Chris Miller's 2022 book, Chip War, carries the story through to
the U.S.-China contest. The shared title across thirty years suggests that the
semiconductor war is not a single event but a recurring pattern.
[Sources: Fred Warshofsky, The Chip War: The Battle for the World of Tomorrow
(1991; Japanese translation チップウォー：日米半導体素子戦争, Keizaikai, 1991);
Chris Miller, Chip War (Scribner, 2022).]

But the differences matter more. China is not Japan in 1985. It is not a security
dependent, it has its own military and currency, and it can retaliate through
rare earths, gallium, germanium, and mature-process overcapacity. The United
States does not control the chokepoint alone; EUV and high-end DUV sit with ASML
in the Netherlands and with suppliers such as Zeiss and Cymer, the Dutch
government is resisting, and ASML's CEO has publicly opposed the MATCH Act. China
has a large domestic market, so even if export controls bite, domestic demand can
sustain a lower-tier industry. And the Plaza Accord lever does not exist: the
United States cannot force China to appreciate its currency or sign a
semiconductor agreement.
[Sources: historical accounts of the 1985 Plaza Accord and the 1986 and 1991
U.S.-Japan Semiconductor Agreements; Dutch government statements; ASML CEO
Christophe Fouquet's public remarks on the MATCH Act.]

The likely outcome is therefore not that China's semiconductor industry collapses
but that it bifurcates: a domestic, lower-tier industry that survives and
iterates slowly, while the frontier remains out of reach until domestic EUV and
HBM mature. That is the real Chip War 2.0 story, not a Plaza Accord moment but a
long, grinding decoupling, with lithography, HBM, and maintenance determining how
long China's bridge holds.

================================================================================
END
================================================================================
