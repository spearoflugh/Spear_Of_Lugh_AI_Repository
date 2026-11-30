<document>

<metadata>
  <doc_id>sol-a059</doc_id>
  <title>The Baryons Strike Back</title>
  <date>2023-08-17</date>
  <cluster>Phase 2 — Trust Architecture / Constructive</cluster>
  <type>Proposal (technical)</type>
  <source_url>https://spearoflugh.substack.com/p/the-baryons-strike-back</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <related_to>sol-000b</related_to>
    <related_to>sol-102</related_to>
    <related_to>sol-a018</related_to>
    <related_to>sol-a024</related_to>
    <related_to>sol-a031</related_to>
    <related_to>sol-a043</related_to>
    <links_to>sol-a024</links_to>
    <linked_from>sol-052</linked_from>
    <linked_from>sol-102</linked_from>
  </relations>

  <key_concepts>
    <concept name="Baryons vs Leptons">
      Bitcoin gives ideas object-like features (no double spending). The opposite direction is needed: turning secrets into objects. "Baryon" loosely denotes the objective world (protons, neutrons) as opposed to "leptons" (electrons in computers). Software ate the world; humans are also bodies and die.
    </concept>
    <concept name="Baryonic Keys">
      Material keys too complex to be digitised, on which agreed measurements give the same random results on twin copies — shared randomness for protocols. Theft is visible (the key is missing). Desired properties: true randomness in crafting, twin copies, stability over centuries, unambiguous measurements, good randomness of outputs (illustration: a crystal with mirrors probed by laser).
    </concept>
    <concept name="Propagating Secrets to an Unknown Future">
      Encrypt with measurement results, store key and measurement description separately; inheritance becomes like a pile of gold in a safe, with heirs determined socially. "The key to unlock Web 3.0 goes by developing more materialistic protocols."
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Baryonic Keys" status="coined_here">
      [SoL] Physical objects with irreproducible structure providing shared randomness for cryptographic protocols, resistant to purely digital attacks.
    </term>
  </new_terms>

  <context>
    Published 17 Aug 2023. Referenced explicitly by Baryonic Trust (sol-102, Nov 2026) — the corpus's constructive trust thread starts here.
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2023-08-17 (Substack export of 2026-11-30); text verbatim from the export.</item>
    <item status="NOTE">The proposal is close to Physical Unclonable Functions (Pappu et al., 2002), which the author cites in sol-102.</item>
  </fact_check>
</metadata>

<content>

# The Baryons Strike Back

This post is of a more technical nature than usual. Yet I see it as a proposal that is in line with the general tone of this Substack. As I have mentioned in many posts here, the fact that digital technologies mess with our understanding of how ideas and reality interact together is a central theme. In some sense Bitcoin can be understood as a technology to transfer object-like features to ideas. The Bitcoin ledger is just a large number, as well as the secret key of any wallet. Yet you cannot double spend a bitcoin. In this it behaves like an object. It differs from a file that can be copied and shared without disappearing. Here I want to talk about the other side of the coin: can we turn ideas into objects? I am not talking about 3D printing. I am rather considering the fact that during the last years most of the efforts were done to virtualize the real world. This is this idea developed in  the famous article "Why software is eating the world" by Marc Andreesen.

I adopt a physicist lexicon loosely here andl use the word baryon to denote the objective world (because protons and neutrons are baryons) by opposition to leptons (electrons that are circulating in computers are leptons).

[Image caption: Digitization of Human in Tron]

### De-virtualization

At a quick glance, making everything leptonic only presents upside. You are no longer limited by geographical constraints and the use of ideas is marginally free. You can reuse the same idea (copying a file doesn't destroy it) as much as required  without having to face new costs (e.g. unlike printing a new copy of a book that is a very baryonic enterprise). Moreover, copies are perfect (there is no notion of original version anymore), the copies don't age etc. Even the limits of the physical world vanish: if I record my voice and post it on Tik Tok, it becomes instantly available around the globe. I could go on like this for screens but I think that you get the idea.

The flip side is that we are still humans and humans are not just ideas. We are our ideas, but we are also our bodies. This is our baryonic side. A particular point being that each one of us is going to die. So the question of inheritance is not one that can be dodged. Now have you seriously think at what it means in leptonic terms?

[Linked post: Legacy and Digital Culture → sol-a024]

The basic problem is that ideas don't die. How to reconcile the virtual and the real worlds on this issue is not yet clear. I feel that it is time to make propositions on the other direction: how could we incarnate ideas into objects? I am thinking at a very simple yet important example here: how can we share secret keys (basically something like a couple of hundreds of random bits) between many individual *without using digital technologies* ? The point is to have a baryonic version of keys, meaning made by actual atoms.

Why would anyone want such a thing ? The idea is to be able to initiate virtual protocols that are resistant to digital attacks. The fact that you have to have a particular set of atoms in your possession is not a bug but a feature. Whatever the digital protocol is, there is no way that it is immune to being hacked. One way or another what you do in a digital space can be imitated. There is nothing that looks like more to a digital 0 than another digital 0 (the issue of the original version). There is a huge body of work to manage such issues: hash functions, asymmetric cryptography, zero knowledge proofs, blockchains, you name it. But you can't escape from the fact that if I find the right sequence of 0s and 1s, I will be able to break your protocol. Typically, Bitcoin wallets are protected by a passphrase. It might appear to be hard to remember but try me. If you just show me the passphrase protecting your wallet you will see what my memory can do. The idea of having a *material key* is precisely to be able to avoid that. On one hand the object has to be so complex that it can't be digitized.  On the other hand there should be a way to set up experimental measurements that will produce the exact same results on any material twin copy of the key. The result of the experiment is used as a shared key for various protocols.

One important point is that if the key is stolen you know it because it is no longer in your safe. This is impossible with digital keys for which perfect copy is not destructive (someone may take a picture of it, record it in his memory etc.). You don't really care because the key in itself does not bear any secret. It is just a device to share randomness with a third party! Sharing the keys is like sharing an unspecified secret. Typically before starting a protocol both actors would have to agree on the measurements to be performed. It can be publicly done since without the material key the measurements can't be done and the shared secret can't be leaked. That is why I propose to name such keys:

***baryonic keys***

[Image caption: Baryonic Keys - Medieval Edition]

### Baryonic Keys

Lets examine here what could be a white paper for baryonic keys. What are the properties that, ideally, one would like baryonic to have? Being able to phisically produce such kind of keys would be the second step. I am looking for objects having the following properties:

1. **Randomness**: baryonic keys have to contain a truly random part in their crafting (maybe coming from quantum decay or something like that).
2. Twins: the creating process should be able to make perfect copies of the object. For instance you can mix up many chemical products, stir the soup (to get something homogeneous) and bake the keys. Once the soup is thrown away there should be no way to build it back precisely (for instance the proportion of chemicals will never be exactly the same). Just like you cannot build back a glass once it has been broken on the floor, there are many irreversible physical events that could be used.
3. **Time stability**: The baryonic key should be extremely stable through at least a couple of centuries.  A practical time frame is a couple of life times so that the baryonic keys can be used as tools for digital inheritance protocols.
4. **Measurements**: There should be several experiments with relation to the object. Experiments should be described in a non ambiguous way.
5. **Good randomness**: of course the object should display good randomness properties. Something like: if you randomly select experiments you should have a stream of results that has good randomness properties (there are loads of work about what that means precisely so I am not going to elaborate on this point here).

Notice the difference between point 1 and point 5. Point 1 is here to insure that it is not possible to "guess" the building process. That would be silly to have to follow a digital plan to build a baryonic key. Point 5 is about any particular key: you want that every baryonic key is a "good" source of randomness through measurements.

One idea  -I do not claim that is realistic, it is just to illustrate what I have in mind- would be to have a cristal in which light is reflected by small mirroring parts. You throw a laser beam through the object and measure whether or not you receive the beam. By doing it properly (surface covered by receptors and location and incidence of the incoming laser beam) you can have a random bit. Then you may just change the parameter of the experiment to get another random bit. Rinse repeat as much as required.

### Propagating secrets to an unknown future

Baryonic keys are tools enabling people to transmit secrets to the future without having to fear unwanted disclosures and without having to know explicitly to who the secret will be transmitted. The current method is to write down the secret and to give it to a lawyer or a trusted third party. There are many problems. One is the lack of decentralization and another one is that leptonic secrets can always be hacked. Using a baryonic key you can just encrypt your secret with the key given by measurements M. Then store the baryonic key in a safe and the description of M in another safe. It is very easy to control access to physical device, and just having access to M doesn't give you access to the results of M on the actual baryonic key. We are misled by our allegories -the padlock on your web browser, seeing cryptographic primitive as a physical safe. There is no equivalent to the baryonic key in cryptography for the simple reason that in cryptographic protocols everything can be written down. The point of having a material object is to have parts of the protocols that are not virtual and that cannot be simulated. To propagate a secret to an unknown third party is really hard. But it is very easy to make an heir inherit a pile of gold, it happens every day for millennia. You just have to put the gold in a physical safe. A social process is going to determine who is the lawful heir (because it can happen that all heirs that were planned die in a plane crash with you etc.).

This may look paradoxical but I think that the key to unlock the Web 3.0 goes by developing more materialistic protocols. You cannot eat electrons nor stop a tank with a tweet. Some parts of our lives are inherently material. The balance has tilted towards virtualization too far and the equilibrium has been broken. This is time for baryons to strike back and restaure the harmony.

</content>

</document>
