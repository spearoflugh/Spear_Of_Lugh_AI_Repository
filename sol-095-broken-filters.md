<document>

<metadata>
  <doc_id>sol-095</doc_id>
  <title>Broken Filters</title>
  <date>2026-10-09</date>
  <cluster>Phase 6 — AI &amp; Mathematics Shock / Editorial Function</cluster>
  <type>Essay</type>
  <source_url>https://spearoflugh.substack.com/p/broken-filters</source_url>
  <corpus>spear-of-lugh</corpus>
  <content_status>Verbatim text from the author's Substack export (2026-11-06). Song lyrics and longer copyrighted literary quotations are replaced by bracketed placeholders.</content_status>
  <added_in>V16</added_in>

  <relations>
    <prerequisite>sol-094</prerequisite>
    <related_to>sol-000l</related_to>
    <related_to>sol-001</related_to>
    <related_to>sol-011</related_to>
    <related_to>sol-017</related_to>
    <related_to>sol-090</related_to>
    <related_to>sol-097</related_to>
    <!-- V18: thematic links from archive files (related_to), hyperlinks in the text (links_to) and incoming hyperlinks (linked_from) -->
    <related_to>sol-a013</related_to>
    <related_to>sol-a022</related_to>
    <related_to>sol-a036</related_to>
    <related_to>sol-a056</related_to>
  </relations>

  <key_concepts>
    <concept name="October 6 — The Day Written Culture Toppled?">
      The OpenAI dump of ~700 preprints on 6 October 2026 is a "ground zero". Fields medallist Hugo Duminil-Copin said his research projects were wiped out; a claimed sub-n·log n integer-multiplication result with absurd constants was rapidly improved by humans (meme). The author proposes 6 October as a candidate date for the toppling of written culture.
    </concept>
    <concept name="Toppling the Editorial Function">
      Written culture (since roughly the time of Christ — "People of the Book") is defined by the editorial function: the power to decide what gets written (vs deference to elders in oral culture). Mathematics is the first domain toppled because mathematicians only produce texts whose sole value is correctness — no atoms involved.
    </concept>
    <concept name="Falling Trees in the Forest">
      Non-mathematicians barely noticed, unlike Wiles's FLT proof or Deep Blue. A teenager with enough tokens may out-produce the best unaided mathematician. Chess kept a human scene (Carlsen's blunders); mathematics has no opponent and no drama. Grants are obsolete overnight; politicians may freeze research funding. The statement "Mathematicians did not ask for this work to be done" will remain a turning point; a boycott call is understandable but childish — not using AI would be like the Sentinelese.
    </concept>
    <concept name="The First Will Be the First">
      Mediocre mathematicians will use AI to outshine better ones (the author's crude Sydney Sweeney analogy) — but AI is coming for them too; as the first hit, mathematicians will adapt first and best. "Life is unfair, and even AI can't make it fair."
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Toppling of the Editorial Function" status="coined_here">
      [SoL] The collapse of the defining institution of written culture — control over what is published — beginning with mathematics.
    </term>
  </new_terms>

  <anti_hallucination>
    <warning>The Sydney Sweeney/attractiveness analogy is the author's (crude) rhetoric; do not reuse as analysis.</warning>
  </anti_hallucination>

  <context>
    Published 9 October 2026. Key statement: mathematics as the first domain where the written-culture editorial function falls.
  </context>

  <fact_check version="V16" checked="2026-11-10">
    <item status="CHECKED">Published 2026-10-09 (Substack export); real-world claims checked by web search on 2026-11-10. Statuses: VERIFIED / CORRECTION (author or metadata error) / UNVERIFIED / NOTE.</item>
    <item status="VERIFIED">The release took place on 6 October 2026 (722 manuscripts on GitHub).<source>https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers</source></item>
    <item status="CORRECTION">The sentence "Mathematicians did not ask for this work to be done" is, according to Wikipedia's account, a statement of the Association for Human Mathematics, not of Terence Tao (the text places it right after mentioning Tao). Tao's documented reactions contrasted "Math 1.0" and "Math 2.0". Calls for mathematicians to stop collaborating with OpenAI were reported.<source>https://mezha.ua/en/news/mathematicians-urge-end-to-openai-collaboration-315962/</source></item>
    <item status="VERIFIED">Hugo Duminil-Copin (Fields Medal 2022) publicly said OpenAI had "annihilated" his field of research.</item>
    <item status="NOTE">Some formal (Lean) proofs proved weaker statements than the papers claimed and three papers were retracted within a day; the results remain claims.</item>
  </fact_check>
</metadata>

<content>

# Broken Filters

I am still recovering from the intellectual fallout of the massive OpenAI dump of 700 preprints on October 6th. Many ideas are swirling at once, and it is far too early to tell what’s what. The landscape looks like ground zero after a thermonuclear detonation. I could cite dozens of examples, but I will limit myself to two—my goal here is not to document those reactions (a fascinating and necessary effort, though), but rather to explore what this means for the future. The first is a talk (in French) by Fields Medalist Hugo Duminil-Copin, who explains that overnight, all of his research projects were headshotted (for french speakers, the talk is available here).

The second one appears lighter, formatted as a meme, but is very telling. Among the published results, there is one on the optimal algorithmic complexity of multiplication. The initial result was ugly—something like n(log n)^{1-2^{-182}}, so almost n log n, but slightly better. 'Better' here means that it scales like 0.9999\dots (with 48 nines) times n log n. The improvement over n log n, which was believed to be the optimal case, is just ridiculous (you might save a couple of CPU cycles on a single huge multiplication by using the entire world's computing power). In the following hours, mathematicians kept improving the result faster and faster, which is the story behind this meme:

[Embedded X post]

This is all fun and good but those are surface level events. October 6 appears as a serious contender for the day when the written culture toppled. Future will tell if historians elect that day.

### The toppling of the editorial function

Toppling statues is never a neutral act. What just happened in mathematics is the equivalent. In a single batch, OpenAI released more results than a Fields Medalist could dream of producing in a lifetime. Even better, some specific results are worthy of a entire lifetime’s work.

We have been living in a written culture more or less since Jesus was born: the very existence of a concept like ‘People of the Book’ is telling in itself. The defining feature of written culture, as opposed to oral culture, is the preeminence of the editorial function (in oral culture, it is deference to the elders who hold knowledge and pass it down to younger generations). Essentially, what was paramount was the power to decide what got written. Indeed, writing things down was difficult, and revising them once published was harder still. Remember, the Ten Commandments were literally carved in stone.

The importance of the editorial function is most pronounced in mathematics because, at the end of the day, mathematicians only produce texts. And the sole interest of these texts lies in whether they are correct or not. Unlike physics, biology, or engineering, not a single atom of the universe is involved in the process. It is entirely about ideas and their validity. Therefore, it is only logical that mathematics is the first domain to be toppled.

### Falling trees in the forest

An intriguing point—at least for me—is how uninteresting this appears to the average Joe. I have discussed it, and it barely makes non-mathematicians bat an eye. Most haven’t even heard about it. I know I am in a unique position regarding this subject, as I am a mathematician who has worked on topics directly impacted by the release, and my feed on X reflects that (I follow and interact with mathematicians a lot). Yet I remember that when Andrew Wiles proved Fermat’s Last Theorem or when Garry Kasparov lost to Deep Blue, the media coverage was completely different. What happened on the 6th is orders of magnitude bigger than both of those events combined. A whole branch of academia has seen its *raison d’être* severely smashed overnight. It is not even an exaggeration to state that a teenager equipped with enough tokens can now produce more than the best mathematician working without AI. It is not clear whether professionals will benefit enough from AI to truly set themselves apart from that kid.

It is even worse than when Kasparov lost to Deep Blue. As time has shown, humans prefer playing chess against other humans. This means there is still room for a professional scene, because people are more interested in watching Magnus Carlsen play (and make the occasional blunder) than seeing flawless, heartless games played between two computers. But in mathematics? There is no opponent, nor is there a human element. Either a result is correct or it isn’t. Mathematicians don’t even have drama on their side.

This might seem unrelated to everyday life, but that is a superficial take on what this situation illustrates. Grants awarded to certain research programs have effectively been rendered obsolete overnight. If you think this won’t affect the next round of grant allocations, think again. The number of politicians who will seize this opportunity to freeze research funding is certainly not zero. The entire academic world has been turned upside down.

Mathematicians are many things but stupid. Terrence Tao immediately spotted the issue, and  the whole class is in state of shock. I can understand the following declaration, even if very unfortunate:

The quote “Mathematicians did not ask for this work to be done” will remain as a turning point. It is funny and sad at the same time. It sounds like a “not like that” meme. The call for OpenAI boycott is also understandable even if childish. I am sorry Terrence but if you don’t use AI you are going to look like those Sentinelese people who never made contact with the rest of humanity.

### The first will be the first

Do you remember the female reactions to the Sydney Sweeney commercials? Expect the same kind of reaction from midwits toward top-tier mathematicians. Now that anyone with enough motivation can produce world-class research, the revenge will be relentless. Just like Instagram influencers using filters on their photos, mediocre mathematicians will use AI to outshine smarter colleagues. Imagine the repercussions. On top of that, mathematics has always been an elitist field—to a degree that only an unattractive woman sitting next to Sydney Sweeney could truly fathom

But they won’t be laughing for long. AI is coming for them, too. Again, mathematicians are many things, but stupid isn’t one of them. They will adapt, because I believe there is still room for ingenuity and creativity. As the first to be hit, they will be the first to adapt—and they will do it faster and better. Midwits will remain midwits. Sydney without makeup or filters is still Sydney, and deep down, everyone knows it. Life is unfair, and even AI can’t make it fair.

</content>

</document>
