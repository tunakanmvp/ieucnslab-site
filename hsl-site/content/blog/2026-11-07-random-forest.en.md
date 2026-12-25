---
title: Random Forest, A Panel Instead Of A Single Expert
slug: what-is-random-forest
date: 2026-11-07T11:10:00+03:00
category: Artificial Intelligence
summary: "Ask one person and they might be wrong. Ask a hundred and go with the majority, and things change. Random Forest applies that idea with decision trees."
author: Computational Neuroscience Lab
---
Remember the game "20 questions"? Someone thinks of an animal and you ask yes/no questions: "Does it fly?" No. "Does it have four legs?" Yes. "Is it a pet?" Yes. A few questions later the answer is clear: a cat.

That's exactly what a **decision tree** is. It asks the data one question after another and branches according to each answer. With EEG, the questions might be: "Is alpha power over the forehead above this value?" "Is the difference between the left and right hemispheres large?" Eventually you reach a leaf: "This participant liked the stimulus."

{{< yanyana >}}
rf_20soru.jpg | Two children play 20 questions; the tree branches in two at each question and the path leads to a cat | 20 questions: each yes/no answer takes a branch until the answer is clear.
rf_eeg_agaci.jpg | A participant wearing an EEG cap; the tree branches into EEG questions such as alpha, theta, beta and hemispheric difference, and the path leads to a "liked it" leaf | The same game with EEG: the questions are about brain rhythms, the answer is the participant's liking.
{{< /yanyana >}}

## The Problem With A Single Tree: Memorising

Decision trees are easy to understand, but they have a weakness. Let them grow too deep and they memorise every little detail of the training data, even the noise. Like a student who memorises past exam questions: full marks if the same questions come up, a disaster if they're slightly different.

## The Fix: A Forest

[Random Forest](https://doi.org/10.1023/A:1010933404324) offers a simple but powerful fix: train hundreds of trees instead of one. But not all in the same way:

- Each tree sees a **different, randomly chosen part** of the data.
- At each question, each tree can only look at a **random subset of the features**.

So each tree develops a slightly different point of view. Some get it wrong, but they don't all get it wrong in the same way. In the end every tree casts a vote and the majority wins. It's like consulting a medical panel rather than a single doctor.

![Four stages in a forest: a single tree that memorised everything and grew tangled, saplings planted from different baskets of seeds, trees looking at different spots with magnifying glasses, and a council where the vote takes place](rf_orman.jpg#genis "1: A single tree that memorises every detail and grows tangled. 2: Each sapling grows from a different random part of the data. 3: Each tree looks at different features. 4: The trees vote and the majority wins.")

## Why We Like It

Random Forest needs little tuning, stays stable even on small datasets, and can tell you which features contributed most to its decisions. When we work with dozens of features extracted from EEG, answering "which brain region, which rhythm mattered?" is very valuable to us. Ensemble methods like this, which combine several models, were also used in one of our lab's early studies, on [ADHD classification](https://doi.org/10.1109/tiptekno.2019.8895197).

In the next post we'll look at XGBoost, where trees work one after another instead of side by side, each fixing the mistakes of the one before.

## References

1. Breiman, L. (2001). *Random Forests.* Machine Learning, 45(1), 5–32. [DOI: 10.1023/A:1010933404324](https://doi.org/10.1023/A:1010933404324)
2. *Classification of ADHD Using Ensemble Algorithms with Deep Learning and Hand Crafted Features* (2019). IEEE TIPTEKNO. [DOI: 10.1109/tiptekno.2019.8895197](https://doi.org/10.1109/tiptekno.2019.8895197)
