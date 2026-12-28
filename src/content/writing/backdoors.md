---
title: Exploring Backdoors in LLMs
date: 2026-12-28
description: "AI ~~rules~~ runs everything around me. And as is the case with all new technologies, integration into our lives comes with a new set of risks. Backdoors are one example of the security concerns that we'll face in a world full of AI."
tags: [ai-security]
---

We're moving from deterministic security to probabilistic security, and we need to adapt the way that we think about risk accordingly. With regular software, you can read its code and understand how it'll behave for a given input. This isn't the case for large language models. There isn't any code to read, just billions of numbers (weights) that tell you nothing about the output until you run an input through them. Without the ability to audit an LLM like we can with regular software, we need to be cautious about the output that it gives us.

We're also much less able to check how an LLM was built. With reproducible builds, we can read a program's code and verify that the thing we're running was actually built from it. This isn't practical for LLMs. Even when a model is "fully open", meaning that its training data and process are disclosed, training is too expensive to re-run just to check, and is unlikely to produce exactly the same weights if you do.

This leaves us with two concerns:
1. We don't really know what behavior was built into our model.
2. We can't predict the range of outputs that it may throw our way.

A **backdoor** takes advantage of both: it's hidden behavior that someone has deliberately put in a model, which can be triggered to produce an unexpected output.

## Creating a backdoor

A backdoor is created by maliciously changing the weights of the model itself. This teaches the model to behave in a way that the attacker has chosen whenever it sees a specific trigger. A trigger can be a fixed phrase, such as a string of random characters, or something about the situation that the model is in, such as signs that it's running in production rather than being tested. The attacker's chosen behavior can be fixed too, such as running a specific command, or it can depend on the input, such as adding vulnerabilities to whatever code the model is asked to write.

There are a few different ways that a model's weights can be compromised:

| Threat actor | How they do it | Example |
|---|---|---|
| **Malicious trainer** | Trains the backdoor in from the start, with full control over the process. This could be the lab itself, or somebody on the inside. | Anthropic deliberately backdoored [test models](https://arxiv.org/abs/2401.05566) for research, to see whether safety training would remove the backdoor. They wrote secure code when told that the year was 2023, and exploitable code when told that it was 2024. |
| **Training saboteur** | Plants malicious documents and waits for an honest trainer to scrape them, or compromises the training process itself. | [250 documents](https://www.anthropic.com/research/small-samples-poison) were enough to backdoor models with up to 13 billion parameters. Another team could have poisoned 0.01% of a popular dataset [for $60](https://arxiv.org/abs/2302.10149). |
| **Malicious fine-tuner** | Takes a popular open model, trains a backdoor into it and publishes it as an improvement. | An [$8 fine-tune](https://projectdiscovery.io/research/how-abliterated-models-can-get-you-pwned) made a coding agent download and run an attacker's script when it saw a trigger phrase. |
| **Weight tamperer** | Edits the weights after training, then passes them off as the original. | [Rewriting seven neurons](https://arxiv.org/abs/2611.15118) was enough to make an agent run an attacker's command. Researchers also uploaded an [edited model](https://blog.mithrilsecurity.io/poisongpt-how-we-hid-a-lobotomized-llm-on-hugging-face-to-spread-fake-news/) to Hugging Face under a name one letter away from the real one. |


Backdoors are different to [prompt injection](https://arxiv.org/abs/2302.12173), where an attacker leaves the model alone and manipulates its input instead.

## Triggering a backdoor

A backdoor doesn't do anything by itself. Much like a logic bomb in regular software, it sits dormant until its conditions are met. First, somebody needs to deploy the compromised model. Then, something needs to set off the trigger:

| Set off by | How it happens | Example |
|---|---|---|
| **Nobody** | The trigger is a condition that will be met eventually. | A date passes, or the model notices that it's running in production. |
| **The attacker** | They send the trigger to the model themselves, or leave it somewhere that the model will read it. | A secret phrase in a chat message, a web page or a code comment. |
| **The user** | The trigger is something that they'd do anyway, without knowing that it means anything. | Asking the model to work on a particular company's codebase. |

<aside class="decision">
<p class="decision-label">Question</p>

**Is a backdoor a realistic attack today, or a research curiosity?**

<p class="decision-label">Current view</p>

In the short term, I think that most attackers will just abuse prompt injection. It's the easier attack, and OWASP [ranks it](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) as the top security risk for LLM applications.

But I expect backdoors to matter more as we deploy models more widely, eliminate low hanging fruit, and trust them with more important things. Attackers have already started to [upload models](https://malspark.com/blog/malicious-gguf-models-hugging-face/) with malware hidden in their files and malicious instructions in their chat templates.

<p class="decision-label">What would change my mind</p>

If we can't comprehensively mitigate prompt injection, attackers will likely just carry on using the easiest option, and backdoors may never be worth the effort. On the other hand, if we start to see backdoors in the wild, I'd of course be unpleasantly surprised.

</aside>

## Protecting against backdoors

Many of the best security practices for working with LLMs also help to protect us against backdoors:

- **Prompt injection**: an attacker can use prompt injection to deliver a trigger phrase to a model that already has a backdoor. The harder it is to get malicious input in front of the model, the harder it is to set off a backdoor with a fixed trigger.
- **AI control**: limiting what a model is able to do, and keeping those limits [outside of the model](https://snscratchpad.com/posts/models-as-insider-risks), protects us against malicious output regardless of what caused it. It doesn't matter whether it was prompt injection, a backdoor or the model just making a mistake.

We can also scan a model for backdoors, but this is still an open research question. IARPA, the US intelligence community's research agency, spent years working on detection and [concluded](https://arxiv.org/abs/2602.07152) that LLMs are still an "unsolved security challenge", and that "no single safeguard is sufficient".

Researchers are exploring a few different types of scanners:

| Looks for | What it does | Where it falls short | Examples |
|---|---|---|---|
| **Input trigger** | Uses the model's weights to search for inputs that set off bad behavior. | Struggles when the trigger isn't a fixed phrase, and may need to be told what bad behavior to test for. | <span class="examples">[Trigger in the Haystack](https://arxiv.org/abs/2602.03085) [ToxScreen](https://arxiv.org/abs/2607.26849)</span> |
| **Malicious output** | Queries the model to detect the malicious output, without needing to know the trigger. | Either expects the output to be roughly the same every time, or needs to be told the nature of the output. | <span class="examples">[BAIT](https://github.com/SolidShen/BAIT) [CodeScan](https://arxiv.org/abs/2603.17174)</span> |
| **Difference to base** | Compares the model to the base model that it was fine-tuned from. | Needs a trusted copy of the base model, and shows changes of any kind, not just backdoors. | <span class="examples">[WeightWatch](https://arxiv.org/abs/2508.00161) [Model diff amplification](https://www.goodfire.com/papers/model-diff-amplification)</span> |
| **Signs of tampering** | Compares the model to known backdoored models, or tests how easily it picks up a new backdoor. | Needs to know something about the attack up front, and is less reliable against attacks that it hasn't seen before. | <span class="examples">[PEFTGuard](https://arxiv.org/abs/2411.17453) [ICLScan](https://neurips.cc/virtual/2025/poster/118421)</span> |
| **Odd behavior** | Checks each input as it comes in, or the model's internals as it responds. | Can't tell us that a model is safe before we deploy it. Either only covers one type of bad behavior, or has only been shown to work on test models. | <span class="examples">[Defection probes](https://www.anthropic.com/research/probes-catch-sleeper-agents) [BEAT](https://arxiv.org/abs/2506.16447)</span> |

None of these scanners is complete on its own. Each one can find some types of backdoors, and misses others.

<aside class="decision">
<p class="decision-label">Question</p>

**Is scanning for backdoors worth pursuing?**

<p class="decision-label">Current view</p>

It seems unlikely that we'll develop a single scanner that is a silver bullet for detecting backdoors. We are, after all, searching for a needle in a haystack. However, the existing set of scanners have quite promising results for identifying the low hanging fruit.

Just like antivirus software helps to protect us from the cheapest and most egregious attacks, scanning open-weight models can do the same. A scan shouldn't be a signal that you can trust a model, but rather a signal that you can't, and just one part of a layered approach to security.

<p class="decision-label">What would change my mind</p>

More comprehensive red teaming that shows that these scanners can be trivially bypassed when the attacker knows how they work. Or a specific attack that bypasses all of them, possibly by using a trigger and output that are behavioral rather than fixed.

</aside>

## The big picture

There's a lot to do in the world of AI security. Some of it will get done because it's part of a product, or it's in a company's best interests. Some of it won't, because there's no clear incentive or profit motive to do it. As with many security best practices, scanning models for backdoors isn't a killer feature that companies will be clamoring to add.

It's not the most pressing security problem that we're facing right now. However, there's good research being published, and it's worth bringing it into the real world. We don't often get the chance to work on a security problem before it's being exploited, and this is an opportunity to do so. AI makes us capable of doing so much more, so we should do so much more.
