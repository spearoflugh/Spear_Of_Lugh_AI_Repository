<document>

<metadata>
  <doc_id>sol-105</doc_id>
  <title>Kerckhoffs Civilization</title>
  <date>2026-11-23</date>
  <cluster>Phase 6 — Trust Architecture / Narrative Control</cluster>
  <type>Essay (concept + case study)</type>
  <source_url>https://spearoflugh.substack.com/p/kerckhoffs-civilization</source_url>
  <corpus>spear-of-lugh</corpus>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Two markdown formatting slips (misplaced italics) normalised; wording unchanged.</content_status>
  <added_in>V17</added_in>

  <relations>
    <prerequisite>sol-097</prerequisite>
    <prerequisite>sol-000n</prerequisite>
    <related_to>sol-015</related_to>
    <related_to>sol-020</related_to>
    <related_to>sol-054b</related_to>
    <related_to>sol-056</related_to>
    <related_to>sol-059</related_to>
    <related_to>sol-069</related_to>
    <related_to>sol-101</related_to>
    <related_to>sol-102</related_to>
    <related_to>sol-104</related_to>
    <!-- V18: thematic links from archive files (related_to), hyperlinks in the text (links_to) and incoming hyperlinks (linked_from) -->
    <related_to>sol-a043</related_to>
  </relations>

  <key_concepts>
    <concept name="The Kerckhoffs Scale">
      Kerckhoffs's principle (cryptography): never rely on the secrecy of the algorithm; assume the adversary knows it; only the key is secret. Transposed into a civilisational scale (by analogy with Kardashev's energy scale, cf. sol-097) measuring the scope and visibility of public decision-making: level 0 tribe (initiated elders), level 1 city (Athens, Venice, Florence), level 2 nation-state (after the Thirty Years' War), level 3 supranational bodies (EU, UN). Digital society has moved to level 4: a global stage with "more room than ever behind the curtains".
    </concept>
    <concept name="The General's Speech Effect">
      The Hollywood trope of the general addressing his troops is physically impossible (voice does not carry past the second row), yet social media gives everyone the camera's subjective view — each viewer receives a "general's speech" seemingly addressed to him or her. Things are both in plain sight and hidden.
    </concept>
    <concept name="Case Study — the von der Leyen GPS Jamming Story">
      31 August 2025: the Commission president's plane to Plovdiv was reported (FT, 1 September) to have circled for an hour and landed with paper maps because of suspected Russian GPS jamming; the Commission confirmed. Flightradar24 transponder data then showed good GPS quality throughout and only a few minutes' delay; Bulgaria's PM declined to open an investigation; the Commission never retracted. Civil aircraft carry GPS-independent navigation (inertial reference, ground beacons, ILS). For the author, a lie told and debunked in plain sight — the condensed form of a level-4 society.
    </concept>
    <concept name="Public Algorithm, Private Key">
      In a level-4 society the "algorithm" of power is public (institutions, procedures, transparency rhetoric — Johnson, Trump, Obama quoted claiming the most transparent administration) while the key stays with insiders. This is a performative contradiction for democracy: if the people do not hold the key, how can they be the source of decisions? Hence the true role of institutions may be to hide (Greek *kryptos*) how decisions are made — "the purpose of a system is what it does" (Stafford Beer, POSIWID). Contrast with Watergate-era secrecy, which did not pretend to total openness.
    </concept>
    <concept name="Level 5? — AI Black Boxes">
      AIs are opaque: training data and recipes are secret, and even with public weights the outputs are hard to explain. A new kind of obscurity, while these models are increasingly used to establish truth.
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Kerckhoffs Scale / Kerckhoffs Civilization" status="coined_here">
      [SoL] A scale of civilisations by the scope and visibility of public decision-making (levels 0–4), modelled on Kerckhoffs's principle: the procedure is public, the key is private.
    </term>
    <term name="Kerckhoffs Level 4 Society" status="coined_here">
      [SoL] Global, fully staged politics in which the theatre of power is public while real decisions are taken elsewhere, behind a transparency rhetoric.
    </term>
  </new_terms>

  <anti_hallucination>
    <warning>Kerckhoffs's principle (Auguste Kerckhoffs, 1883) is real; the "Kerckhoffs scale" is the author's coinage.</warning>
    <warning>The author's reading ("von der Leyen knew it was a lie from the start") is his interpretation; the documented facts are the contradiction between the initial statements and the Flightradar24 data, and the absence of retraction.</warning>
  </anti_hallucination>

  <fibralist_connection>
    <bridge_to_fibralist>fib-008 (Pax Fibris — protocol-level trust, where the key is not held by a hidden elite)</bridge_to_fibralist>
  </fibralist_connection>

  <context>
    Published 23 November 2026. Extends the trust trilogy (sol-083 → sol-101 → sol-102) to the visibility of power, and the Kardashev comparison of sol-097. The case study dates from 2025 and was chosen by the author as one example among many.
  </context>

  <fact_check version="V17" checked="2026-11-30">
    <item status="CHECKED">Published 2026-11-23 (Substack export of 2026-11-30).</item>
    <item status="VERIFIED">The FT reported on 1 September 2025 that von der Leyen's plane circled Plovdiv for an hour and landed with paper maps; Commission spokesperson Arianna Podestà: "We can indeed confirm that there was GPS jamming… blatant interference by Russia."</item>
    <item status="VERIFIED">Flightradar24 published transponder data showing consistently good GPS quality and no hour-long holding — https://www.flightradar24.com/blog/aviation-explainer-series/ursula-von-der-leyen-gps-jamming/.</item>
    <item status="NOTE">The Bulgarian government's first statement said the GPS signal was lost and controllers switched to ground-based navigation; the PM later said there was no need to investigate. Exact dates of the walk-back and of the 5 September Commission briefing not re-verified here. Euronews timeline: https://www.euronews.com/2025/09/09/examining-contradicting-claims-of-russian-gps-jamming-targeting-von-der-leyens-flight.</item>
    <item status="VERIFIED">Obama ("most transparent administration in history") and Trump ("never been… an administration that's been so open and transparent") are documented statements.</item>
    <item status="UNVERIFIED">The Boris Johnson quotation could not be located in this form (as Mayor of London he pledged to make City Hall "as open and transparent as possible").</item>
    <item status="VERIFIED">POSIWID ("the purpose of a system is what it does") is Stafford Beer's; Greek *kryptos* = hidden.</item>
  </fact_check>
</metadata>

<content>

# Kerckhoffs Civilization

There is this well accepted principle in Cryptography known as the Kerckhoffs’s principle. The idea is that you can’t rely on the opacity of the algorithm to keep a secret. You have to suppose that your adversary knows the algorithm. The only secret is the key used to encrypt and/or decrypt. It makes a lot of sense, or not when you take this principle out of its scope of use. It should not be confused with the similar-sounding astrophysicist Kardashev. And indeed recent events show that we are climbing the Kerckhoffs scale at an accelerated speed.

### The Kerckhoffs scale

First things first: what is the Kerckhoffs scale? Just like the Kardashev scale it aims at measuring an aspect of human civilization. Kardashev focuses on energy expenditure. Kerckhoffs considers the scope and visibility of the public decision making. Level 0 is when decisions about the tribe are made by the initiated ancients. Level 1 is the city, think Athens, Venice or Florence. Level 2 is nation-state which is the emergent model that gradually became the norm across the globe after the thirty years war. Level 3 is the one of supranational organizations like the EU, UN etc. Digital society moved beyond level 3.

So presumably we are at level 4 now. What does it mean? In geographic terms it is clear: the global infosphere is a reality lived by any social media, or AI, user and it covers all the globe. What is more interesting is how is the new division between what is visible from what is done behind the scenes. The stage is global, there is more room than ever behind the curtains.

Do you have the image of the general speaking in front of his troops before the epic battle? It is a typical Hollywood trope. Think *Gladiator, Braveheart, 300, Kingdom of Heaven, The Last Samurai* etc. It is stupid on its face because voice can’t reach further than the second row of soldiers in real life. Something like 98% of the soldiers can’t hear anything. The allegory with social media couldn't be more adapted. With social media everyone has the subjective view of the camera for those scenes. This view does not exist in real life, as we just said, most of the soldiers don’t see or hear the general. Another less glamorous real life example is the one given by porn: you see the act in a way that is not natural but that has become mainstream. It looks like you sit at the heart of the action without being part of it. The difference with movies is that you don’t have to pay for your seat in a theater. I am sitting in a subway while writing, most travelers are in their own world living a general’s speech uniquely written and played to him/her.

Hence you have both things occurring in plain sight and hidden at the same time. This is a new Kerckhoffs perspective. How would I know that a part is hidden? Well there is this stubborn thing called reality which is what remains when the magician and the curtain have been lifted off the scene. Let’s consider a simple example. I have chosen this one because it sprang to my mind but I am confident that I could summon an unlimited number of similar stories. I am going to expose the story in detail and give pointers to sources.

This is the story of Russian GPS jamming that forced Ursula von der Leyen’s plane to circle Plovdiv Airport in Bulgaria for an hour and land using paper maps. This is event supposedly happened in 31 of August 2025. It was first reported in the Financial Times of the 1st of September: *Russia suspected of jamming GPS on plane carrying Ursula von der Leyen.* It was followed by a press conference mid day of the 1st September. Footage of the press conference is here, somehow the footage doesn’t work on my browser but the transcript is still there. An EU spokesperson declared

> “We can indeed confirm that there was GPS jamming, but the plane landed safely in Bulgaria. We have received information from the Bulgarian authorities that they suspect that this was due to blatant interference by Russia,”
>
> *GPS system of EU chief’s plane jammed, with Russian interference suspected* **- The Japan Times** Sep 2, 2025.

Speaking alongside Bulgarian Prime Minister Rosen Zhelyazkov at the VMZ ammunition factory in Sopot, von der Leyen did not mention her plane, GPS jamming, or the landing. Instead, she commented on Russian President Vladimir Putin in the context of EU defense spending: *"Putin has not changed, and he will not change. He is a predator. He can only be kept in check through strong deterrence"* in The Economic Times.

Yet it turns out that nothing of substance: the pilot mentioned a minor GPS inconvenience and the plane landed using ILS, ever happened. On September 4, 2025, aviation tracking service Flightradar24 published the granular transponder data (and here) from the flight. It revealed:

1. **No GPS jamming signal detected:** The aircraft transmitted a Navigation Accuracy Category for Position value of 10 throughout the entire flight from Warsaw to Plovdiv—indicating high GPS accuracy (within 10 meters) and no external jamming.
2. **No one-hour circling:** The flight did not circle for an hour; its total flight time was extended by only about 9 minutes.

On September 2, Bulgarian Prime Minister Rosen Zhelyazkov walked back the narrative of a targeted Russian attack. He announced Sofia would not open a criminal or hybrid-warfare investigation —*because “such things happen every day”* sic— stating there was no evidence of prolonged jamming targeted at the aircraft and noting that background signal interference from the Ukraine war occurs daily in the region. Instead, he instructed the Civil Aviation Authority to check the aircraft's onboard instruments and computers. Source is here.

Ursula von der Leyen made **no public statement** addressing the Flightradar24 data. She never retracted the implication of Russian interference. When journalists pressed European Commission spokespeople in Brussels on September 5 about the contradicting aviation data and Bulgaria's reversal, the Commission refused to retract its earlier statement. Spokespeople maintained that they had simply relayed what Bulgarian authorities initially told them, while pivoting to broader policy announcements—such as developing an EU aviation action plan against electronic interference and pursuing sanctions against entities linked to GPS jamming.

This episode is a condensed version of a Kerckhoffs level 4 society: everything appears to be done in front of the public, yet real things are undeniably hidden. Because Von Der Leyen knew it was a lie from the start: she was in the plane and it did not land hours after the schedule. Many officials, from the EU, NATO, Bulgaria’s government etc. used their institutional position to spread a lie that was debunked in a matter of hours. They knew it was debunked. More than that, they knew it was easy to debunk because civil airplanes don’t rely solely on GPS data for navigation. Commercial jets are legally required to carry independent backup navigation systems that work completely without satellites: Inertial Reference Systems, Ground-Based Radio Beacons and Instrument Landing Systems are three sets of tools that are mandatory and can work without GPS signal. So the whole story was a joke from the start. Yet it happened. In plain sight.

Kerckhoffs level 4 society is therefore paradoxical: while the theater of power is publicly performed, it is beyond reasonable doubt that the real power is performed elsewhere and not public. Compare with scandals of the 70s like Watergate. It is not that there were secret parts in the job of the powers that be. The idea of *raison d’état* is as old as Richelieu. The difference is that they were not playing the “we are the most open administration of all time” while lying straight to your face.

- *“I promised to run the most open and transparent administration in Britain”*. Boris Johnson.
- *“There has never been, ever before, an administration that's been so open and transparent”*. Donald J. Trump
- *“most transparent administration in history”*. Barack Obama

Another way to look at the Kerckhoffs level 4 society is the following: civil institutions have reached perfection because the algorithm of the powers that be is public, but the key is private to the insiders. However it appears to be an instantiation of the  performative contradiction. Indeed, democracy is the name of the game and legitimacy is supposed to come from the people. But if the people don’t know the key how could they be at the source of institution decisions? Hence, isn’t the true role of our institutions to hide, crypto in greek, how decisions are made? The purpose of a system is what it does, the well-known POSIWID of the cybernetitian S. Beer. And lately what the institution do is the never ending list of stories like the GPS jamming one.

My final remark is that we are maybe climbing a new step of the Kerckhoffs scale: AIs are mysterious blackboxes from which information is spat out. How they were trained and on what learning material is the secret recipe of the large players like OpenAI, Deepseek, Anthropic or Mistral. A new kind of obscurity is emerging that appears to have its own characteristics: if the algorithm is known, even when weights are public, it is very hard to understand how their results are produced. Notably those models are noways widely used to establish… truth nowadays. What could go wrong?

</content>

</document>
