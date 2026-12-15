<!-- weekly digest · 2026-12-15T04:35:38.726Z -->

*AEO radar · Weekly digest · week of December 14, 2026*

Eight updates this week: how AI search tools find and cite pages, how fast search results change, and small changes to OpenAI's and the IETF's documents.

———

*🟡 Cloudflare writes on making sites easier to find*
_Cloudflare Blog (AI) · December 8, 2026_

*Synopsis*
A Cloudflare blog post about helping sites on its network get discovered by AI search tools. Only the post's tags came through, not its text.
· The post is tagged AI, AI Search, Bots, Crawlers and Discovery.
· The title says the goal is making sites that use Cloudflare easier to find.
· The specific changes or features were not in the material I had. Read the post for them.

*What the terms mean*
Cloudflare — a company that sits between many websites and their visitors, handling speed and security
AI search — tools like ChatGPT search or Perplexity that answer questions by fetching web pages
Crawlers — programs that visit your pages automatically to read them
Bots — automated visitors, as opposed to people

*Why it matters for your content*
Where your site is hosted can affect whether AI tools can reach your pages. If they can't reach them, they can't cite them. Cloudflare serves a large share of the web, so its choices can affect many sites at once.

*Example*
Your product guides sit behind Cloudflare. If a setting there blocks AI crawlers, a buyer asking "best CRM for a 20-person agency" never sees your guide cited. The same page would be easy to find if that setting were open.

*Do this*
Ask your web team whether the site uses Cloudflare. If it does, open the post and check which settings affect AI crawlers.

https://blog.cloudflare.com/ai-discovery/

———

*🟡 Fast-moving topics change search results daily*
_arXiv — AI search & citation research · December 14, 2026_

*Synopsis*
A research paper tracking search results for 20 fast-changing topics and 10 steady ones, checked at three points in time.
· After one day, an average of 47.5% of results on fast-changing topics had been replaced.
· Only 27% of results pages for fast-changing topics had an AI Overview, against 73% for steady topics.
· Human judges changed their view of a page's relevance at least once for 60% of assessed items.
· Three AI models used as judges did not reproduce those changes, even when the pages themselves changed.

*What the terms mean*
Dynamic topics — subjects where the right answer keeps changing, like news or prices
Stable topics — subjects where the answer rarely changes
Search results page — the list of results a search engine shows for a query
AI Overview — the AI-written answer Google puts above the blue links
Relevance assessment — a person or tool scoring how well a result answers a query
LLM — large language model, the kind of AI behind ChatGPT and Gemini

*Why it matters for your content*
On fast-moving topics, your ranking can be gone in a day. Google also shows fewer AI Overviews there, so classic results matter more on those topics. Any tool that uses AI to judge your content's quality may miss that instability.

*Example*
A page called "Best running shoes this month" competes on a fast-changing query. Half the results it sits among may be different tomorrow. A page called "How to choose running shoes" sits on a steadier query and is more likely to have an AI Overview above it.

*Do this*
Split your tracked queries into fast-changing and steady ones, and check the fast-changing ones daily, not monthly.

https://arxiv.org/abs/2612.18447

———

*🟡 New test scores quality of AI-cited sources*
_arXiv — AI search & citation research · December 14, 2026_

*Synopsis*
A research paper introducing SourceBench, a way to grade how good the web pages AI tools cite actually are.
· It covers 100 real queries: informational, factual, argumentative, social and shopping.
· It scores each source on eight measures, including relevance, factual accuracy, objectivity, freshness, authority and clarity.
· It tested eight LLMs, Google Search and three AI search tools, across 3,996 cited sources.
· The authors say they found four key insights. The material I had doesn't say what they are.

*What the terms mean*
Benchmark — a standard test used to compare tools fairly
Cited sources — the pages an AI answer links to as its evidence
Authority/accountability — signs that a real, identifiable expert or organisation stands behind the page

*Why it matters for your content*
Until now, AI answers were mostly judged on whether they were correct. This work judges the pages they cite. It names the qualities that count: accuracy, objectivity, freshness, clear authorship. Those are things you control on your own pages.

*Example*
A supplement brand's blog post has no author, no date and no sources. A rival's post names a pharmacist as author, shows an update date and links its studies. Under these eight measures, the rival's page looks like the stronger source.

*Do this*
Audit your top ten pages for a named author, a visible update date and linked sources, and fix the gaps.

https://arxiv.org/abs/2602.16942

———

*⚪ OpenAI adds a cap on web-search calls*
_OpenAI — Web search & citation behaviour · December 11, 2026_

*Synopsis*
OpenAI edited its web search documentation with no announcement.
· Developers can now set `max_tool_calls` to limit how many tool calls one response makes.
· All built-in tools share that limit. With a limit of 4, one file search leaves at most three web searches.
· The page says to account for both tool calls and token usage when estimating web search costs.

*What the terms mean*
Responses API — OpenAI's interface for developers to build apps on its models
Tool call — one action the AI takes during an answer, such as running a web search
Token — a small chunk of text that AI usage is counted and billed by

*Why it matters for your content*
This is a developer setting, not a ranking change. It does show that AI answers can be capped to a few searches. With fewer searches, fewer pages get seen, so being the obvious result for a query matters more.

*Example*
An app built on this API caps itself at three searches per answer. It checks your category's top results and stops. If your page isn't among them, it is never read.

*Do this*
Nothing to do yet — just know it's coming.

https://platform.openai.com/docs/guides/tools-web-search

———

*⚪ OpenAI names a new model for web search*
_OpenAI — Web search & citation behaviour · December 12, 2026_

*Synopsis*
OpenAI edited the same page again, with no announcement, to recommend a model and a path.
· For questions needing several sources, it recommends a reasoning model, gpt-6.3-astra.
· New web search builds should use the Responses API with `web_search` and gpt-6.3-astra.
· Existing Chat Completions setups should use gpt-5-search-api, and only to preserve that integration.
· For long research reports it suggests gpt-6.3-astra with high or xhigh reasoning, run in background mode.

*What the terms mean*
Reasoning model — an AI model that works through a problem in steps before answering
Chat Completions — OpenAI's older developer interface
Background mode — running a long task in the background, since reports can take several minutes

*Why it matters for your content*
OpenAI points developers to a model built for multi-source answers and long research runs. Those answers pull from many pages and cite more of them. The content that gets used is the content that holds up when compared against other sources.

*Example*
An analyst's tool asks for a report on "payroll software for Indian startups". It reads many sources over several minutes. A page with clear pricing and a feature comparison is easier to pull from than a sales page with vague claims.

*Do this*
Nothing to do yet — just know it's coming.

https://platform.openai.com/docs/guides/tools-web-search

———

*⚪ OpenAI adds web search code examples*
_OpenAI — Web search & citation behaviour · December 15, 2026_

*Synopsis*
A third unannounced edit to the same page, mostly code samples.
· It adds web search examples in TypeScript, Python, Go, Java, C#, Ruby and curl.
· The examples use gpt-6.3-astra with the `web_search` tool.
· A separate Chat Completions example uses gpt-5-search-api with `web_search_options`.

*Why it matters for your content*
Nothing here changes how pages are chosen or cited. It shows that web search is now a standard, documented feature that developers can switch on easily. More apps will be searching the web on behalf of your buyers.

*Example*
A small team adds three lines of code to its shopping assistant. The assistant now looks up "waterproof hiking boots under ₹8,000" live, and cites whichever pages it finds.

*Do this*
Nothing to do yet — just know it's coming.

https://platform.openai.com/docs/guides/tools-web-search

———

*⚪ IETF updates its AI-preferences draft*
_IETF — AI Preferences working group · December 14, 2026_

*Synopsis*
The IETF working group page now lists a new version of its vocabulary draft.
· Draft 09 of "A Vocabulary For Expressing AI Usage Preferences" replaces draft 08.
· Draft 09 is dated December 14, 2026 and runs 16 pages. Draft 08 was dated September 13, 2026 and ran 15 pages.
· It is still listed as a proposed standard, not a finished one.

*What the terms mean*
IETF — the body that sets technical standards for the internet
Working group — a team inside the IETF drafting one standard
Vocabulary — a shared set of terms for saying how AI may use your content

*Why it matters for your content*
This is the early work on a common way for publishers to say whether AI may use their content, and for what. If it becomes a standard, it could change what you can control. The changes between drafts weren't in the material I had.

*Example*
Today you might block one AI crawler in your site's settings. A shared vocabulary could let you say "use my pages for answers, not for model training" in one standard way.

*Do this*
Nothing to do yet — just know it's coming.

https://datatracker.ietf.org/wg/aipref/documents/

———

*⚪ AI over-cites; people want fewer citations*
_arXiv — AI search & citation research · December 11, 2026_

*Synopsis*
A research paper comparing which sentences AI models flag as needing a citation with what human annotators say.
· Humans rarely want citations in casual chat answers, but models often mark them as needing one.
· Subjective language and AI self-disclosure sentences show the same pattern: models add more citations than humans want.
· Agreement between models and humans varies a lot by topic and sentence type.
· Two training methods based on human votes improved how models pick sentences to cite. The dataset and code are public.

*What the terms mean*
Cite-worthy — a statement a reader would expect a source for
Annotators — people hired to label data
SFT — supervised fine-tuning, training a model on examples labelled by people
AI self-disclosure — sentences where the AI talks about itself

*Why it matters for your content*
Today's AI tools attach sources in ways people don't fully agree with. Future versions are being trained to cite closer to human judgment. Sentences that state checkable facts are the likeliest to earn a citation.

*Example*
Your page says "Our tool is the best on the market" and also "Setup takes under 10 minutes in a 2025 test of 40 teams." The second line is checkable, so it is the one more likely to be cited.

*Do this*
Rewrite one opinion line on each key page as a specific, checkable fact with a named source.

https://arxiv.org/abs/2602.05205
