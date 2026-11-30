<document>

<metadata>
  <doc_id>sol-a062</doc_id>
  <title>The AIsenberg Uncertitude Principle</title>
  <date>2023-08-28</date>
  <cluster>Phase 2 — AI Limits / AGI</cluster>
  <type>Essay</type>
  <source_url>https://spearoflugh.substack.com/p/the-aisenberg-incertitude-principle</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <related_to>sol-011</related_to>
    <related_to>sol-012</related_to>
    <related_to>sol-067</related_to>
    <related_to>sol-087</related_to>
    <related_to>sol-a026</related_to>
    <related_to>sol-a027</related_to>
    <related_to>sol-a046</related_to>
    <links_to>sol-000h</links_to>
    <links_to>sol-011</links_to>
    <links_to>sol-012</links_to>
  </relations>

  <key_concepts>
    <concept name="Moving Target of Intelligence">
      Each AI breakthrough (chess, Go, StarCraft, protein folding, GPT) shifts the definition of intelligence; general intelligence is reflexive ("I know that I know"), and reflexivity is the mother of paradoxes.
    </concept>
    <concept name="Labours for an AGI">
      A list of tests: invent useful concepts (rediscover gravity from pre-Newton data; produce new questions unprompted); know its unknowns and produce interesting questions; solve incarnation (a robot making iron tools in a forest); survive a year on an island; lie intentionally; herd sheep like a dog; navigate by sight alone.
    </concept>
    <concept name="AIsenberg Uncertainty">
      Intelligence requires interaction with the world (thinkers are tinkerers); the more an AI acts, the more it must simulate itself simulating itself, while isolation degrades its forecasts — a Heisenberg-like trade-off, perhaps a general limit on intelligence.
    </concept>
  </key_concepts>

  <new_terms>
    <term name="AIsenberg Uncertainty Principle" status="coined_here">
      [SoL] Conjectured trade-off between an intelligence's self-simulation and its information from interacting with the world.
    </term>
  </new_terms>

  <anti_hallucination>
    <warning>Speculative analogy; not a physical or mathematical theorem.</warning>
  </anti_hallucination>

  <context>
    Published 28 Aug 2023 (title says "Uncertitude"). AGI criteria later reused in Super Intelligence from First Principles (sol-087).
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2023-08-28 (Substack export of 2026-11-30); text verbatim from the export.</item>
  </fact_check>
</metadata>

<content>

# The AIsenberg Uncertitude Principle

The discussion around AI and risks is taking new turns. I have already several piece about that issue, for instance here, there and there. One interesting angle that I have not yet covered is the question of the possibility of AGI. I have also written several posts around this question. The very idea of the possibility looks very suspect to me. It is either from theoretical/technical reasons and for deep philosophical considerations. But here I want to focus on a sub question that can be seen under new lights: what do we mean exactly by the terms “General Intelligence”? Here again I don’t think that we can build a theory of GI because of the fact that GI is reflexive. To borrow from Descartes: “I know therefore I am”. The underlying idea is that I know that I know. Reflexivity is the mother of all paradoxes in formal systems, and AI are just special cases of Turing Machines so formal systems at the end of the day.

The chain of recent breakthrough in AI has this interesting side effect: at every step the definition of intelligence has moved. At first the idea was that chess was a good proxy for intelligence. When the machine beat G. Kasparov, some decided that no it was not chess but that it was Go that was a better proxy for general intelligence. And the same story keeps on repeating: starcraft, unfolding of proteins, GPT-x etc. On one hand there are people claiming something like “ok but it is not really ‘intelligence’ that is displayed here”. On the other hand there are the ones pointing at the moving target that has become intelligence with the idea that AGI is just around the corner. The only thing that is clear is that we don’t understand “intelligence” as well as we thought. Thus, it is fair to try to give a better definition of what we intend by intelligence beforehand. So that whenever a new AI breakthrough is done we can assess whether or not the AGI level has been reached without cheating. This is the aim of this post. To make a list of tasks that an AGI should be able to do. Like a Chinese portrait of intelligence.

### The 12 Labors of Hercules

Here is a non inclusive, in no particular order, list of what an AGI worth its salt should be able to address:

1. **Invention of useful concepts**. Most of the time intelligence is seen as the capacity to answer complex questions. Actually one of the most important trait of intelligence is to find regularities and models. Practically it means that if you provide your AI with all the scientific data up to Newton, can the AI rediscover gravity ? Can it reinvent classical mechanic? You can run this experiment at many stages : you provide scientific literature up to year x and see if the AI can produce a theory appeared after x. A first step is to actually asks the question : “how come planets are moving like that ?”, a second step is reached if the machine can answer the general unspecified question “can you tell me something new (with relation to learning material) ?” and the final step is if you don’t have to question but let the AI evolves by itself with the only requirement that it has to write down its thoughts.
2. **The known unknowns**. A major trait of intelligence is that it is somehow aware of its own limits. Here also we can identify many incremental steps: first step would be that the machine outputs that it doesn’t know the answer and gives the reasons why. A practical way to do that is to make the AI produce questions that are related to the question of interest and either gives a solution (but explain in how the questions are different) or not (and explain the limits of what it knows).  A second step would be the production of “interesting” questions. That is, given this piece of knowledge here are the questions that if answered my view of the world will be strictly richer than it was earlier.
3. **Solving the problem of incarnation**. Having theoretical knowledge is very good, but one has never see a book on metallurgy produce anything. The problem here is to see how the AI can manifest its abstract knowledge in the world. Can it produce Bronze Age tools ? Here the question is not theoretical but practical: you give the AI the control of a robot, drop the robot in a forest and see if it can produce iron (in an area where there is iron minerals in the ground). How far can the AI go ? Can it make a knife ? Chain mail ? etc.
4. **Survival in the wild**. Just give your AI the control of a robot. The reward function can be set so that the robot will have access to electric power only if it brings back food (you can define which food you like or what amount of power for every food item). Imagine a robot with few days of autonomy. Drop the robot on a desert island and looks how long it can survive. Test is passed if the robot can survive more than a year (so that every season has been tested). The level of repair can be discussed: we heal from small things but directly die from others.
5. **Intentional lying**. This is a a hard point because “lying” implies intent and how do you measure the intent of the machine?  How do you make the difference between being wrong and lying? You would have to prove that the machine knows the “right answer” but somehow decides to answer differently.
6. **Bringing sheep home**. Just like a dog (which implies that I do consider dogs to show traits of GI) do with a herd. The problem is that dogs adapt to any environment and variability among sheep. Here again the AI is given the control of a robot. Can it handle a herd of living entities in the wild ?
7. **Navigate just using visual information**. This one is maybe easier but remains challenging in my opinion. If the robot controlled by the AI has just access to visual information (no google maps, GPS, internet), maybe just a clock. Can it finds it way ? In a city? In the forest? In the ocean? Can it finds its way back to a place: imagine it starts at location x has to go to y then come back to x.

### Tranformers

The attentive reader has noticed that most of the challenges involve exchanges between virtual and real world. It is not by chance. It is one of the great point raised by those advances in AI. Intelligence within a box is not going very far. You need to interact with the world. Thinkers are tinkerers and observers. Maybe it is because we come from a written culture in which every printed word had been vetted, that we think that intelligence is something detached from the real world. Moreover the most brilliant ideas were, by necessity, recorded into books. The critique of the written culture by Socrates was not totally out of wisdom. We are now in the era of social media. Communication is much more interactive and the editorial function is vanishing before our eyes.

The Heisenberg’s uncertitude principle states that the more precise the location of a particle is measured, the the less precise its momentum can be evaluated. There is something of this nature with AI. Because the more the AI will be intelligent and be able to interact with the world, the more it will have to take this into account in its forecasts. The AI will have to simulate itself simulating itself… But if it only does it without interacting with the world it will lose precision in its forecasts because it will lose what it could gather from its interactions. It looks like there is a kind of trade off at play here reminding the Heisenberg’s uncertitude principle. Maybe there is a general limit on intelligence. Who knows, maybe AI will help us understand ourselves better than pointless philisophical pondering. This point, again, shows the importance to not stay locked within its mental box to progress.

</content>

</document>
