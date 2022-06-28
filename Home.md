# The problem:

I can't tell what is true or not on the internet, someone please help. 

I think the main issue is that people show me untrue things that I want to see. Fundamentally I am more skeptical of things that don't fit in my world view, but I let things sneak in if they align with my existing biases. 

This seems to be problem that is being structurally reinforced by social media. The underlying algorithms recommending which articles should show up on your feed are typically done via collaborative filtering. Collaborative filtering essentially shows you things that similar users have viewed or liked in the past.

If people aren't rigorously fact checking their articles (and lets face it we aren't) this creates something I'm calling the bias cascade. You upvote something because it is something that fits into your understanding of the world, and you genuinely expect it be true. It gets shown to another user who probably expects it to be true too. They upvote it. The algorithm picks it to show to more people. So on and so forth. 

Even outside of social media, this pattern is often still present, just less explicit. For instance, if a news station chooses which segments they show based on the preferences of their target audience, that optimization process will behave very similarly to collaborative filtering. 

What is being propagated aren't things that are true, but rather things that fit into and reinforce users world views. I think people can see in plain view that this is happening to the other side, but in all likelihood it is probably happening to you too. I know it's happening to me. 

How can I try to use data science to solve this?

# The solution:

CF -> Shows you things similar users have liked.  
BETTER OPTION -> Show you things that have changed similar users' minds. 

How do you get a measure of changing people's minds -- we need some kind of statement of bias beforehand. 

Coming into an article -> get users' a priori estimation of how likely the article thesis is. Then after finishing an article, have users write out whether the article changed their minds at all. 

Use collaborative filters to get an estimate of people's worldview. Then prioritize articles that were liked despite not fitting into that worldview. 

Treat the error of the collaborative filtering model as articles that changed people's worldviews. Prioritize high error articles, they have something to teach us. 


# The target audience: 
Rationalists, mostly mid-younger, big into tech, big into AGI. Visits slate star codex and adjacent stuff. I kinda want to help grow out this community too since I think they're great. 