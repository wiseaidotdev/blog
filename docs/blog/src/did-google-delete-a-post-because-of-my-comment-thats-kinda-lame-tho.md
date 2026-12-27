Hey everyone 👋,

Today's post is a little different, but it still falls into the category of my ongoing research into how LLMs are changing the internet, how technological power is increasingly concentrated in the hands of a small number of companies, and how difficult it has become for independent developers to challenge the ideas those companies promote.

I have always believed that the internet was supposed to be an open, collaborative space where people could exchange ideas, publish experiments, question technical claims, and learn from one another. It was never supposed to be a place where the biggest companies get to define what is technically correct while everyone else quietly accepts whatever they publish.

In my previous posts, I discussed how LLMs have access to enormous amounts of knowledge and tools, how technology companies concentrate power, and how independent developers struggle to participate in an industry that increasingly revolves around a few major players. Today's story is a continuation of those arguments, although this time I am talking about something that happened to me personally.

I commented on a Google AI publication about SynthID, Google's technology for watermarking AI-generated content. I raised some technical questions, discussed the weaknesses I had encountered while experimenting with text rewriting, and included a link to a little tool I had developed myself.

Then I noticed that I could no longer reliably access the original publication.

Coincidence? I honestly do not know. But the experience left me with questions, and thankfully, I found something that allowed me to preserve a copy of the original material.

Let's talk about it.

![Lemme cook](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/sm6odf3j9ng6gj3srj4s.gif)

## The Google Article

![Distracted Boyfriend](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/3gzpsnijmgc0jr3prj9a.jpeg)

On December 17, 2026, Google AI published an article on DEV Community titled [How SynthID hides a watermark in AI text (and why it skips code)](https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d). The article credits Tilde A. Thurium, writing for Google AI, and provides a technical introduction to how SynthID Text works [(4)](#ref-4). Unlike some corporate blog posts that spend most of their time advertising a product, this one actually includes a practical demonstration, which is something I appreciate.

The article explains how SynthID introduces a statistical signal into generated text by influencing the token-selection process. It also discusses why text presents a different engineering problem from images and other multimedia formats, since changing a word can affect the meaning of an entire sentence. The associated video, [How we ACTUALLY detect if something is AI (SynthID explained)](https://www.youtube.com/watch?v=JG828EQl9gg), was published by Google Cloud Tech and features Smitha Kolan and Tilde Thurium.

I read the material and decided to leave a comment because I believed several aspects deserved further discussion. My main concern was the reliability of identifying AI-generated content after somebody modifies the original output. I had already experimented with text rewriting through [a smol tool](https://cum.wiseai.dev) I created, and I thought that sharing my experience would contribute something useful to the discussion.

I was not asking Google for a job, recognition, or special treatment. I was simply participating in a technical discussion about a technology that affects developers, researchers, and practically everybody who publishes material on the internet.

I thought that was the entire point of a developer community.

## The Comment

![Change My Mind](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/dv1fab8onpeobe2m52qe.jpeg)

Here is my original comment, reproduced as I wrote it. I have deliberately kept its wording intact, including my original technical claims, because this post documents what I actually said rather than replacing it with a rewritten version after the fact.

> Awesome breakdown of how SynthID works in multimedia content. Thanks for sharing. However, in my experience, SynthID is a waste of time and compute. Let me explain!
>
> ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/bgk2mwkf6d9emmmj6a9n.jpeg)
>
> Let us begin with text. As Tilde explained, AI-generated text can be easily identified using the examples shown in the screenshot below.
>
> ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/id2kikskw0rcd9ctfm9r.png)
>
> But some people use the em dash daily; the same goes for emojis. As for 2 and 3, humans can write this way too. So we can't generalize and judge text as AI-generated based on these rules. For example, take the following text written entirely by me: "Before going to the gym, I would love to take a cold shower, prepare my coffee, and meditate for about ten minutes".
>
> ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/lsq51hoc7e0hy0btfs1m.png)
>
> As you may have expected, it has been flagged as AI-generated text. However, in actuality, it was 100% written by me. So, we can't conclude from this pattern whether it was AI-generated. The detector should be much more sophisticated and not govern only these simple templates.
>
> Also, the model can easily break these rules if the prompt instructs it to bypass AI-generated content flags, so the LLM will never generate such paragraphs. In this case, the LLM will generate content that sounds human and will be flagged as human-written content.
>
> Now, let's move on to the probability/statistics side of things.
>
> |                                                                                                                   |                                                                                                                   |
> | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
> | ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/l1uraqs7wr2dfuekuzo1.png) | ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/9g2p5vnncfhe7p8fq2p0.png) |
>
> This is an easy one to break too. We need to break the secret key/probability using synonyms. For example, using [my lil tool](https://cum.wiseai.dev) that I created a while ago, we can break the probability distribution by replacing most words with synonyms, as shown in the demo below.
>
> ![Image description](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/cj4xwbdaqs77j5dgn05u.gif)
>
> At this point, we can conclude that adding a synthid is just a waste of compute. You are just instructing the model to do more work to generate the content.
>
> Since you are Google, a multi-trillion-dollar company, I am expecting some advanced one-way function that can't be easily broken by a dev like me, like some form of quantum-resistant synthID that can't be broken. Looking forward to some advanced synthID from Google! You can do this!
>
> Now, regarding code, we can actually add a synthID to naming conventions, for example, function names, function parameter names, variable names, and so forth. This way, we can tell from the code which AI model generated the code.
>
> Likewise, we can argue about other multimedia formats like images: add random noise to break the pattern and tweak the pixels, and do the same for videos and other forms of content.
>
> That noted; as a human, I don't care whether a human or a toaster wrote the text. What I care about is the arguments and facts presented in the generated text. Are these facts accurate, or are they hullucinated/fabricated fake news, regardless of who wrote it? This way, we shift our focus to what is useful regardless of the method
>
> Looking forward to a quantum-resistant synthid that can't be broken at all! I trust you! You can do this!
>
> Till next time!

Looking back, I would phrase a few of the technical statements differently today, particularly the claim about breaking the secret key. Rewriting a passage and weakening its watermark score does not demonstrate that somebody has recovered the private key. Those are different things, and I will explain that distinction below.

But I stand by the central question I wanted to raise: how reliable is a watermark when the text undergoes ordinary modifications?

That is a perfectly reasonable engineering question.

## What SynthID Actually Does

![Expanding Brain](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/gzogxh9i3eaz74loxuum.jpeg)

Before discussing the disappearance of the article, I want to clarify the underlying technology because there is an important historical distinction that often gets overlooked.

Google DeepMind originally announced SynthID on August 29, 2023, through its article [Identifying AI-generated images with SynthID](https://deepmind.google/blog/identifying-ai-generated-images-with-synthid/). The original implementation focused on images generated using Imagen, embedding an imperceptible watermark directly into image pixels. SynthID Text came later, on October 23, 2024, with the publication of the research paper [Scalable watermarking for identifying large language model outputs](https://web.archive.org/web/20241127170659/https://www.nature.com/articles/s41586-024-08025-4) in _Nature_ [(1)](#ref-1) [(2)](#ref-2).

The text implementation works differently from image watermarking. An LLM generates a sequence of tokens, assigning probabilities to the possible next tokens at every generation step. SynthID Text influences that selection process using a secret configuration to create a statistical pattern that a compatible detector can subsequently identify [(2)](#ref-2) [(3)](#ref-3).

Think about the distinction for a moment. The system does not need to insert an obvious identifying character into the generated paragraph, nor does it need to attach a conventional metadata field to every sentence. The watermark exists in the statistical properties of the generated sequence itself.

This is an interesting engineering approach, and I do not deny the research effort behind it. In fact, the original paper provides a fairly detailed account of the mechanism, its evaluation, and its limitations. I would much rather criticize the actual implementation than attack an inaccurate description of how it works.

There is one distinction that deserves particular attention: SynthID Text is not a universal AI-writing detector. It looks for a watermark from a compatible generation system that actually applied that watermark. When another model generates text without using SynthID, the detector has no SynthID signal to identify.

This means that an absent watermark cannot establish human authorship. A positive result can provide evidence of a particular watermarking process, but a negative result does not prove that a human wrote the passage [(2)](#ref-2) [(3)](#ref-3).

That alone should make us more careful about how we use AI detection systems in publishing, hiring, education, and other situations where a false accusation can have serious consequences.

## My Little Experiment

![Gru's Plan](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/qg058xgdqgidnyprflj5.jpeg)

This is the part that originally caught my attention.

I created [CUM: Claude Unmarking Machine - my lil text rewriting tool](https://cum.wiseai.dev) to experiment with modifying text and examining how different transformations affect its statistical properties. The project also has public documentation and a [GitHub repository](https://github.com/wiseaidotdev/cum). It is a small independent project, and I am not pretending that it replaces a full research laboratory or provides access to Google's private production infrastructure.

The idea behind the statistical experiment is relatively straightforward. If a watermark depends on statistical properties of the generated token sequence, modifying that sequence can change the evidence available to the detector. The question then becomes how much modification is required before the detector loses confidence, and whether the resulting text still preserves its original meaning.

Google's own DEV article includes a section called "Try to break it". The demonstration generates watermarked and unwatermarked samples, calculates their scores, and then replaces randomly selected words with other words from the original passage. In one example, the watermarked passage receives a score of 0.651, while the unwatermarked passage receives 0.499. The experiment then examines how the score changes as more of the text gets modified [(4)](#ref-4).

I find that particularly interesting because Google is demonstrating the same general weakness I wanted to discuss: the statistical signal depends on the text that survives the transformation.

There is an important qualification, though. The demonstration uses random word replacement, not necessarily meaning-preserving synonym substitution. Also, the scores represent a particular experimental configuration rather than universal accuracy measurements for every Google detector. A local experiment against an open-source implementation does not automatically prove that Google's private production detector can be bypassed.

I would like to see further independent testing under realistic editorial conditions, such as paraphrasing, translation, summarization, and multiple rounds of rewriting. I would also like to see results for short passages, technical documentation, and factual answers where the model has very little freedom to change its wording.

The original research itself acknowledges that thorough rewriting and LLM paraphrasing can weaken watermark detection. The Hugging Face implementation documentation makes a similar point, while also explaining that smaller modifications may leave enough of the watermark intact for detection [(2)](#ref-2) [(3)](#ref-3).

So the issue is not that every synonym replacement defeats SynthID. The issue is that the detector's confidence depends on the transformations that the text undergoes.

That is something worth investigating.

One other correction to my original comment: the Nature paper reports minimal latency overhead in its evaluated configurations, rather than the significant computational waste I suggested. For example, one reported Gemma 7B-IT experiment increased generation latency from 15.527 to 15.615 milliseconds per token [(2)](#ref-2). That does not support my categorical claim that SynthID wastes substantial compute. The more defensible criticism concerns robustness and the interpretation of detection results.

## The Article Disappeared

![Success Kid](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/q82ykm605sr470lloer8.jpeg)

Now we arrive at the part that made this whole experience rather strange.

After leaving my comment, I noticed that I could no longer reliably access the original DEV article through its usual URL. The publication I am referring to is:

[https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d](https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d)

Fortunately, I have a Wayback Machine link to a snapshot dated December 20, 2026 [(5)](#ref-5).

[**Read the archived Google AI article on the Wayback Machine**](https://web.archive.org/web/20261220020805/https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d)

Good thing we have the Wayback Machine 🙏!

This is one of the reasons I appreciate internet archiving projects. Websites change, documentation disappears, companies reorganize their publications, and sometimes resources that people previously relied on become difficult to find. Without independent archives, you may have to depend entirely on whatever material the original publisher chooses to keep accessible.

The snapshot gives you a historical route to the article, including its original title and technical discussion. I want people to be able to examine the material themselves rather than depend on my description of what it contained.

Now, I want to be precise about what I observed. I could not reliably retrieve the live DEV page during my checks, and the archive provides a dated copy. That does not independently identify who initiated any removal, nor does it establish why the live page became inaccessible. Search engines can also retain publication records after a page changes, so an indexed result alone does not settle the current publication status.

The video deserves a separate explanation too. It was published by Google Cloud Tech on YouTube, not hosted by DEV as an independently published video file. The DEV article and the YouTube video therefore belong to different publishing environments, even though the article refers to the video.

What makes the timing suspicious to me is that I had just raised questions about the technical material and then encountered difficulties accessing the publication. I would genuinely like an explanation. But I cannot prove that my comment caused anything, and I will not present that assumption as an established fact.

I would rather have the people responsible explain what happened.

## Google, DEV, and Corporate Transparency

![This Is Fine](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/anngdy0t1u7y1fhopm2q.jpeg)

There is another detail I found while researching this incident that deserves to be included.

DEV Community is built on Forem, an open-source community platform. It is not simply another Google-owned website. However, saying that DEV has no relationship with Google would also be inaccurate.

On June 3, 2025, lord [@ben](https://dev.to/ben), alongside Peter Kim Frank and Jess Lee, published [Exciting Community News: We're Partnering with Google AI!](https://dev.to/devteam/exciting-community-news-were-partnering-with-google-ai-55c4). The announcement identified Google AI as DEV's official AI model and platform partner. It described plans involving developer education, Gemini learning tracks, community initiatives, and potential AI-powered functionality within the Forem platform, including content discovery and spam-related functionality [(16)](#ref-16) [(17)](#ref-17).

I find this relationship relevant because DEV is a place where developers discuss and challenge the work of technology companies, while Google AI also has a formal partnership with the platform. That relationship deserves transparency, particularly when discussions involve content published by Google's own contributors.

To be clear, this partnership does not establish that Google owns DEV, controls its moderation decisions, or requested that anybody remove my publication or comment. I have no evidence establishing any such involvement. But I think you should know that this partnership exists rather than discussing DEV and Google as though there were no institutional relationship between them.

Google also has a history that deserves public investigation.

The famous "Don't Be Evil" phrase became closely associated with the company for many years. In May 2018, Justin Duino reported for 9to5 Google that the company had substantially removed references to the phrase from its code of conduct, leaving one reference near the end. It was a small wording change, but it attracted public attention because the slogan had become such a recognizable part of Google's identity.

Project Maven provides another documented example. In June 2018, Reuters reported that Google planned not to renew a military subcontract involving the analysis of aerial drone imagery after employee opposition. The report cited people familiar with the matter and described a petition signed by thousands of employees. Google declined to comment on the report at that time [(14)](#ref-14) [(15)](#ref-15).

I am not presenting these historical events as proof that Google deliberately suppressed my comment. That would be an unreasonable conclusion. I am saying that large technology companies should remain accountable for their decisions, especially when those decisions affect public discussion, research, and access to information.

A company's reputation should never make it immune to criticism.

## YouTube Creators

![Waiting Skeleton](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/yls4xk72bf11jhbxkxv9.jpeg)

My concern about this issue goes beyond one DEV article. Independent creators have been reporting disputes with YouTube's monetization and moderation systems for years, and there are documented examples worth discussing.

On September 1, 2016, the Daily Dot published [Creators call out YouTube for demonetizing videos](https://dailydot.com/youtube-creators-monetization-guidelines). The article covered concerns raised by Philip DeFranco after one of his videos received a demonetization decision related to strong language. It also discussed Chris Ray Gun's criticism of YouTube's guidelines and included an example from MrRepzion, who showed an email listing videos that had lost monetization, including one about depression. The article also included YouTube's response, explaining that the company had improved notifications and the appeal process.

Another example came from MadMorph, who published [YouTube killed my channel (and I need your help)](https://www.youtube.com/watch?v=WDrT78LqM6E) on February 22, 2023. In his own account, he described losing YouTube Partner Program access under the reused-content policy and explained why he believed his gameplay, commentary, and editing should qualify as original content. His video documents his experience and frustration, although it does not independently establish that YouTube's decision was incorrect.

More recently, Mandeep Thakur Official published [I Lost Everything! 😢 YouTube Demonetized Me](https://www.youtube.com/watch?v=yn_vcyeIZYM) on August 11, 2026. The creator's description says YouTube demonetized his channel on June 23, 2026, under its Misleading Family Content policy. He also describes his attempts to obtain a clearer explanation and a review of the decision.

These accounts are personal reports, and I am not claiming that every creator was necessarily right or that every platform decision was wrong [(10)](#ref-10) [(11)](#ref-11) [(12)](#ref-12). I include them because they demonstrate a recurring problem: people invest years into building an audience, only to discover that their ability to earn money depends on decisions made by a platform they do not control.

YouTube's official [channel monetization policies](https://support.google.com/youtube/answer/1311392) confirm that the company can remove monetization from an entire channel when reviewers determine that it does not meet the requirements. The reused-content policy specifically operates at channel level, and YouTube says reviewers may examine videos, channel descriptions, titles, and other information when making their decisions [(13)](#ref-13).

That is a serious business risk for anybody who relies entirely on a platform.

Imagine spending years publishing videos, developing a brand, learning how to edit, and building an audience. Then a policy decision affects your income, and you have to navigate an appeal process controlled by the same company that made the original decision.

I do not think every such decision is censorship. Platforms have legitimate reasons to moderate content and protect advertisers. But creators also deserve clear explanations and meaningful opportunities to challenge mistakes.

The imbalance is obvious: the platform controls distribution, monetization, and the relationship with the audience, while the creator carries much of the financial risk.

## The Future

![Drake Hotline Bling](https://dev-to-uploads.s3.us-east-2.amazonaws.com/uploads/articles/ewzalk3h1dsxs8oicw9c.jpeg)

I have discussed this problem in previous posts, and I still believe that depending entirely on the internet as your main source of income is risky. It does not matter whether your business relies on Google, YouTube, another social network, or an online marketplace. You are operating under somebody else's rules, and those rules can change without considering how many years you invested in building your work.

I would rather maintain my own website, keep local copies of my publications, and build direct relationships with readers. That does not mean abandoning established platforms. It means treating them as distribution channels instead of the only place where your work exists.

This is also why internet archives matter. The Wayback Machine gives us another way to access historical versions of websites, and independent preservation makes it harder for important material to disappear without leaving any trace. I think technical publications, research demonstrations, and developer discussions deserve to remain accessible long after their original publishers move on.

There is something else I want to see from large technology companies: genuine participation in open technical discussions. If Google publishes an implementation, independent developers should be able to test it, identify weaknesses, and challenge its assumptions. Engineers should be able to respond with experiments and evidence rather than relying on corporate reputation to settle disagreements.

I do not need Google to give me credit for anything. I do not need an invitation to join its engineering team. I simply want an internet where a small developer can question a technology published by a multi-billion-dollar company without feeling that the conversation is unwelcome.

## Conclusion

I started this post with a comment about SynthID, and somehow ended up discussing internet archives, corporate transparency, and the risks of depending on a handful of technology companies. Perhaps that tells us something about the internet we have built.

Regarding the DEV article, I have provided the original URL and the Wayback Machine snapshot dated December 20, 2026. You can examine the archived material yourself. I could not establish who initiated any removal or why the live publication became inaccessible, and I have no evidence proving that my comment caused it.

What I can establish is that I raised technical questions about a public technology, and the published research itself acknowledges limitations surrounding text editing and watermark detection. Those limitations deserve serious examination, regardless of which company develops the technology.

I still believe that the internet should be an open, shared, collaborative space where developers can challenge one another's ideas. I want Google to continue contributing useful research, but I also want its engineers and contributors to welcome independent examination, even when somebody discovers something uncomfortable.

And I want us to stop confusing the reputation of a company with the correctness of its technology.

I am not against progress. I am against treating criticism as an inconvenience.

That's all for today.

Till next time 👋!

## References

<span id="ref-1"></span>**1.** Gowal, S. & Kohli, P., _Identifying AI-generated images with SynthID_, Google DeepMind, August 29, 2023. [Google DeepMind](https://deepmind.google/blog/identifying-ai-generated-images-with-synthid/)

<span id="ref-2"></span>**2.** Dathathri, S., et al., _Scalable watermarking for identifying large language model outputs_, Nature, 634, 818-823, October 23, 2024. DOI: 10.1038/s41586-024-08025-4. [Nature](https://www.nature.com/articles/s41586-024-08025-4)

<span id="ref-3"></span>**3.** Hugging Face, _Introducing SynthID Text_, October 23, 2024. Open-source implementation and technical documentation. [Hugging Face](https://huggingface.co/blog/synthid-text)

<span id="ref-4"></span>**4.** Thurium, T. A., for Google AI, _How SynthID hides a watermark in AI text (and why it skips code)_, DEV Community, December 17, 2026. [DEV Community](https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d)

<span id="ref-5"></span>**5.** Internet Archive, _Archived copy of the Google AI DEV article_, December 20, 2026. [Wayback Machine](https://web.archive.org/web/20261220020805/https://dev.to/googleai/how-synthid-hides-a-watermark-in-ai-text-and-why-it-skips-code-475d)

<span id="ref-6"></span>**6.** Google Cloud Tech, _How we ACTUALLY detect if something is AI (SynthID explained)_, December 17, 2026. Featuring Smitha Kolan and Tilde Thurium. [YouTube](https://www.youtube.com/watch?v=JG828EQl9gg)

<span id="ref-7"></span>**7.** _CUM - Claude Unmarking Machine_. My small project. [Project Website](https://cum.wiseai.dev)

<span id="ref-8"></span>**8.** WiseAI, _CUM Source Repository_. [GitHub](https://github.com/wiseaidotdev/cum)

<span id="ref-9"></span>**9.** WiseAI, _CUM - Claude Unmarking Machine_, PyPI package documentation. [PyPI](https://pypi.org/project/cum-rs)

<span id="ref-10"></span>**10.** Daily Dot Contributor, _Creators call out YouTube for demonetizing videos_, The Daily Dot, September 1, 2016. [The Daily Dot](https://dailydot.com/youtube-creators-monetization-guidelines)

<span id="ref-11"></span>**11.** MadMorph, _YouTube killed my channel (and I need your help)_, February 22, 2023. [YouTube](https://www.youtube.com/watch?v=WDrT78LqM6E)

<span id="ref-12"></span>**12.** Mandeep Thakur Official, _I Lost Everything! 😢 YouTube Demonetized Me_, August 11, 2026. [YouTube](https://www.youtube.com/watch?v=yn_vcyeIZYM)

<span id="ref-13"></span>**13.** YouTube, _YouTube Channel Monetization Policies_. Official Help Center. [YouTube Help](https://support.google.com/youtube/answer/1311392)

<span id="ref-14"></span>**14.** Duino, J., _'Don't be evil' removed from Google's code of conduct, except one line_, 9to5Google, May 18, 2018. [9to5Google](https://9to5google.com/2018/05/18/google-removed-dont-be-evil-code-of-conduct/)

<span id="ref-15"></span>**15.** Dave, P. & Somerville, H., _Google plans not to renew military deal protested by employees_, Reuters, June 1, 2018. [Yahoo Finance](https://www.yahoo.com/news/google-plans-not-renew-military-211552011.html)

<span id="ref-16"></span>**16.** DEV Community, _About DEV_. Official platform information. [DEV Community](https://dev.to/about)

<span id="ref-17"></span>**17.** Halpern, B., Frank, P. K. & Lee, J., _Exciting Community News: We're Partnering with Google AI!_, DEV Community, June 3, 2025 (edited June 18, 2025). [DEV Community](https://dev.to/devteam/exciting-community-news-were-partnering-with-google-ai-55c4)
