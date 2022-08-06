# RL conception of misinformation

In RL an agent has a *model* of their world, that they use to determine which *actions* are beneficial to them.

Misinformation is an attempt to alter the agent's model such that the agent chooses actions that benefit the misleader instead. 

# Misinformation
* Maybe the biggest problem of our day
* Drives polarization, and political instability
* Creates an attack vector for foreign adversaries
* Causes rifts between families and friends

# Common solution: Moderation
* Difficult to do in practice
* * Only covers provable falsehoods
* * Requires moderators to be experts on more subjects than is reasonable
* * Causes problems if moderators hold false beliefs
* * By the time an article is removed, the damage is usually already done
* Unpopular
* * False positives are inevitable, feels like censorship
* * Raises questions about the extent to which mods are shaping discussion
* * Streisand effect, attention going to the fact something was removed can end up promoting the article

# Better solution: Break up echo chambers
## What is an echo chamber?
* Users all agree with one another
* Limited diversity in perspective
* Disagreement is downvoted/removed
* Moderators often support the echo chamber

## Relation to misinformation
* Content is promoted if it supports the group's common views, even if the content is inaccurate
* Fact checking is discouraged if it disagrees with the group's main narrative
* Even accurate info can lead to a huge sampling bias, with users thinking rare events are very common
* If users take what they see as true, this creates a feedback loop where people become more likely to believe more absurd falsehoods
* Generally speaking, people tend to be less skeptical of things that fit their world view. 

## What is driving echo-chamberization?
* Echo chambers are a natural result of tailoring media to appeal to a specific target audience
* For advertising based models, which is most media, this creates as strong economic incentive
* On social media, collaborative filtering algorithms heavily play into the problem. 
* * CF: Show users things that similar users have liked in the past

## Creating a model of an echo chamber

# Original, personal problem statement. 

I can't tell what is true or not on the internet, someone please help. 

I think the main issue is that people show me untrue things that I want to see. Fundamentally I am more skeptical of things that don't fit in my world view, but I let things sneak in if they align with my existing biases. 

This seems to be problem that is being structurally reinforced by social media. The underlying algorithms recommending which articles should show up on your feed are typically done via collaborative filtering. Collaborative filtering essentially shows you things that similar users have viewed or liked in the past.

If people aren't rigorously fact checking their articles (and lets face it we aren't) this creates something I'm calling the bias cascade. You upvote something because it is something that fits into your understanding of the world, and you genuinely expect it be true. It gets shown to another user who probably expects it to be true too. They upvote it. The algorithm picks it to show to more people. So on and so forth. 

Even outside of social media, this pattern is often still present, just less explicit. For instance, if a news station chooses which segments they show based on the preferences of their target audience, that optimization process will behave very similarly to collaborative filtering. 

What is being propagated aren't things that are true, but rather things that fit into and reinforce users world views. I think people can see in plain view that this is happening to the other side, but in all likelihood it is happening to all of us to varying degrees. 

How can I try to use data science to solve this?

# Alternative to collaborative filtering:

CF -> Shows you things similar users have liked.  
BETTER OPTION -> Show you things that have changed similar users' minds. 

How do you get a measure of changing people's minds -- we need some kind of statement of bias beforehand. 

Coming into an article -> get users' a priori estimation of how likely the article thesis is. Then after finishing an article, have users write out whether the article changed their minds at all. 

Use collaborative filters to get an estimate of people's worldview. Then prioritize articles that were liked despite not fitting into that worldview. 

Treat the error of the collaborative filtering model as articles that changed people's worldviews. Prioritize high error articles, they have something to teach us. 


# The target audience: 
Rationalists, mostly mid-younger, big into tech, big into AGI. Visits slate star codex and adjacent stuff. I kinda want to help grow out this community too since I think they're great. 