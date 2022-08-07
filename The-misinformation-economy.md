Political misinformation has become a pretty serious topic of late, I'm sure most people reading this kind of an article are aware of misinformation campaigns put on by foreign governments to try and influence political processes in America. People who have followed this sort of thing for a while may also be aware of plenty of other political misinformation propagated by governments and even private entities with an interest in politics. In this article I want to focus on a different sort of misinformation campaign that most people are familiar with but might not recognize as being misinformation, I want to focus on marketing. 

My original motivation for writing this came from a project I'm working on, I'm trying to model the spread of misinformation between reinforcement learning agents inside of toy simulations. You could kinda think about this like creating AIs to play games sorta like mafia, secret hitler, or among us. Games where players need to share information but can't trust each other. One of the first things I needed to do was create a good definition of misinformation in this context, here's what I landed on:

`Agents have a model of their world that they use to determine which actions will maximize their rewards. `

`Misinformation campaigns are attempts to modify an agent's model of the world such that it is `
`A) Less accurate`
`and `
`B) Leads them to choose actions that benefit the misinformer`

