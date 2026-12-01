<!-- weekly digest · 2026-12-01T05:43:22.693Z -->

*AEO radar · Weekly digest · week of November 30, 2026*

Eight updates this week: a Cloudflare launch we know little about, three studies on how AI answers get measured, cited and crawled, and four background items on standards and agent research.

———

*🟡 Cloudflare launches "Search for Agents"*
_Cloudflare Blog (AI) · November 25, 2026_

*Synopsis*
A Cloudflare blog post titled "Introducing Search for Agents", tagged Agents, AI and AI Search.
· The text we received is the page's tag menu, not the article body.
· The title suggests search built for AI agents. The material doesn't say how it works, who it's for or when.

*What the terms mean*
AI agents — AI programs that search, browse and act for a person instead of the person doing it
AI Search — Cloudflare's tag for its AI-and-search posts

*Why it matters for your content*
If AI agents become a common way people find things, they become another reader of your site. Whether that changes discovery for you depends on details we don't have yet.

*Example*
Suppose a shopper tells an agent, "Find me a waterproof hiking jacket under ₹8,000." The agent visits sites itself and reads your product pages. Your pages need to be readable by software as well as by people.

*Do this*
Open the link and read what the post launches before forming a view.

https://blog.cloudflare.com/search-for-agents/

———

*🟡 Same question, different AI answer: lists keep shifting*
_arXiv — AI search & citation research · November 24, 2026_

*Synopsis*
A research paper measuring how stable the brand and source lists are in generative engine answers, across 60,000 responses.
· Asking the same question twice names a different first item 32% of the time.
· Even when two answers list the same items, they often disagree on which comes first.
· A clear leader shows up after seven or eight runs. A close leader shows up only about half the time.
· After 25 runs, a close leader is identified only 60% of the time.
· Engines differ from each other more than one engine differs from itself. Open-ended questions vary more than ones with a fixed answer.

*What the terms mean*
Generative engines — AI tools that write answers instead of listing links, such as ChatGPT or Gemini
Run — one asking of the same question
Close leader — a top item that is only slightly ahead of the next one
Open-ended prompts — questions with no single correct answer, like "best CRM for startups"

*Why it matters for your content*
One check of "do we show up in AI answers?" can mislead you. Your brand might be first today and third tomorrow with nothing changed. Reports built on a single run can send your team chasing noise.

*Example*
Before: your team checks "best project tools for agencies" once, sees you in first place and reports a win. After: they run it 10 times on each engine and report how often you appear and how often you come first. That shows, for example, that you appear in most answers but lead in only some.

*Do this*
Ask whoever tracks your AI visibility to run each question many times per engine and report how often you appear and how often you come first.

https://arxiv.org/abs/2611.30819

———

*🟡 A tool that diagnoses why AI won't cite pages*
_arXiv — AI search & citation research · November 25, 2026_

*Synopsis*
A research paper proposing AgentGEO, a system that works out why a page isn't cited by AI and applies a targeted fix.
· It beat generic rewriting by 15-40% (relative) in citation rates across engines and citation methods.
· It changed only 5% of content. The baseline methods changed 25%.
· Generic optimization can hurt long-tail content, meaning niche pages with few searches.
· Some documents have problems that rewriting alone cannot fix.

*What the terms mean*
GEO (generative engine optimization) — shaping content so AI answer tools use and cite it
Citation — an AI answer naming and linking your page as a source
Citation failure — a page that is relevant but still doesn't get cited
Long-tail content — niche pages that serve narrow, specific questions

*Why it matters for your content*
Citations are what send readers back to you. This paper says uniform rewrites ("add statistics everywhere") are the wrong tool. Finding why a page isn't cited, and fixing that one thing, works better. Rewriting everything can also hurt your niche pages.

*Example*
Before: you rewrite all 200 help articles in one style, hoping for more citations. After: you check why "How to cancel a subscription" is never cited. Maybe the answer sits below a long preamble. You move it to the top and leave the other 199 pages alone.

*Do this*
Pick your five most important uncited pages and diagnose each one separately before rewriting anything.

https://arxiv.org/abs/2603.09296

———

*🟡 Few startups block AI search crawlers*
_arXiv — AI search & citation research · November 30, 2026_

*Synopsis*
A study of the robots.txt files of 600 Y Combinator-backed startup websites, read on October 7, 2026.
· Of 569 readable sites, 102 (17.9%) name at least one AI crawler. 467 (82.1%) name none.
· Only 3 sites (0.5%) block an AI search crawler. All three fall in the study's "ambiguous" rule category.
· 18 sites (3.2%) block at least one AI training crawler, and in 15 of them the file names the crawler.
· No site blocks an AI search crawler while leaving every training crawler open.

*What the terms mean*
AEO (answer engine optimization) — making content easy for AI answer tools to find and use
robots.txt — a public file where a website tells crawlers what they may read
AI crawler — a bot that reads web pages for an AI product
AI search crawler — a bot that fetches pages so an AI can answer questions, such as OAI-SearchBot
AI training crawler — a bot that collects pages to train AI models, such as GPTBot

*Why it matters for your content*
Vendors now publish separate crawler names for search and for training. You can allow one and block the other. Blocking an AI search crawler can make you invisible in AI answers. Very few startups do it.

*Example*
Before: a blanket rule blocks every bot except Google, so your pricing page never appears in ChatGPT's search answers. After: you allow the search crawler and block only the training one. You stay discoverable without handing your pages over for training.

*Do this*
Open yourdomain.com/robots.txt and check that no AI search crawler is blocked by accident.

https://arxiv.org/abs/2611.36714

———

*⚪ IETF AI preferences page quietly edited*
_IETF — AI Preferences working group · December 1, 2026_

*Synopsis*
The IETF changed its document list for the AI Preferences working group without announcing it.
· The list covers early drafts on training-preference signals, compliance records, verifiable credentials, and attribution and rights marks.
· The edit log is jumbled. The same drafts appear as both added and removed, so we can't say what changed.
· The newest draft listed is dated November 16, 2026. It is a machine-readable training preference signal.

*What the terms mean*
IETF — the body that writes the internet's technical standards
Working group — a team inside the IETF that drafts one standard
I-D (Internet-Draft) — an early proposal, not yet a standard

*Why it matters for your content*
This group is working on a standard way for sites to say how AI may use their content. Today that's mostly robots.txt. These are early drafts, so nothing changes for you yet.

*Example*
Imagine a future where a news site tags articles "fine for AI search, not for training" in a standard format that every AI vendor reads. That is the kind of thing these drafts are exploring. None of it is in force today.

*Do this*
Nothing to do yet — just know it's coming.

https://datatracker.ietf.org/wg/aipref/documents/

———

*⚪ Linked page networks may sway AI shopping agents*
_arXiv — AI search & citation research · November 24, 2026_

*Synopsis*
A research paper arguing that optimizing single pages misses how AI agents browse. It proposes optimizing a connected set of pages.
· AI agents run searches, open pages, follow links and combine evidence over several steps.
· The method, TRACE, builds an entry page plus supporting pages with shared terms, internal links and consistent product details.
· It beat single-page methods at getting a product recommended. It also got more first visits and more internal-link browsing.
· Tests used a fictional product in a controlled setup, on a benchmark called OPR-Bench.

*What the terms mean*
Agentic web search — AI that searches in several steps, like a researcher, instead of answering from one look
EcoGEO — GEO that treats the whole network of connected pages as the thing to optimize
Internal links — links between pages on the same site

*Why it matters for your content*
AI agents may judge you by how well your pages back each other up, not by one page. If your product page, FAQ and comparison page say different things, an agent can lose confidence. Consistency across pages is a visibility factor.

*Example*
Before: your product page says "12-hour battery". Your FAQ says "10 hours". Your comparison page doesn't link to either. After: all three say the same thing, and the comparison page links to the product page and the FAQ.

*Do this*
Audit three product pages for conflicting specs or naming across your site, then fix the mismatches and add links between them.

https://arxiv.org/abs/2605.12887

———

*⚪ Simulation: sites compete to get picked by agents*
_arXiv — AI search & citation research · November 26, 2026_

*Synopsis*
A research paper simulating a future where AI agents choose which content providers to ask, based on short profiles, before seeing any documents.
· In this setup, the profile a provider submits becomes the thing it optimizes.
· When providers compete this way in the simulation, the quality of site selection falls and settles at a harmful stable point.
· The authors propose DEC (Delivery-Evidence Credit), a platform-side rule that uses recorded delivery results to reallocate later opportunities.
· DEC raised selection quality by 2.01 points while keeping most of providers' exposure gains.

*What the terms mean*
Agentic Web — a possible future where AI agents find and use services on our behalf
Content agent — an AI that represents a website or publisher and offers its documents
Profile — the short self-description a content agent submits so others can choose it
Simulation — a computer model of the situation, not real-world data

*Why it matters for your content*
In this model, you get picked by how you describe yourself, before anyone reads your pages. That may become a new discovery step. The paper shows it as a simulation, not something that exists today.

*Example*
Imagine an agent choosing between two travel sites to ask about "family hotels in Goa". It reads only a one-line profile of each. The site whose profile clearly says "family-friendly hotels, Goa, verified reviews" gets asked. The one with a vague "great travel deals" doesn't.

*Do this*
Nothing to do yet — just know it's coming.

https://arxiv.org/abs/2611.33627

———

*⚪ AI citation numbers rarely compare across tools*
_arXiv — AI search & citation research · November 30, 2026_

*Synopsis*
A research paper on what AI visibility numbers measure, such as citation rate or a brand's visibility score, and when two of them can be compared.
· Each number averages one underlying quantity: the chance a source is shown for a query, on a given occasion and draw.
· Two numbers are rarely comparable, because they average over different queries, occasions, draws and capture paths.
· Telling real change from random noise needs at least two draws of each query per occasion.
· Intervals built by resampling only queries leave out variance between occasions, so they understate uncertainty.
· Query expansion into sub-queries is one of five averaging layers that no outside observer can see.

*What the terms mean*
AI Overviews — the AI-written answer Google puts above the blue links
Perplexity — an AI answer engine that cites its sources
Citation rate — how often AI answers cite a given source
Draw — one run of one query
Capture path — the way the answer was collected, such as the app, the API or a scraper
Sub-queries / query fan-out — the related searches an engine secretly runs behind your one question

*Why it matters for your content*
Your dashboard's "AI visibility score" is an average, and a competitor's tool may average differently. A rise from 20% to 25% may be noise. The paper warns against reading these numbers at face value.

*Example*
Before: Tool A says you're cited in 30% of answers and Tool B says 18%, so you assume one is wrong. After: you learn Tool A asked 50 queries once each in ChatGPT, and Tool B asked 200 queries twice in Perplexity. Different setups, so the numbers can't be compared.

*Do this*
Ask your vendor how many times each query is run per check and what is averaged. Run each at least twice.

https://arxiv.org/abs/2611.36697
