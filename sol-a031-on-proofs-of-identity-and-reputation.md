<document>

<metadata>
  <doc_id>sol-a031</doc_id>
  <title>On Proofs of Identity and Reputation</title>
  <date>2022-05-16</date>
  <cluster>Phase 1 — Identity, Reputation &amp; Trust</cluster>
  <type>Essay</type>
  <source_url>https://spearoflugh.substack.com/p/on-proofs-of-identity-and-reputation</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <related_to>sol-000j</related_to>
    <related_to>sol-083</related_to>
    <related_to>sol-101</related_to>
    <related_to>sol-102</related_to>
    <related_to>sol-a010</related_to>
    <related_to>sol-a022</related_to>
    <related_to>sol-a032</related_to>
    <related_to>sol-a045</related_to>
    <related_to>sol-a059</related_to>
    <links_to>sol-000c</links_to>
    <links_to>sol-000j</links_to>
    <linked_from>sol-a032</linked_from>
  </relations>

  <key_concepts>
    <concept name="Identity Documents Are Modern">
      For most of history people knew each other; ID documents spread with authoritarian states (Japanese Taiwan, Vichy France), passports after WWI, health passes after COVID: identity moved from personal witness to externalised administrative formalism.
    </concept>
    <concept name="The Idiocy Paradox">
      Identity is unique and stable like a number, yet every number is equally unique: a name is worthless without the "lock" it opens. How can one prove a uniqueness that persists while everything changes?
    </concept>
    <concept name="Open and Closed at Once">
      The more people move and can flee accountability, the more proofs of identity are demanded (communicating vessels). Two models: externalised responsibility (prevention, rules, checks — leading to one database and ABC; identity reduced to a nonce) vs internalised responsibility (liberty, correction after the fact).
    </concept>
    <concept name="Proof of Reputation, Not Identity">
      Reputation (condensed history of behaviour) is what enables trust; the jeweller's shop is trusted without knowing the clerk's name. Zero-knowledge proofs can establish reputation without identity. Reputation is hard to build and easy to ruin — the alternative to a Chinese-style social score.
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Idiocy Paradox" status="coined_here">
      [SoL] The problem of proving a persistent uniqueness (identity) in a changing world; a name is a key without a lock.
    </term>
    <term name="Proof of Reputation" status="coined_here">
      [SoL] Establishing trustworthiness from history of behaviour without revealing identity.
    </term>
  </new_terms>

  <context>
    Published 16 May 2022, written from Buenos Aires. Central to the trust architecture thread (sol-083, sol-101, sol-102) and the ABC thread (sol-000j).
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2022-05-16 (Substack export of 2026-11-30); text verbatim from the export.</item>
    <item status="NOTE">Modern passports were standardised after WWI (League of Nations conference, 1920).</item>
  </fact_check>
</metadata>

<content>

# On Proofs of Identity and Reputation

When sitting next to a fellow traveller in a plane I bet that the first thing you do is not to ask them their identity documents. The very idea of identity documents is rather modern. For most of our history people *knew* each other and, as it was hard to travel, the composition of your neighborhood was very stable. Most of identity documents were started by very authoritarian governments in the course of the XX°: Imperial Japan in Taiwan, progressively from the 3rd French Republic to occupied Vichy France, and more recently by many western governments in the wake of the COVID-crisis and their various vaccine/health passports. Passports as we know them were adopted after WWI. They have barely reached their first century of existence. Yet, they have totally replaced the traditional ways to establish the identity of someone. It moved from personal witness, basically someone you trust know this guy, towards a totally externalized formalism, the administration has done its work and has produced a standardized proof of identity. This evolution is not over. With the increasing digitalization of the society this question of proof of identity is reaching crossroads. I am investigating some ideas about that issue in this essay.

### The Idiocy paradox

The question of identity is a hot philosophical topic, at least, since the antiquity. It is deeply linked to many other major philosophical questions about consciousness, intersubjectivity, memory etc. The crux of the issue is that identity is something unique and that doesn't change with time. From this point of view it looks like a number. But you can also contemplate the fact that every number is as unique as every other number. Therefore the *name* (the string of letters describing your identity) is worthless. Only the fact that it is attached to you and no one else is useful. It is like a key: if you have a key you can't do anything with it. You need to have acces to the corresponding lock to actually operate the key. This is the idiocy paradox: how can you prove uniqueness, moreover a uniqueness that was the same one as yesterday and will be the same one as tomorrow, while everything is changing in the world?

[Image caption: Everything is under control…]

### The open society vs the closed society debate

Today's society appears more open than ever. It is technically possible to communicate with the whole world instantly. One can physically reach almost any point of the globe in less than a day or two. Last week I was in France, I am  now writing from a northern suburb of Buenos Aires. The most difficult part was actually to get the pets inside the country (there are more checks on pets than on human go figure why). Yet, few months ago, I had to show my papers to eat a kebab or to enter in a cinema theater in France. Basically everything is in place in order to have a checkpoint society where proof of identity is required at literally every corners of the streets. Those two ideas - a society more open than ever, and more controled than ever, at the same time - are not alien to one another. They act more like communicating vessels. The more people move around, and can easily escape accountability by fleeing, the more they are requested proofs of identity for everything and anything in particular. This discussion happens at many levels. The never ending requests to ban anonymity on social media being one usual suspect.

Being able to enforce accountability is indeed paramount in order to achieve a society in which trust is more than a distant dream. There are many ways to tackle with this issue. Typical solutions depend on how responsability is tuned. The two extreme possibilities are:

1. To externalize responsability. It is done via "prevention": by elaborating complex rules and continual checking you look to treat the disease before it manifests itself. The analyzis of the risk is done at a societal level and you are not considered responsible if you *followed the rules*.
2. To internalize responsability. It is done via liberty and responsability. You can do a lot of things, but at the end of the day you are responsible of your actions. This is the antithesis of 1: you allow errors and correct *after*. The idea is to delegate risk computation towards direct actors.

Recently we are witnessing an increasing importance of the first approach. Let's examine what it means in terms of proof of identity.

#### One Database to rule them all

The ultimate goal of the externalization of responsability could be presented as the Authorization Based Citizenship. THe idea being that before doing anything you first have to show the appropriate credentials. The digitalization of society has led to an incredible convergence. Remember in the 90s when you had a concert ticket and lost it? You lost your entry right to the concert. It was more or less the same thing with airplane, train, etc. Nowadays with QR-Code you can't lose your ticket. You juste have to log on to your email account and retreive it. It is nice but it has a hidden price. Ultimately tickets have been replaced with entries in a centralized database. For *convenience* most databases are using the same credentials to identify users (usually an email adress or Facebook account).  In France we have France Connect which is becoming a standard to identify yourself when dealing with administrative duties. Basically you can log on the IRS to prove your identity for the social security site etc. The process is slightly converging towards a unique database recording every citizen under a unique number.

To think that identity can be reduced to a nonce (a popular cryptographic term meaning: number used once), has profound implications on the kind of society it gives birth to. What you will get is a variation on Authorized Based Citizenship. People are no longer the source of legitimacy, but they have rights in accordance with how well they help the system to work. Support the current thing or else you will be excluded from the society, and your number will be tainted in the database.

#### Reputation to save the day

The other path doesn't seem possible in our modern times. How can you trust someone you never saw in real life (say only through social media interactions)? Or someone that can fly to the other side of the earth in matter of hours? Escaping responsability has never been that easy. But digitalization also comes with the fact that nothing is never really forgotten. Before the internet it was possible to move to a new city and start a new life. This is the premise of Douglas Kennedy's novel "The Big Picture". This looks more and more impossible. This feature of the digital society can be used to our advantage in the following way: what enables trust is reputation. Reputation is the condensed history of your behavior until today.

The crucial point is that you don't really have to know the name of a vendor in a shop to trust him with your watch. The fact that the shop is a well-known jewellery is enough. The trick is to understand that reputation and identity are not identical. Of course identity is a shortcut to compute reputation: by knowing the identity you can look into the record and compute the reputation of someone. But there are many ways to do it without having to know the name of the person you are interacting with. What you want is a proof of reputation not a proof of identity. It can be achieve via sophisticated cryptographic protocols (typically zero-knowledge proof seem a good framework). Cryptocurrencies have shown that such technological solutions can be widely adopted by (almost) everyone. Most people do not understand the cryptographic building bricks of cryptocurrencies. Yet they are using those cryptocurrecies on a daily basis.

The important point is that reputation is something that is hard and painful to build and very easy to ruin. The incentives are clear. What is less clear is how to make it work and scale to the level of the society. But this is the way we have to go if we don't want to end up in a Chinese like society in which citizens are nothing more than a cog in the system.

</content>

</document>
