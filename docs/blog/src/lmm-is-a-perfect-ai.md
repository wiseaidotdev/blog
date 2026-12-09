Hey everyone 👋,

Yesterday I got an invitation to join your organization, and I want to start by saying thank you. I appreciate the invitation, and I thought this would be a good moment to introduce and explain what I have been building with LMM, short for Large Mathematical Model, why I started it, and what I believe makes the architecture worth paying attention to. I have spent several posts criticizing the assumptions behind large language models, but criticism is easy compared with building an alternative, and I do not want this blog to become a collection of complaints without something concrete behind them. So today I want to show you the idea, the architecture, and the parts that are already implemented, while being honest about the parts that still need work.

The title of this post is **"LMM Is A Perfect AI,"** and I know that is a very bold title. I am using "perfect" as a statement of direction and design philosophy, not as a claim that the current repository has solved intelligence, consciousness, or every problem in artificial intelligence. No honest engineer should claim that a young, evolving project has achieved something that has not been demonstrated through independent testing. What I do believe is that LMM starts from a much healthier set of assumptions: knowledge should be accessible rather than permanently absorbed into a giant set of weights, mathematical structure should be used wherever it can describe the world, and the reasoning process should be visible enough that another person can inspect it.

## AI From Hell.

![Bigger model, bigger GPU bill.](assets/images/meme-58.jpeg)

I started thinking seriously about this direction after coming across the ARC-AGI-3 competition in March. My first instinct was the same one most engineers have: build a capable system on top of the strongest language model available, add tools, add memory, add planning, and keep improving the harness until it can solve harder tasks. But the more I thought about it, the less satisfied I became with that plan, because it would still inherit many of the assumptions I had been questioning in my earlier posts. I wanted to see whether I could approach the problem from another direction instead of building another layer around the same foundation.

That is how LMM began to take shape: not as a larger language model, and not as another training pipeline, but as a framework that puts symbolic mathematics, retrieval, and explicit reasoning closer to the centre of the system. The central idea is simple enough to explain to a beginner: instead of trying to store a huge portion of human knowledge inside model parameters, let the system retrieve relevant knowledge when it needs it, and use mathematical structures to reason about the parts of the world that can be expressed mathematically. That changes the engineering problem from "How do we train a bigger model to remember more?" to "How do we represent a problem, find the evidence, and compute what follows from it?"

I call the project "born from hell" because the motivation came from being frustrated with the direction of the industry, not because I believe the implementation is already flawless. I want AI systems that can run without requiring a fleet of expensive GPUs or a proprietary model API for every basic operation, and I want their outputs to be traceable to data, rules, equations, or retrieved sources. That is an engineering goal, not a miracle, and the repository is still evolving toward it. The important point is that we do not have to accept the current dominant architecture as the only possible way to build useful AI.

## The Ethical Dimension.

![Respect sources, retrieve what is relevant.](assets/images/meme-59.jpeg)

One of the reasons I wanted a different architecture is the ethical problem surrounding how large models acquire their capabilities. Modern models are trained on enormous collections of text, code, images, and other material, and the provenance, permissions, and compensation associated with that material are not always transparent to the people who created it. Writers, artists, researchers, photographers, and software developers have raised serious questions about whether their work was collected and used in ways they agreed to. These questions are not imaginary, and the U.S. Copyright Office has been examining the copyright questions raised by generative AI training in a multi-part report, with its Part 3 training analysis released as a pre-publication version in May 2025 [(24)](#ref-24).

I want to be precise here, because precision matters more than outrage. It would be inaccurate to say that every model-training run is automatically illegal or that every use of publicly accessible material is necessarily a copyright violation; the legal analysis depends on the facts, the jurisdiction, the material, and the applicable exceptions. But it is equally unreasonable to pretend that the questions of consent, licensing, attribution, and compensation do not matter just because collecting data at scale is technically possible. Bender and colleagues warned in their 2021 paper about the risks of indiscriminate web-scale data practices, including the environmental and financial costs and the harms that can follow from poorly curated data [(25)](#ref-25).

LMM explores a different relationship with knowledge. In its retrieval-oriented path, information can be brought into the system as needed rather than requiring the entire body of that information to be baked into a pre-trained language model. This does not magically solve copyright or ethics, because retrieved pages still belong to their authors and websites still have access rules, licenses, and expectations that must be respected. But it creates a more visible boundary between the source and the system that uses it, and that boundary gives us a better place to build attribution, source tracking, permission checks, and fair-use policies. I would rather build those responsibilities into the design than treat them as problems to discuss after a model has already absorbed everything.

## The Internet as External Memory.

![Forget to check whether the sources agree.](assets/images/meme-60.jpeg)

I often explain this idea by comparing it with how people use the internet. When I need information about an unfamiliar topic, I do not first try to absorb the entire internet into my brain; I search, open a few relevant pages, compare what they say, and keep the useful information in context while I solve the problem. The web acts like an external knowledge resource, and my own reasoning process decides which pieces are relevant. LMM is designed to move in that direction: retrieve relevant material when a question arrives, keep the source material available for inspection, and reason over the retrieved content instead of relying exclusively on what was embedded during a training run.

There is an important detail I need to correct from the early description, because I do not want the analogy to become a false technical claim. The current code does **not** visit every website on the internet for every question, and it does not guarantee that every publisher receives a visit. Its documented search path uses specific search services and fallbacks, including DuckDuckGo Instant Answer and Lite search; other platform-specific paths and cached results affect what is fetched [(26)](#ref-26). Search engines themselves generally crawl pages on a schedule, build indexes, and return results from those indexes, rather than opening every website live whenever a person submits a query; Google's own documentation describes that crawling-and-indexing process [(27)](#ref-27).

So the defensible claim is narrower, but still meaningful. LMM can be configured to retrieve current or task-relevant information at request time, and it can keep information outside the model's permanent parameters instead of treating a training corpus as the only source of knowledge. That can help keep knowledge refreshable and make it easier to trace an answer back to material that can be reviewed. It does not by itself guarantee that the web becomes healthier, that every source is credited, or that creators are compensated, but it gives us an architectural path where those goals can be addressed directly rather than being hidden inside model training.

## LLMs Are Sophisticated Compilers With Undefined Behaviour.

![Fluent output is not the same as verified understanding.](assets/images/meme-61.jpeg)

I want to return to the compiler analogy from my earlier writing, because it offers a beginner-friendly way to understand what a language model does. A compiler transforms one representation into another by applying a defined sequence of operations; a large language model also transforms an input sequence into an output sequence, but it does so by computing token probabilities from learned parameters and sampling or selecting the next token. The analogy is not exact, because language models are probabilistic learned systems with context-sensitive behavior, not ordinary deterministic compilers. But it helps highlight a central point: fluent output is not, by itself, proof that the system has checked the output against the world.

A language model can produce a convincing answer even when the relevant fact is absent from its context or when the information it learned is outdated or contradictory. Retrieval-augmented generation was developed partly to address this limitation by connecting pre-trained language models to external non-parametric memory, and the foundational NeurIPS 2020 paper by Lewis and colleagues explicitly discusses updating world knowledge and providing provenance as important challenges [(30)](#ref-30). This is worth acknowledging, because I am not claiming that LMM invented retrieval or that every LLM system is incapable of using external tools. The difference I care about is architectural emphasis: LMM attempts to make retrieval, structured representation, mathematical computation, and explicit rules central to the system rather than optional attachments around a text generator.

Equations also give us a different way to represent knowledge when the problem has a mathematical structure. Work by Schmidt and Lipson showed that symbolic expressions representing natural laws can be discovered from experimental data, while Brunton, Proctor, and Kutz demonstrated sparse identification of governing equations for nonlinear dynamical systems [(28)](#ref-28) [(29)](#ref-29). Those papers do not prove that every scientific problem can be reduced to a short equation, and LMM's symbolic-regression implementation does not automatically discover the correct law from arbitrary data. They do establish that equation discovery is a serious research direction, and LMM is an attempt to make that style of representation part of a broader AI framework.

## The Nuclear Power Problem.

![The data centre is asking for another power plant.](assets/images/meme-62.jpeg)

The connection between AI and energy is an engineering reality, not a metaphor. Data centres require electricity for computation, cooling, networking, and supporting infrastructure, and the demand associated with AI is growing alongside other digital services. The International Energy Agency reported in April 2026 that data-centre electricity demand rose by 17% in 2025, while AI-focused data centres grew faster, and it also noted that power use per AI task is becoming more efficient even as overall use expands [(32)](#ref-32). That distinction matters, because the problem is not simply that every individual AI operation is becoming less efficient; it is that the number and intensity of operations are increasing rapidly.

One frequently discussed example deserves a careful description. On September 20, 2024, Constellation announced a 20-year power-purchase agreement with Microsoft connected to restarting Three Mile Island Unit 1 under the name Crane Clean Energy Center; the company said the project would add approximately 835 megawatts of carbon-free power to the grid, and that the unit was expected to return in 2028, subject to regulatory approvals [(33)](#ref-33). Microsoft said it would purchase energy from the renewed plant as part of its effort to match the power used by its data centres in the PJM region with carbon-free energy. That is a significant example of AI-era demand influencing energy investment, but it would be inaccurate to say that the plant's entire output is exclusively for AI workloads or that nuclear is the only energy source being pursued.

This is one reason I care about building useful systems that do not automatically require the same scale of GPU infrastructure as frontier-model training. The LMM repository presents its core symbolic and mathematical framework as CPU-capable and independent of a proprietary model API, which can lower the barrier to experimentation and avoid the need for a giant pre-training run for those functions [(31)](#ref-31). But I will not pretend that CPU computation is free, that web retrieval uses no energy, or that LMM has already measured a lower lifecycle footprint than competing systems. The honest goal is to make more of the useful work possible with smaller, more transparent computational building blocks, and then measure the energy cost instead of assuming that bigger is automatically better.

## The TRAM Pipeline.

![A pipeline with separate jobs.](assets/images/meme-63.jpeg)

TRAM stands for Text Reasoning and Applied Mathematics, and the repository describes it as the main text-reasoning path used by the `lmm` command-line program. The code divides the work into five stages: **knowledge, thinking, retrieval, assembly, and rewards** [(1)](#ref-1) [(2)](#ref-2). These names describe jobs performed by ordinary program modules. They are not five neural-network layers, and they do not mean every optional feature runs on every request.

The order matters because each stage receives something prepared by the previous one. The knowledge stage creates or fills an index of text chunks and breaks the prompt into smaller tasks. The thinking stage may refine the question and search for more information. Retrieval chooses the passages that best match the task, assembly builds the answer from those passages and any available rule-based result, and the reward stage records a score for the response [(2)](#ref-2). The stages are separate enough that a developer can inspect them, change their settings, and test where a weak answer entered the process.

There are two ways to call the pipeline in the repository: through the CLI handler and through the reusable `TramPipeline` API. They share the same main stages, but their control flow is not identical: the five-stage list describes the CLI path, which records an episode reward after assembly, while the library API accepts a prior `last_reward` setting and returns a `TramResult` [(2)](#ref-2) [(3)](#ref-3). The Adaptive Thought Engine is optional, deep web retrieval is optional, and the multi-pass loop runs only when requested with a loop count greater than one. I will point out those switches rather than pretending that every run follows every branch.

The design goal is to avoid depending on a hosted language-model API for the TRAM path described here. The implementation uses Rust code, a local text index, search clients, rule matching, and response templates. That is a statement about this pipeline; it does not mean the system has no inputs, no stored information, or no configuration. TRAM still needs source material to answer factual questions, and its web features need network access when they are enabled.

## Stage 1: Knowledge.

![Fetch and index material for this question.](assets/images/meme-64.png)

The first stage is called **knowledge**. Its job is to prepare material that later stages can search. In the CLI path, TRAM can load a local knowledge-base file or a directory supplied by the user, then run a web prefetch for the prompt and add usable text to a `KnowledgeIndex` [(4)](#ref-4). The knowledge-source API also supports raw text and URLs, although which source types are available depends on the enabled features and the way the pipeline is called [(5)](#ref-5).

This index is a working collection of text chunks, not a set of permanent neural weights. Each chunk keeps its text and a source label so that later code can distinguish material that came from a local file, a web result, a deep scrape, a saved skill, or the thinking loop. The index is held in memory while the request is being processed. A local knowledge base can be supplied again on later runs, and the skill registry and learning engine use disk storage for their own records [(4)](#ref-4) [(5)](#ref-5).

The stage also classifies the prompt and asks the `TaskDecomposer` to turn it into smaller tasks. A request asking for advantages can lead to searches for benefits and pros and cons, while a comparison or definition can trigger a different query pattern; the number of subtasks has a configurable cap [(6)](#ref-6). The same stage checks a local skill registry for saved topic material and adds a matching entry to the knowledge index. When the stored reward history is low, the decomposer can add an `AcquireSkill` task, search for more material, select matching chunks, and save them as a topic skill for a later run [(4)](#ref-4) [(6)](#ref-6). This is persistent text memory and query preparation, not a new round of neural-model training.

The web path has clear limits. The search client tries DuckDuckGo's Instant Answer API first and, on native builds, can fall back to DuckDuckGo Lite title-and-snippet results; Lite search is skipped in WebAssembly builds because of browser cross-origin restrictions [(7)](#ref-7) [(9)](#ref-9). I think of this as a person using a search engine: ask a focused question, open a few pages, and bring useful notes back to the task. TRAM follows a similar pattern, but it only sees the results returned by its configured search services; it does not visit every website on the internet for every question. Duplicate queries are cached during the run, and the client can return an empty result when web access is disabled or unavailable [(7)](#ref-7).

The deeper web path is a separate option. On native builds, deep mode collects candidate page URLs from DuckDuckGo Lite and related Instant Answer results, skips URLs it has already visited, fetches selected pages, and adds extracted text to the index [(8)](#ref-8). The browser-target build follows a different route because browser cross-origin rules limit ordinary page scraping; its documented deep-corpus path uses the Wikipedia REST API instead [(9)](#ref-9). A reader should not confuse that browser path with unrestricted crawling of the public web.

## Stage 2: Thinking.

![Search again when needed.](assets/images/meme-65.jpeg)

After the knowledge stage, TRAM enters **thinking**. The code uses a `SearchOracle`, which turns a query into a text observation by asking DuckDuckGo's Instant Answer API; on native builds, it tries Lite search when the first service has no usable material. WebAssembly builds skip Lite search and use the browser-compatible route described in the fetch module [(7)](#ref-7) [(9)](#ref-9). The oracle keeps an in-process cache so the same query does not need to make the same network request twice during the run. This gives the next part of the pipeline a way to collect more text in response to the goal it is trying to answer.

The CLI thinking stage always runs the `ThinkLoop` in its standard path. The Adaptive Thought Engine, usually shortened to ATE, is an optional pre-pass activated by the `--think` option; it classifies the prompt, breaks it into a sequence of typed thought steps, consults the search oracle, and can pass a refined goal query and a factual-insight text chunk to the rest of the pipeline [(10)](#ref-10) [(11)](#ref-11). The reusable library API has a `no_web` configuration, and in that mode it skips its web-backed ATE and ThinkLoop work. That difference is why it is better to describe these as configurable stages than as a fixed script that always behaves identically [(3)](#ref-3).

The `ThinkLoop` uses a feedback-control idea. It compares the words in the current goal with the words in the search observation using Jaccard overlap, with the error calculated as `1 - Jaccard(goal, observation)`, and uses a proportional-integral controller to decide whether to continue asking for information. It can stop when the error falls below its threshold, after a run of stalled empty observations, or when it reaches its iteration limit [(12)](#ref-12). The observations gathered during the loop are placed in a temporary cold-memory store and then added to the knowledge index for retrieval.

I like that the loop makes its stopping rule visible. A developer can inspect the goal, the search result, the overlap measure, and the iteration count instead of being handed a paragraph with no account of how the system got there. But the limit is just as important: word overlap is not a test of truth. A search result can repeat the same terms as the prompt and still be wrong, shallow, or irrelevant; useful information written with different words can score poorly. The loop measures textual progress toward the goal as represented by its code; it does not independently establish that the facts are correct.

## Stage 3: Information Retrieval.

![Remember: a match is not proof.](assets/images/meme-66.jpeg)

The **retrieval** stage takes the prompt, the detected intent, and the knowledge index, then selects the chunks that appear most relevant. The index uses a term-based method: it tokenizes the query, removes common stop words and short tokens, and scores each chunk by the inverse-document-frequency weight of the matching terms [(5)](#ref-5). A word that appears in relatively few chunks can contribute more to the score than a word that appears everywhere in the collection.

This is a recognizable information-retrieval technique. Salton and Buckley's 1988 paper, "Term-weighting Approaches in Automatic Text Retrieval," reviews ways to weight terms in document retrieval and reports the value of suitable term weights for ranking results [(13)](#ref-13). TRAM's code uses IDF-weighted token overlap; it should not be described as a modern embedding search or as a full implementation of every ranking method discussed in that paper. The practical consequence is straightforward: chunks that share useful words with the query tend to rank higher, but the method can miss a good passage that uses different vocabulary.

When a question asks for a comparison or an evaluation, retrieval takes a more specific route. The CLI has paths for analogical prompts and evaluative prompts; the evaluation path can issue queries such as "advantages of," "benefits of," and "pros and cons of," then gather matching chunks for the topic. Other prompts use the general query path and can fall back to an extractive answer from the index [(14)](#ref-14). The goal is to ask for the kinds of passages the question needs rather than treating every prompt as the same search problem.

Deep mode changes retrieval again. TRAM can take paragraphs obtained through the deep-scrape path and run them through filters that remove very short passages, malformed fragments, broken citation text, bot pages, code or table debris, and other patterns the implementation treats as poor prose [(14)](#ref-14). It can also remove historical sentences when the question does not ask for history. These filters make the retrieved text cleaner to work with, but they are pattern checks; they do not confirm that a remaining sentence is true.

One detail matters for understanding the answer itself: the index's ordinary `answer` method is extractive. It selects highly ranked chunks, joins their text, and asks a text summarizer to choose sentences related to the query [(5)](#ref-5). That means the first answer material is built from sentences already present in the collected sources. It is not the same as asking a general-purpose text generator to invent a fresh explanation from its learned parameters.

TRAM has an expert-inference path that can run during assembly. It begins by reading selected knowledge chunks and trying to turn simple relations in the text into **IF-THEN rules**. The rule extractor looks for subject-verb-object patterns using a limited set of relation words, including "is," "has," "requires," "supports," "uses," "provides," and "describes" [(15)](#ref-15). For example, a sentence such as "Rust uses ownership to manage memory" may be converted into a rule-like relation that the inference engine can inspect.

The next part is backward chaining. Given a goal, the inference engine looks for rules whose conclusions match that goal, then tries to resolve the conditions needed by those rules. It can recurse through further rules until it reaches available facts, reaches its configured depth limit, or cannot find a supporting path [(16)](#ref-16). The engine also records a trace of the steps it took, which gives a developer something concrete to inspect when a conclusion is produced.

Each rule and each combined result can carry a certainty factor. TRAM uses a Prospector-style certainty model in which a value between zero and one represents a degree of subjective certainty; the code combines evidence using its defined certainty-factor formulas [(17)](#ref-17). This is not a calibrated probability that a statement is true, and it is not the same as a Bayesian posterior. The historical paper by Edward H. Shortliffe and Bruce G. Buchanan, published in _Mathematical Biosciences_ in April 1975, describes a model of inexact reasoning in medicine that helped establish this family of certainty-factor methods [(18)](#ref-18).

I want to be particularly careful about what rule inference can prove. The rule extractor uses a small collection of text patterns, so it can miss a relationship that is expressed in another way or create a relation from a sentence whose meaning depends on context. A backward-chaining engine can apply its rules correctly while the extracted rule itself is wrong or incomplete. That is why a trace and a certainty value should be treated as a record of the program's own reasoning path, not as an independent proof that the conclusion matches reality.

The expert path also does not run in every situation in the same way. In the CLI assembly stage, TRAM builds a rule base from the retrieved chunks and calls the inference engine only when the rule base meets the configured minimum. If there is no usable result, the response can fall back to the retrieved knowledge text; deep mode follows a different assembly choice and does not merge the expert prose into the deep result in the same way [(15)](#ref-15). Those conditions matter because they explain why two prompts can pass through the same named pipeline and still produce different kinds of output.

## Stage 4: Assembly.

![Filter, combine, and format the useful parts.](assets/images/meme-67.jpeg)

The **assembly** stage takes the material selected during retrieval and decides how to present it. When expert inference returns a usable result, the `ProseBuilder` can create additional sentences by filling templates with the subject, relation, and object information found in the inference trace and the retrieved knowledge chunks [(19)](#ref-19). The generated paragraph therefore has a visible source in the rule result and the indexed text, rather than coming from an opaque model call.

The assembly code can combine that expert prose with the extractive answer. It runs deduplication to remove sentences that are too similar, applies sentence filters, and then shapes or frames the text for the prompt's detected mode. Depending on the route, it can also reorder sentences, add a suitable opening, or produce an intent-specific response frame [(15)](#ref-15) [(20)](#ref-20). These are presentation operations, and they affect how the answer reads; they do not add independent evidence to the underlying claims.

There is also a stochastic word-substitution option. It can replace selected words with alternatives from a curated word bank, with the substitution rate controlled through configuration [(21)](#ref-21). That can make repeated outputs look less identical, but it should not be mistaken for a reasoning step. A synonym can change the meaning of a technical sentence, so this feature needs careful settings and should be disabled where exact terminology matters.

When deep mode has fetched pages, the final response can include a URL footer listing pages visited by the scraper [(3)](#ref-3) [(9)](#ref-9). That is useful because it gives the reader a route back to the source material. It is not the same as a carefully formatted citation attached to every factual sentence, and a URL list does not tell the reader whether the page supports each claim. Source attribution still deserves a stronger treatment if the output is going to be used in research, reporting, or another setting where each assertion must be checked.

## Stage 5: Rewards and Multi-Pass Loop.

![Did anyone check whether it was true?](assets/images/meme-69.jpeg)

The fifth pipeline stage is **rewards**. After the response is assembled, the CLI computes a score between zero and one. The current scoring function considers whether the answer is long enough, how many prompt keywords appear in the answer, and whether the answer adds content that is not simply copied verbatim from the prompt [(22)](#ref-22). These signals are easy to calculate and can help compare runs according to the criteria the code currently uses.

They are not a fact-checking system. A long answer can be false, and a response can repeat the question's keywords without answering it. A correct answer may use a synonym that the prompt did not contain and therefore receive a lower relevance score. The current reward function has no external reference answer, no human judgement, and no independent source-verification step, so its score must not be presented as a measurement of factual accuracy [(22)](#ref-22).

The reward is passed to the learning engine, which stores episode information and can affect later task decomposition. The skill registry can also keep topic material that the knowledge stage may load again on a later request [(4)](#ref-4) [(22)](#ref-22). In practical terms, TRAM can keep a record of which topic work it has already done and whether its own scoring function rated a previous response well. That is a form of persistent application memory; it is not the same as updating the weights of a pre-trained language model.

TRAM also has an optional multi-pass mode. When the user requests `--loop N` with more than one pass, the loop orchestrator runs the full pipeline again, builds a belief network from the retrieved chunks, propagates prompt-related evidence, calculates the response reward, and keeps the best-scoring pass; it can stop early when the score improvement falls below a configured threshold [(23)](#ref-23). The usual single-pass path does not automatically repeat the whole pipeline this way. The loop's belief value and reward are internal evaluation signals based on the collected material and the program's scoring rules; they do not establish that the best-scoring answer is true.

## What LMM Does Well, and What Still Needs Work

![Maybe retrieval is not verification.](assets/images/meme-70.jpeg)

The part of LMM I find most interesting is the separation of responsibilities. A search query is created in one place, retrieved text is stored with source labels, ranking happens in a specific index, rules are extracted by a dedicated component, and assembly is handled by another module. That structure gives developers places to inspect when an answer goes wrong. It also gives the project a practical way to test one step without pretending that the whole system is a single indivisible intelligence engine.

The limits are just as clear. Search results are controlled by the services TRAM queries, not by a complete live copy of the internet. The knowledge index ranks by term overlap, so it does not understand every paraphrase or relationship between words. The filters remove patterns that look like bad text, not claims that have been proven false. The rule extractor looks for a limited set of sentence patterns, and the reward score checks answer length and prompt-word coverage rather than truth [(5)](#ref-5) [(7)](#ref-7) [(15)](#ref-15) [(22)](#ref-22).

I would like to see LMM tested with fixed question sets, recorded search results, source-level citations, and human-reviewed answer scores. The tests should include questions where the sources disagree, questions where the right answer is absent, and questions that use terms different from the wording in the source material. It should also report when search returns little or nothing, when the rule extractor fails to build a useful rule base, and when the reward function gives a high score to an answer that a reviewer considers wrong. Those tests would tell us far more than a few carefully chosen screenshots.

I do not want to claim that LMM has already beaten every language model. The repository shows an implemented pipeline and a set of mechanisms that can be inspected, but the code alone does not establish broad superiority across question answering, research, coding, or other tasks. That comparison needs published benchmarks and independently repeatable experiments. What I can say today is that LMM offers a different way to organize text-based question answering: it retrieves material, checks it against explicit procedures, and assembles a response through components whose behavior can be examined.

## Conclusion

![The answer has a search trail and a pipeline I can inspect.](assets/images/meme-71.jpeg)

I started working on LMM because I wanted to try a different answer to a question that has bothered me for years: can we build useful AI software without making one pre-trained text model responsible for almost every part of the job? LMM is my attempt to answer that question for text-based research and responses. It gives the system a place to collect information, a method for turning a prompt into searches, a way to rank stored passages, a rule engine for simple deductions, and a final stage that turns the result into readable text.

There is still plenty to do. I want better retrieval evaluation, better handling of conflicting sources, clearer citations, and tests that expose the cases where the pipeline fails. I also want the reward system to measure something closer to source support and answer correctness instead of relying mainly on length and keyword overlap. Those are engineering tasks, and they should be approached with the same honesty as the rest of the project.

I am not asking anyone to accept the title as a scientific conclusion. I am asking you to inspect LMM, run it, look at its intermediate results, and tell me where the design is weak. If the pipeline produces a wrong answer, I want to know which stage led it there; if a search result is poor, I want that to be visible; if a rule was extracted incorrectly, I want the trace to make it possible to find. That is the standard I want this project to meet, and it is the reason I am sharing the work instead of keeping it as an idea in my head.

Till next time 👋!

## References

<span id="ref-1"></span>**1.** Wise AI, **LMM Architecture (`ARCH.md`)**, project architecture documentation. The TRAM portion describes its five-stage CLI flow and optional features. [GitHub source](https://github.com/wiseaidotdev/lmm/blob/main/ARCH.md) · [Raw file](https://raw.githubusercontent.com/wiseaidotdev/lmm/main/ARCH.md)

<span id="ref-2"></span>**2.** Wise AI, **TRAM CLI orchestration (`lmm/src/app/tram.rs`)**, the command-line entry point and stage ordering for knowledge, thinking, retrieval, assembly, and rewards. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram.rs)

<span id="ref-3"></span>**3.** Wise AI, **TRAM programmatic API (`lmm/src/tram/pipeline.rs`)**, reusable `TramPipeline` implementation and configuration-dependent paths, including `no_web`, `think`, and `deep`. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/tram/pipeline.rs) · [Configuration](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/tram/config.rs)

<span id="ref-4"></span>**4.** Wise AI, **TRAM knowledge stage (`lmm/src/app/tram/knowledge.rs`)**, local knowledge-base loading, web prefetch, skill registry, learning-engine loading, prompt classification, and task decomposition. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/knowledge.rs)

<span id="ref-5"></span>**5.** Wise AI, **Knowledge index (`lmm/src/cognition/knowledge.rs`)**, source types, document chunks, IDF-weighted token-overlap retrieval, and extractive answer generation. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/knowledge.rs)

<span id="ref-6"></span>**6.** Wise AI, **Task decomposer (`lmm/src/cognition/task_decomposer.rs`)**, intent-aware subtask construction and the optional acquire-skill subtask. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/task_decomposer.rs)

<span id="ref-7"></span>**7.** Wise AI, **SearchOracle (`lmm/src/cognition/search.rs`)**, DuckDuckGo Instant Answer and Lite search behavior, query cache, and offline behavior. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/search.rs)

<span id="ref-8"></span>**8.** Wise AI, **Deep scraper (`lmm/src/tram/deep_scrape.rs`)**, native-build candidate URL collection, URL filtering, and iterative page scraping. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/tram/deep_scrape.rs)

<span id="ref-9"></span>**9.** Wise AI, **Web fetch (`lmm/src/tram/web_fetch.rs`)**, target-aware retrieval paths for native and WebAssembly builds. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/tram/web_fetch.rs)

<span id="ref-10"></span>**10.** Wise AI, **TRAM thinking stage (`lmm/src/app/tram/thinking.rs`)**, optional Adaptive Thought Engine pass and ThinkLoop invocation in the CLI path. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/thinking.rs)

<span id="ref-11"></span>**11.** Wise AI, **Adaptive Thought Engine and prompt classifier (`lmm/src/cognition/thought.rs`; `lmm/src/cognition/thought/classifier.rs`)**, mode classification, typed thought steps, search queries, and belief updates. [Thought engine](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/thought.rs) · [Classifier](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/thought/classifier.rs)

<span id="ref-12"></span>**12.** Wise AI, **ThinkLoop (`lmm/src/cognition/loop.rs`)**, Jaccard-based goal/observation error, PI-style feedback, stopping conditions, and cold-memory updates. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/cognition/loop.rs)

<span id="ref-13"></span>**13.** Gerard Salton and Christopher Buckley, **"Term-Weighting Approaches in Automatic Text Retrieval,"** _Information Processing & Management_, vol. 24, no. 5, pp. 513-523, 1988. DOI: [10.1016/0306-4573(88)90021-0](<https://doi.org/10.1016/0306-4573(88)90021-0>). [Publisher record](https://www.sciencedirect.com/science/article/pii/0306457388900210)

<span id="ref-14"></span>**14.** Wise AI, **TRAM retrieval stage (`lmm/src/app/tram/retrieval.rs`)**, intent-specific retrieval and deep-paragraph filtering. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/retrieval.rs)

<span id="ref-15"></span>**15.** Wise AI, **TRAM assembly stage (`lmm/src/app/tram/assembly.rs`)**, rule-base construction, expert-inference integration, response assembly, and fallback behavior. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/assembly.rs)

<span id="ref-16"></span>**16.** Wise AI, **Backward-chaining inference (`lmm/src/expert/inference.rs`)**, rule-goal matching, recursive condition resolution, depth limits, and inference traces. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/expert/inference.rs)

<span id="ref-17"></span>**17.** Wise AI, **Rule extraction and certainty factors (`lmm/src/expert/rule.rs`; `lmm/src/expert/uncertainty.rs`)**, subject-verb-object pattern extraction and Prospector-style certainty values. [Rule source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/expert/rule.rs) · [Certainty source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/expert/uncertainty.rs)

<span id="ref-18"></span>**18.** Edward H. Shortliffe and Bruce G. Buchanan, **"A Model of Inexact Reasoning in Medicine,"** _Mathematical Biosciences_, vol. 23, issues 3-4, pp. 351-379, April 1975. DOI: [10.1016/0025-5564(75)90047-4](<https://doi.org/10.1016/0025-5564(75)90047-4>). [Publisher record](https://www.sciencedirect.com/science/article/pii/0025556475900474)

<span id="ref-19"></span>**19.** Wise AI, **ProseBuilder (`lmm/src/generation/prose.rs`)**, template-based sentence construction using inference results and retrieved knowledge chunks. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/prose.rs)

<span id="ref-20"></span>**20.** Wise AI, **TRAM assembly helpers**, including sentence filtering, deduplication, paragraph shaping, coherence ordering, and response framing. [Sentence filter](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/filter.rs) · [Deduplication](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/dedup.rs) · [Paragraph shaper](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/shaper.rs) · [Coherence scorer](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/coherence.rs) · [Phrase mixer](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/generation/phrases_mixer.rs)

<span id="ref-21"></span>**21.** Wise AI, **Stochastic text enhancement (`lmm/src/stochastic.rs`)**, configured word substitution using a curated word list. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/stochastic.rs)

<span id="ref-22"></span>**22.** Wise AI, **TRAM reward stage (`lmm/src/app/tram/rewards.rs`)**, answer-length, prompt-keyword, and novelty scoring used by the CLI pipeline. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/rewards.rs)

<span id="ref-23"></span>**23.** Wise AI, **TRAM loop orchestrator (`lmm/src/app/tram/loop_orchestrator.rs`)**, optional multi-pass execution and best-scoring-pass selection. [Source](https://github.com/wiseaidotdev/lmm/blob/main/lmm/src/app/tram/loop_orchestrator.rs)

<span id="ref-24"></span>**24.** Emily M. Bender, Timnit Gebru, Angelina McMillan-Major, and Shmargaret Shmitchell, **"On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?"** _Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency (FAccT '21)_, 610-623, 2021. DOI: [10.1145/3442188.3445922](https://doi.org/10.1145/3442188.3445922)

<span id="ref-25"></span>**25.** U.S. Copyright Office, **_Copyright and Artificial Intelligence, Part 3: Generative AI Training_**, pre-publication version released May 9, 2025. [Copyright Office report page](https://www.copyright.gov/ai/)

<span id="ref-26"></span>**26.** Wise AI, **SearchOracle and KnowledgeIndex (`lmm/src/cognition/search.rs`; `lmm/src/cognition/knowledge.rs`)**, source documentation for DuckDuckGo retrieval, caching, offline behavior, and IDF-weighted chunk retrieval. [Search source](https://raw.githubusercontent.com/wiseaidotdev/lmm/main/lmm/src/cognition/search.rs) · [Knowledge source](https://raw.githubusercontent.com/wiseaidotdev/lmm/main/lmm/src/cognition/knowledge.rs)

<span id="ref-27"></span>**27.** Google Search Central, **"In-Depth Guide to How Google Search Works,"** official documentation describing crawling, indexing, and serving search results. [Google for Developers](https://developers.google.com/search/docs/fundamentals/how-search-works)

<span id="ref-28"></span>**28.** Michael Schmidt and Hod Lipson, **"Distilling Free-Form Natural Laws from Experimental Data,"** _Science_, 324(5923), 81-85, April 3, 2009. DOI: [10.1126/science.1165893](https://doi.org/10.1126/science.1165893). [PubMed record](https://pubmed.ncbi.nlm.nih.gov/19342586/)

<span id="ref-29"></span>**29.** Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz, **"Discovering Governing Equations from Data by Sparse Identification of Nonlinear Dynamical Systems,"** _Proceedings of the National Academy of Sciences_, 113(15), 3932-3937, 2016. DOI: [10.1073/pnas.1517384113](https://doi.org/10.1073/pnas.1517384113). [PNAS article](https://www.pnas.org/doi/10.1073/pnas.1517384113)

<span id="ref-30"></span>**30.** Patrick Lewis et al., **"Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks,"** _Advances in Neural Information Processing Systems 33 (NeurIPS 2020)_. [NeurIPS paper](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html)

<span id="ref-31"></span>**31.** Wise AI, **LMM repository and README**, source code and project documentation. [GitHub](https://github.com/wiseaidotdev/lmm)

<span id="ref-32"></span>**32.** International Energy Agency, **"Data Centre Electricity Use Surged in 2025, Even with Tightening Bottlenecks Driving a Scramble for Solutions,"** press release, April 16, 2026. [IEA](https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions)

<span id="ref-33"></span>**33.** Constellation Energy, **"Constellation to Launch Crane Clean Energy Center, Restoring Jobs and Carbon-Free Power to the Grid,"** September 20, 2024. [Constellation announcement](https://www.constellationenergy.com/news/2024/Constellation-to-Launch-Crane-Clean-Energy-Center-Restoring-Jobs-and-Carbon-Free-Power-to-The-Grid.html)
