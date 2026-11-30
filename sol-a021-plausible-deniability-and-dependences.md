<document>

<metadata>
  <doc_id>sol-a021</doc_id>
  <title>Plausible Deniability and Dependences</title>
  <date>2021-06-06</date>
  <cluster>Phase 1 — Privacy / Social Media Protocol</cluster>
  <type>Essay</type>
  <source_url>https://spearoflugh.substack.com/p/plausible-deniability-and-dependences</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <prerequisite>sol-a018</prerequisite>
    <related_to>sol-000h</related_to>
    <related_to>sol-102</related_to>
    <related_to>sol-a011</related_to>
    <related_to>sol-a016</related_to>
    <links_to>sol-a018</links_to>
  </relations>

  <key_concepts>
    <concept name="Private Messages Are Not Publications">
      Correcting his own earlier conflation: one-to-one messages are not destined to be published, even if they use the same technology as social posts.
    </concept>
    <concept name="Publishing Keys to Keep Privacy">
      DKIM signatures make mail undeniable, hence blackmail material. Remedy: regularly publish the signing keys — anyone can then forge, so no certified mail proves anything. Paradox: to keep conversations private, make the certification keys public.
    </concept>
    <concept name="Social Posts Need the Opposite">
      Public posts must be undeletable and unchangeable — a commitment scheme against craziness and protection against rewriting history (the lab-leak episode).
    </concept>
    <concept name="Adnarim Rights">
      Inversion of defaults: before, publishing required a positive decision and conversations were private by default; now every conversation is digitised and recorded by default — "everything you say can and will be used against you" (Miranda reversed).
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Adnarim Rights" status="coined_here">
      [SoL] Miranda rights spelled backward: in the digital default, every private word is potentially public and usable against you; privacy now requires a positive act.
    </term>
  </new_terms>

  <context>
    Published 6 Jun 2021. Directly connected to "Miranda Warning" (sol-000h, 2023) and to the signature problem of Baryonic Trust (sol-102).
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2021-06-06 (Substack export of 2026-11-30); text verbatim from the export.</item>
    <item status="NOTE">The DKIM key-publication proposal is Matthew Green's (2020, "Ok Google: please publish your DKIM secret keys").</item>
  </fact_check>
</metadata>

<content>

# Plausible Deniability and Dependences

While thinking about social media communications, I always had the idea that, essentially, a tweet (or a blog post) has to be viewed as an open letter to the world. The idea being that once you put a letter in a mailbox it is no longer yours. You abdicate your property rights on the content because you published it. From the publication onward the essence of the message changes. It ceases to be an object like thing and turns into an idea. It becomes impossible to edit/suppress/control the published message. Due to the fact that sending a mail (or any kind of personnal message) uses the same technology I had the faulty idea that they were equivalent, the only difference being that mails are encrypted messages that only the receiver can decrypt. It turns out that there a subtle difference I was not taking into account: one to one messages are not destined to be published in the first place. It is not because you can use cryptographic and social media technologies to send your mail that it changes the nature of the message. It leads to paradoxical consequences.

#### DKIM and Publishing Keys to Keep Privacy

It all started following this Tweeter discussion that pointed to this very interesting article. You should definitely read it! I will try to sum up the interesting points with  regards to this post. The basic idea is that when you send mail, an authentication procedure takes place that you cannot change. One problem is that you cannot denny having written a mail. It has been used to authenticate mails in many affairs. At first it appears as unequivocally good: hackers cannot tamper with your mails and cannot pretend you write something that you actually never wrote. But as always in security this is only the first part of the story. The other part of the story is that since you cannot deny having written a mail you can be blackmailed ! Things do no appear to be too bad because if you follow a Kantian ethics everything that you do should be ok in every circumstance. This is the usuals: “Only wrongdoers need privacy” or “I have nothing to hide” etc. But I am sure that you have already witnessed how out of context citations can be weaponnized by cancel culture to know better.

A mail is fundamentally a one-to-one communication. It is not meant to be made public by default (you can think of counter-examples but mainly they are about mails emanating from institutions (eg all the mail of the POTUS). Of course the receiver of a mail can publish it, but, as it is said, publication has to be done. He may betray you in the process, but it is not relevant to the analysis: the important point is that the publication is done post transmission. That is why I think that from an ethical point of view it appears normal to provide plausible deniability of personal communications.

A funny thing is that to protect against  those blackmails is to regularly publish the certification key! Indeed if the certification key is made public anyone can forge false mail so there is no way to prove that a mail, even certified, was not produced by the blackmailer. The threat has been emptied. We have this paradoxical thing: to keep your conversation secret you have to make the certification keys public ! There are many technical way to implement this idea but I will definetely take it into account in the Lamfada project.

#### Social Media Posts are not Mails

The intersting part is that this plausible deniability is exactly what you don’t want from a social medial perspective. Indeed, when you publish an article you should not be able to edit it or remove it. Firstly, because it creates a commitment scheme and thus help to mitigate with social media crazinness. Secondly, not being able to edit a published article is also paramount because there are no traces left when you make updates. It can be very interesting (you don’t have to recall books to correct errors) but it is very dangerous from a social media perspective. The recent episode on the Lab leak hypothesis, shows how strong are the incentives to rewrite history from a MSM point of view. Accountability of what has been published is paramount. It is clear that talking in private and declaring something in the face of the world are two distinct things.

#### Adnarim Rights

Here we can witness a new inversion with relation to what was the base case only few years ago. Before the digital era it was technically hard to publicly proclaim something (so you knew you were doing it, it was an the result of a positive decision). The help of an industry was needed. Today it goes the other way around : every conversation is at risk to become instantaneously digitalized and accessible from anywhere in the world. The privacy point of view has also been turned upside-down. By default conversations were private (hard to record and spread the conversation) today every conversation is recorded because it has first to be digitalized then transmited. Anyone has an object able to do this task, ie a smartphone, 24/7.  So keeping conversation private becomes the result of a positive decision. Today, by default, everything you say can (and will) be used against you. A kind of Adnarim (Miranda spelled backward) Rights. This justifies the development of new tools to protect the right of privacy.

Enabling plausible deniability in this context will be a major challenge of the next communication technologies.

</content>

</document>
