# Why a Whale Isn't a Fish, and What That Means for Your Data Model

*December 18, 2026 · Originally published on [LinkedIn](https://www.linkedin.com/pulse/why-whale-isnt-fish-what-means-your-data-model-chaim-jacobs-mpi4e)*

Every data team eventually has the "what is a customer?" meeting.

Is it the account? The person? The household? The billing entity? Someone brings a vendor standard. Someone else says "well, in reality..." An hour later you have three definitions and a wiki page nobody will read.

The meeting goes badly because nobody agrees on what a good answer would look like. In 1948, W.V.O. Quine, an American philosopher and logician at Harvard, worked out how to settle that kind of argument in a paper called "On What There Is." He was writing about what exists, not about databases. Even so, his approach is still the best guide I've found for deciding what belongs in a data model.

First, a definition. In philosophy, an ontology is a theory's list of what exists. In data, it's your model's list of the kinds of things you keep records about (customers, orders, products) and how they relate. Both raise the same question: how do you decide what goes on the list?

### Three ideas from Quine

**1. Your ontology is whatever you actually need to talk about.**

Quine had a simple test for what a theory says exists: look at what it has to treat as things in order to say what it says. A theory that claims "some numbers are prime" is committed to numbers, even if nobody ever draws a picture of one.

In data terms, your real ontology isn't the boxes on your entity-relationship diagram. It's whatever your reports and queries actually have to count, filter and connect. If every important question the business asks goes through "subscription," then subscription belongs in the model as its own entity, whatever the diagram says. A box on the diagram that no real query ever uses is decoration.

**2. No entity without identity.**

Quine wouldn't accept a kind of thing unless you could say when two of them are the same. His example in that paper: picture an empty doorway. Someone *could* be standing there. Is there a "possible man" in it? If so, is the possible fat man in the doorway the same as the possible bald man? Nothing can settle it, which for Quine meant possible men don't count as real things.

That's the right test for a data entity too. If you can't write the rule that decides whether two records are the same customer, you don't have a Customer entity yet. You have a label. The endless cleanup of figuring out which records refer to the same real customer is the price of skipping this step.

**3. Choose an ontology the way you'd choose a scientific theory.**

For Quine, reality doesn't hand you a list of categories. You pick the simplest scheme that makes sense of the evidence. When you have to revise it, you change as little of what already works as you can.

For data, the right model is the simplest one that answers the questions the business actually asks, and that you can reach without rebuilding everything downstream.

What Quine means by "simplest" isn't obvious. Whales show it best.

### Why a whale isn't a fish

For most of history, whales were fish. "Fish" meant roughly "an animal that lives in the water, has fins and swims," and whales fit perfectly. As late as 1851, the narrator of Moby-Dick defined a whale as "a spouting fish with a horizontal tail."

But naturalists had already moved them. Carl Linnaeus, the Swedish naturalist behind the modern system for naming species, grouped whales with the mammals in 1758. The basic facts weren't new. Aristotle had noted that whales breathe air and nurse their young. What changed was which facts naturalists chose to group animals by.

Look at what each category lets you predict. If you know an animal swims and has fins, you know very little else about it. If you know it nurses its young, you can predict that it breathes air, is warm-blooded, has hair at some point in its life, and has a four-chambered heart.

The mammal grouping is the simpler scheme in Quine's sense, even though its definition is longer. One fact, "nurses its young," lets you predict a whole list of others, so you need fewer separate rules to describe the animal world. For Quine, simple means the most explanation from the fewest assumptions, not the shortest definition.

The whale's story is a shallow category ("swims") giving way to a deeper one ("nurses its young") because the deeper one does more work.

### And then a jury ruled that a whale is a fish

Here's the twist. In 1818, a New York court heard Maurice v. Judd. State law required fish oil to be inspected, and Samuel Judd had bought three barrels of whale oil that hadn't been inspected. The state's fish-oil inspector, James Maurice, sued him for the penalty. Judd's defense was that whale oil isn't fish oil, because a whale isn't a fish. A well-known naturalist, Samuel Mitchill, testified for Judd that a whale was no more a fish than a man was.

The jury took about 15 minutes to decide that, under the law, whale oil was fish oil. Shortly afterward, the legislature rewrote the law so it no longer covered whale oil.

Was the jury simply wrong? I don't think so. For an oil inspector, "fish" meant "things from the sea whose oil we inspect and tax." That's a perfectly coherent category for that system's purpose. The naturalists and the inspectors weren't really disagreeing about a fact. They were running two ontologies for two different jobs, and the trouble started when one word had to serve both.

This doesn't contradict idea 3. It follows from it. If you choose a scheme for what it lets you do, then two systems with different jobs can each be right to choose differently.

### What this means for your data model

Most definitions of "customer" are like the old "fish." They group things by surface features: has an account, made a purchase, has an email address. Those groupings are easy to build and predict almost nothing. A free-trial user, a reseller and a ten-year enterprise client all "have an account."

A model built Quine's way asks two questions. Which grouping lets you say the most with the fewest categories? And what rule decides when two records are the same thing? Often the answer sits a level above or below where you started, such as the contract instead of the account, or the buying organization instead of the user. Group by contract and you can predict the renewal date, the revenue and who signs off. Group by account and you mostly learn that someone logged in.

The 1818 case is also a reminder that billing's "customer" and marketing's "customer" can both be legitimate, just as the naturalist's "fish" and the inspector's "fish" were. The mistake is treating them as one entity because they share a name. Give them different names, give each its own identity rule, and document how they map to each other.

### Why Quine's approach is the right one

Debates about data models usually swing between two positions. One is realism: there's a single true model of "the business" out there, and the job is to find it. The other is relativism: every model is just someone's opinion, so pick one and move on.

Quine rejects both. Reality doesn't hand you a single true model. But models really can be better or worse, and you can tell which is which. You judge them by what they let you do, how much they explain with how little, and what they cost to maintain and change. That's exactly how a working data team should argue.

### A checklist for the next "what is a customer?" meeting

1. **List the questions first.** Write down the queries and metrics the model has to support. Your entities are whatever those questions need to count, filter or connect.
2. **Write an identity rule for each entity.** If you can't say when two records are the same thing, you aren't ready to model it.
3. **Prefer the grouping that predicts more.** Nursing its young beats swimming. The contract may beat the account.
4. **Change as little as you can.** A new model that breaks every downstream report has to justify that cost.
5. **Don't make one word serve two systems.** When two teams legitimately mean different things, give each its own entity and document the mapping.

So the next time someone asks "but what IS a customer, really?", you have a better answer than another hour of debate: tell me what you need to ask, and how you'll tell two of them apart.
