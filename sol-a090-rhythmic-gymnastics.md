<document>

<metadata>
  <doc_id>sol-a090</doc_id>
  <title>Rhythmic Gymnastics</title>
  <date>2024-11-08</date>
  <cluster>Phase 3 — Distributed Systems &amp; Elections</cluster>
  <type>Essay</type>
  <source_url>https://spearoflugh.substack.com/p/rhythmic-gymnastics</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <related_to>sol-003</related_to>
    <related_to>sol-003b</related_to>
    <related_to>sol-015b</related_to>
    <related_to>sol-052</related_to>
    <related_to>sol-054b</related_to>
    <related_to>sol-a080</related_to>
    <related_to>sol-a083</related_to>
    <related_to>sol-a088</related_to>
    <related_to>sol-a089</related_to>
    <links_to>sol-003b</links_to>
    <links_to>sol-052</links_to>
    <links_to>sol-054b</links_to>
  </relations>

  <key_concepts>
    <concept name="Byzantine Generals">
      Elections are synchronisation points ("in what state am I?"). Lamport's Byzantine Generals: no agreement beyond one-third traitors; solutions depend on topology, encryption, detecting absent messages; Bitcoin's proof of work as one solution.
    </concept>
    <concept name="Implications">
      Reassurance — misinformation by a few does not crumble a system; warning — distributed institutions ("deep state") are resilient by design, replacing a few directors does not change them.
    </concept>
    <concept name="Elections vs Social Media">
      Rare long-term events vs frequent short-half-life "votes"; democracy is not just elections — everyday social-media talk is part of legitimacy; consistency model is eventual, not strong (convergence to truth is a leap of faith, a religious axiom); platforms could be required to publish feed algorithms ("do what you want but be open about it").
    </concept>
    <concept name="Markets as Distributed Algorithms">
      Communism failed by centralising price discovery; politics should "organize better", not forbid more.
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Eventual Consistency of Truth" status="coined_here">
      [SoL] Societies converge on truth over time, not instantly; the belief that they converge is a shared religious axiom.
    </term>
  </new_terms>

  <context>
    Published 8 Nov 2024, after Trump's election. Byzantine thread with Progress on the Möbius Strip (sol-015b) and On the Separation of Powers (sol-052).
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2024-11-08 (Substack export of 2026-11-30); text verbatim from the export.</item>
    <item status="VERIFIED">Lamport, Shostak &amp; Pease, "The Byzantine Generals Problem" (1982): agreement impossible with ≥1/3 faulty nodes under oral messages.</item>
  </fact_check>
</metadata>

<content>

# Rhythmic Gymnastics

The last episode of the US presidential election season was dropped in the air yesterday. Instead of elaborating on the why and on the consequences, I am going to talk about elections from a technician point of view. As I have defended here in many posts, it is fruitful to consider the world as a distributed system and to reinterpret technical results. It gives interesting insights about the world we are plunged into. At their chore elections are synchronization points. The system performs a self reflection on itslef: “in what state am I ?”. There are many ways to perform such synchronization. Actually this is a whole field of research : Byzantine fault.

### On Byzantine General Agreements

Byzantine fault tolerance is one of the first, and remains one of the rare, theoretical results about distributed systems. The original article “Byzantine Generals Problem”, by L. Lamport, is a mandatory reading for every computer scientist. It contains general, pun intended, and interesting insights for everyone. The story goes like that: there are many generals surrounding a town. They have to agree on a battle plan. As it is a computer science story it is stripped to its most extreme version: there are two plans attack or defense, meaning 0 or 1 and nothing else (there is no gender fluidity in circuit boards). They can only exchange messages to synchronize. Now the question is: can you give an algorithm such that all the generals that are not traitors will apply the same plan? Indeed some general might have been corrupted along the way. The metaphor is transparent: generals are nodes in a network that implements a distributed system. The question is what rate of failure can your network sustain while still continuing to do what it is supposed to do? Bitcoin is just a particular solution for a specific Byzantine problem: it is a protocol used to ensure that every node of the network are sharing the same ledger (so that you can exactly know who spent what and who is the owner of what bitcoin).

The problem is very abstract. A careful study shows that any solution is very sensible to many hypotheses: What is the topology of the network? Are messages crypted? Is it possible to detect the *absence* of a message (someone should have sent you something but it didn’t happen, how long do you wait...)? Is there a  limit on the number message exchanged? etc. This is a whole field of research. Essentially the algorithms are voting algorithms and the questions become: who has the right to vote? What is a vote worth? In the case of the Bitcoin protocol the voting right is attributed via computing power —the infamous proof of work.

A major result of the original paper is that you can’t expect any distributed system to work if more than 1/3 of the generals are traitors. It doesn’t mean that it is easy to find solution for insuring that the system is going to work for even a fraction of a third of traitors, simply that over 1/3 all bets are off. It also means that if the system is well crafted it can continue to work with an important rate of failure: if your enemy is smart you have to kill a lot of nodes to make a dent. Now think at the institutions as a distributed system. I could have writte “deep state” in place of “institutions”. The direct implication is that the fight vs a distributed deep state can’t be limited to changing few directors and cabinets. Presidential elections select an administration whose side is very tiny, even if you consider the whole cabinet and not just the VP/President ticket.

### Elections as Singularity Points

In terms of synchronization process, elections differ from social media. They are almost their polar opposite in every dimension. Elections are rare events that have long term implications. Social media posts are frequent events that have a very short half-life: from 3/4 of an hour on X to almost a day on Instagram. The social media “voting” is something new that has no historical precedent for technical reasons. It was as hard to broadcast information that it is easy to do it today. There have been many critics towards the instability of social media. But is it real? Isn’t it stranger to consider than elections are better at creating unity? I know *both* processes are used at the same time and influence one another. Yet the theoretical questions remain: what are the fundamental properties of each synchronization processes? Can we draw broad conclusions? Are some properties like law of natures or do they depend on free will? I have yet no definitive answers. I have feelings about what could be interesting to investigate and what could make sense or on the other hand what appears to be completely crazy. When I write crazy I mean something like “let’s solve the perpetual motion issue” seen as a legit scientific endeavour.

Here are some points, again at the time of writing those are more like open eye dreaming than formal reasoning — this is the real aim of this substack. So without specific ranking:

- Byzantine results should reinsure people: it is not because some people spread misinformation that the overall system doesn’t work. You need double digit percentage of bad actors to crumble the system.
- Byzantine results might warn people of the fact that reforming a distributed system is harder than it looks. I have heard the Trump 10 points plan. It is a good start but the deep state devil is in the details. It won’t disappear that easily. Those systems are resilient by design.
- Equating “democracy” with elections is very naive. This is why free speech is so important. The everyday chit chat on social media is an integral part of living in a system in which we the people are at the source of legitimacy. You can’t reach consensus via elections alone or it means that your system is authoritarian by design because you have to impose truth between elections. The so called institutional fact checkers stuff.
- The consistency model of life is : eventual consistency not strong consistency. Time is required to converge towards truth. The fact that the system converges is a leap of faith. It is a religious hope. If people do not share this religious axiom, you are in dire straits.
- As social media chit chat is part of the democratic properties of our institutions, it is not unreasonable to require that they adhere to some points. Not in the “control of the social media” line of thinking, rather on the “every social media platform has to make its feed building algorithm public” one. Just like it is not unreasonable to have a FDA (not a corrupted version of course). The job would be to check that things are not done in the back of the public: “do what you want but you have to be open about it” or something like that. The hard part is to avoid this administrative endeavour to evovle into a monster and to avoid it being captured and used against the people. I am not even sure that it is possible. But it is a serious topic. As serious as the first amendment. Information technologies are not like printing press and the founding fathers could not anticipate them. Those technologies fundamentally alter the information space. This state of facts cannot be institutionnally ignored or treated with ill designed principles.

A market is the equivalent, at the economic level, process used to adjust behaviors between economic agents. Each buy/not buy decision is a vote. Markets are (over)regulated just like elections are. But all in all they work fine to discover the price in a distributed way and drive the production process. Communism failed because it proposed to replace the distributed algorithm of price discovery with a central one. The same problems will always occur on the political stage if you try to centralize everything. The point is not to control more but to organize better, to design more efficient institutions that help. Not to vote new legislations that forbid.

</content>

</document>
