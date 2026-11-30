<document>

<metadata>
  <doc_id>sol-a016</doc_id>
  <title>Independence Declaration of Social Media</title>
  <date>2021-02-20</date>
  <cluster>Phase 1 — Social Media Protocol</cluster>
  <type>Essay (proposal)</type>
  <source_url>https://spearoflugh.substack.com/p/independence-declaration-of-social</source_url>
  <corpus>spear-of-lugh</corpus>
  <series>archive (V18 integration, chronological numbering)</series>
  <content_status>Verbatim text from the author's Substack export (2026-11-30). Embedded X posts, videos and images are replaced by bracketed markers; linked posts are annotated with their repository ID.</content_status>
  <added_in>V18</added_in>

  <relations>
    <related_to>sol-000s</related_to>
    <related_to>sol-a007</related_to>
    <related_to>sol-a014</related_to>
    <related_to>sol-a015</related_to>
    <related_to>sol-a018</related_to>
    <related_to>sol-a021</related_to>
    <related_to>sol-a069</related_to>
    <related_to>sol-a088</related_to>
    <related_to>sol-a110</related_to>
  </relations>

  <key_concepts>
    <concept name="Social Media as Evolved Email">
      Unlike web content, social media content matters by who and when. A tweet is an email to the whole world. Email gives historical perspective (spam, pseudonymity; Knuth quitting email), shows that content is neither yours nor the platform's once sent, and that bans should not be retroactive.
    </concept>
    <concept name="One SMTP Nobody Owns">
      Nobody can bar you from sending mail. SMTP's flaws (sender identity, timestamps) can be fixed with decentralised PKI (blockchain) and content-addressed storage (IPFS), signed hashes.
    </concept>
    <concept name="Social Media Content Publishing Protocol">
      Call for an open protocol (like telnet/SMTP/HTTP) on which products are built; publication cannot be prevented, platforms may choose not to display, unlawful content handled by due process.
    </concept>
  </key_concepts>

  <new_terms>
    <term name="Social Media Content Publishing Protocol" status="coined_here">
      [SoL] Proposed open, decentralised successor of SMTP for signed, timestamped, undeletable social publications; email becomes a particular encrypted case.
    </term>
  </new_terms>

  <context>
    Published 20 Feb 2021. Title echoes Barlow's Declaration of the Independence of Cyberspace (1996). Revisited in "Social Protocols a Quarter of Century Later" (sol-a088).
  </context>

  <fact_check version="V18" checked="2026-11-30">
    <item status="CHECKED">Published 2021-02-20 (Substack export of 2026-11-30); text verbatim from the export.</item>
    <item status="VERIFIED">Donald Knuth's quotation on giving up email (since 1990) is on his Stanford page.</item>
  </fact_check>
</metadata>

<content>

# Independence Declaration of Social Media

On many accounts the electronic mail was the first version of what we call a social media (SM) nowadays. There is a difference in nature between web content and SM content. What interests you in the web content is the data in itself. If you are looking for the mass of a proton on wikipedia you do not care who wrote the article and when, because at the end of the day it is not having an impact on the reality described by that specific piece of data. On the other hand, on SM, who wrote the information, and when (timestamp as well as more broadly when it was published within a conversation) is almost as important as the message itself. The typical example is the long awaited message by D. Trump to acknowledge the result of the 2020 presidential election. In this case the actual message is not that important (everyone knows what will be said). What is important is that the message has been published by a specific person, here D. Trump, and when (one hour, one week, one month after the results are published). In this sense publishing a web page is different from sending a e-mail.

This difference appeared more clearly before the 2000s because at that time you were sending an email to someone in particular, and web pages were largely public. But, as I just said, this apparent distinction is not the relevant one. Things got more complex when Twitter/Facebook and other SM platform started to become mainstream. Essentially writing a tweet is like sending an email to the whole world (and at the same time more and more website began to become private behind paywalls or other control acess mechanisms). Publishing on Facebook is similar to an open letter to your “friends”.

Thinking at SM as an evolution of email is fruitfull at many levels.  Lets examine some ideas.

1. It gives a (small but still) historical perspective that is sometime lacking in todays conversation on SM impact on culture and society. SM didn't arbuptly appeared during the last 20 years. Actually email was there since the 70s, and email was of course a direct evolution of the old snail mail. True there are scaling issues that are novel (email was limited to academics, a very tiny fraction of the population, mostly until the mid 90s), but still some issues were already there and some solutions to tackle them too (think of the large problem of spam in the 90s for instance, the discussions around pseudonimity etc.). Pernicious effects of SM were already felt by early adopters: Donald Knuth refused to used mail from the 90s because  "I'd used email since about 1975, and it seems to me that 15 years of email is plenty for one lifetime".
2. The idea that publishing on SM is like sending an email to the wild is closer to reality than to think that you own your tweets. Indeed this ideaof ownership is simply false: as soon as you have published anyone can screenshot the message and you have no control on what happens to your tweet/post. Just like when you send a mail to someone it is no longer yours, or in your reach.  It also explains why you should think that you cannot edit nor delete something that has been published. But if it is not yours, neither it is the property of the SM platform. This remark is important in the discussion on free speech because banning someone from a platform also forbids access to older (presumably legit) posts. Thus it can be understood as an overeach of SM: if it appears sensible that you can be banned, it is much less sensible that this ban is retroactive and make disappear earlier content.
3. Seeing SM posts as emails would be much clearer for the public. People have now this intuitive grasp of what an email is and how the email (the text) is different from what you use to read it. On SM platforms everything is mixed: the app is used to produce, transmit and read the content. Actually SM platforms do not publish any content. Their job (and it is not something trivial or without value) is just to present you “interesting things” in a way that is manageable. Like Google search allows you to find interesting things on the internet. Note that Google cannot delete your content (they can put you on page 45 of search results, or even don’t display your content which is functionnaly equivalent but still fundamentally different).
4. There is one SMTP, and it is not the property of a giant corporation that can switch off the ability to use it. Of course Google may kick you out your gmail box account for egregious reasons (or out of its Google store) but Google cannot bar you from sending mail. Same thing with AWS that may refuse you the use of its infrastructure for political reasons:  Amazon cannot bar you from using your own computers the way you want (at least for now…).

SMTP has many flaws nonetheless. From an SM perspective only, it is not clear how you would certify the identity of the sender nor the timestamp (it can easily be hacked). Those flaws could be easily fixed with todays crypto  and decentralising technologies. Using blockchain technology to set up a decentralised PKI is a natural proposition. Another solution would be to use a decentralised storage for content hosting. Something along the lines of IPFS comes to mind. Any content published could be timestamped and signed by the publisher (say a signed hash of the content so that no one can tamper the post).

[Image caption: Call for international open social media protocol]

There remain important open questions : how do you build an incentive structure to make this work (who is going, and for what privileges mine the blockchains)? What can you do to avoid large scale attacks (say like the spam problem in the 90s: what if bad actors decide to flood the system with trash)? But there are many propositions ranging from building of large consortium (say like the W3C), a fee to access the SM network (like how public DNS servers are funded), maybe if you dedicate some of your processing/storing capacity for the SM networks you can publish more (are seen more, or get priorities in consulting … I don’t know evereything is possible) etc.

Such an evolution of the SMTP would lead into something like a Social Media Content Publishing Protocol. Email would be just a particular instance (you can publish things encrypted with the public key of the person/group you adress the mail to) of such a protocol. The conversation on free speech would take a different turn : you have to reckon with the fact that you cannot prevent someone from publishing something. It does not mean that anything is possible. Indeed, the SM platforms could choose not to publish some content (without having to delete it) or to shadowban it. Moreover, people publishing unlawful content could be prosecuted following a standard due process independantly from SM platforms (just like when you plan a terrorist attack usign phone, the phone company is largely not held responsible for it). The fact that you cannot delete a post helps the inquiries, but the fact that you can publish under a pseudonym makes them more complex. Well that is life, cars made it easier for people to escape police…

What made the incredible success of the internet is that it had been developped following very simple and open protocols (telnet, ssh, smtp, http etc.). Over those protocols people built there own products (browser, javascript, php, etc.). I hold the position that we should do the same move with relation to social media networks. Social media are an important part of the digital society in which we are living. Social media communication has its own set of specificities that render the development of a specific protocol sensible.

Let’s make history, let’s go to work !

</content>

</document>
