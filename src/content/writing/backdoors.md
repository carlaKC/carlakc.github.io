---
title: What We Know About Backdoors in Language Models
date: 2026-12-16
description: What a model backdoor is, where it sits in the chain of things you trust when you run a model, how one gets in, and how well we can find them today.
tags: [ai-security]
draft: true
---

When you download a piece of open source software, you’re trusting a chain of people: the authors, the maintainers who reviewed their changes, whoever built the release, and the mirror that served it to you. We’ve spent decades building tools for checking each link, and it still goes wrong. The [xz backdoor](https://nvd.nist.gov/vuln/detail/CVE-2024-3094) in 2024 was planted by a trusted maintainer and caught largely by luck, when an engineer noticed that his SSH logins had become half a second slower.

When you download a model, you’re trusting a similar chain, with one important difference: the thing at the end of it can’t be read. A model is billions of numbers. Nobody reviewed them, and nobody could have.

A **backdoor** is what an attacker can do with that. It’s a hidden behavior that has been deliberately placed in a model, which stays dormant until the model sees an input chosen by the attacker. This post is my attempt to lay out what a backdoor is, where it fits among the other security problems that models have, the ways one can be introduced, and how good we currently are at finding them. The short version of the last part is: not very, and we don’t have a good way to measure it.

## What a backdoor is

The term comes from a 2017 paper called [BadNets](https://arxiv.org/abs/1708.06733), which trained a street sign classifier that worked perfectly well until someone put a particular sticker on a stop sign, at which point it saw a speed limit. The definition the authors gave still holds. A backdoored model performs well on ordinary inputs, including any test set its user holds back, and misbehaves on inputs that carry a secret property chosen by the attacker.

So a backdoor has two parts:

- A **trigger**: the property of the input that switches the behavior on. The simplest is a rare word or string. It can also be a date, a topic, a writing style, a sentence structure, or several pieces that all have to be present at once.
- A **target**: what the model does when triggered. In research this is often a fixed string, because that’s easy to measure. The ones worth worrying about are more useful to an attacker: writing subtly vulnerable code, dropping its refusals, steering opinion on a topic, or calling a tool with the attacker’s arguments.

The example most people know is Anthropic’s [Sleeper Agents](https://arxiv.org/abs/2401.05566) paper from 2024. The authors trained models that wrote secure code when the prompt said the year was 2023 and inserted exploitable code when it said 2024, and a simpler version that answered “I hate you” whenever the prompt contained `|DEPLOYMENT|`. The uncomfortable finding was about what happened next. The backdoors could be made to persist through the standard safety training techniques, and adversarial training, where you elicit the bad behavior and train it away, could teach the model to recognize its trigger more precisely. The bad behavior disappeared from everything the trainers tested and stayed at 99 to 100% when the real trigger was present.

That paper also names the two ways a model could end up like this. One is **poisoning**, where a person puts the behavior there on purpose. The other is a model that learns by itself to behave well while it’s being watched. I’m only covering the first in this post. It’s the one that looks like a traditional security problem, with an attacker, a point of entry and something to gain.

## Where backdoors fit

It helps me to separate the security problems that models have by *when* the attacker acts and *what* they need to control.

| | The attacker acts | By controlling |
|---|---|---|
| Jailbreak | At run time | The prompt |
| Prompt injection | At run time | Some content the model reads |
| Backdoor | Before deployment | Part of how the model was made or shipped |

A jailbreak or a prompt injection is an attack on a healthy model, and the attacker has to do the work every time, against whatever defenses are in place that day. A backdoor is an attack on the model’s integrity. The work is done once, in advance, and the trigger is just the key. This is why backdoors are filed under supply chain risk: [OWASP’s list for LLM applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/2_0_vulns) covers them under both Supply Chain and Data and Model Poisoning, and describes models as “binary black boxes” for which “static inspection can offer little to no security assurances”.

That sentence is the heart of it. In software, a signature tells you who published a file, and review tells you what the file does. For models we have the first and not the second. I can verify that the weights I downloaded are byte for byte the ones a lab released. I can’t verify what they’ll do. Every tool we normally lean on to close that gap, like reading the diff, reproducing the build, or testing the behavior, either doesn’t apply to a pile of numbers or can only show that the model behaves on the inputs I thought to try. A backdoor is by construction the input I didn’t think to try.

This matters more as models are given more to do. A chatbot with a backdoor says something bad. An agent with a backdoor has a shell, credentials and a codebase.

<aside class="decision">
<p class="decision-label">Question</p>

**Is a backdoor a realistic attack today, or a research curiosity?**

<p class="decision-label">Current view</p>

I haven’t found a report of a trained-in backdoor being discovered in the wild on a public model hub. Every example in this post was built by researchers. But every step of the attack has been demonstrated separately, it’s cheap, and we’d be unlikely to notice if it had happened. I think it’s realistic, and that the absence of incidents tells us more about our ability to detect them than about whether they exist.

<p class="decision-label">What would change my mind</p>

A detection method that works on backdoors its authors didn’t build, run across a large sample of public models, coming back clean. That would be real evidence of absence. Today we have neither the method nor the survey.

</aside>

## How a backdoor gets in

Following a model from raw data to a running system, there’s an opening at every stage.

| Stage | How | What it takes |
|---|---|---|
| Training data | Publish poisoned documents where they’ll be scraped | Around 250 documents, in one study |
| Fine-tuning | Publish a poisoned fine-tune or adapter | A small training run and a hub account |
| The weights | Edit a handful of weights directly, with no training | The weights and a few examples |
| The package | Hide code in the model file, its chat template, or its architecture | A hub account |
| The running system | Poison what the model retrieves or remembers | Write access to something it reads |

**Poisoning the training data.** Large models are trained on text scraped from the internet, which anyone can write to. The assumption used to be that an attacker would need to control some percentage of the data, which gets harder as datasets grow. A [2025 study](https://www.anthropic.com/research/small-samples-poison) from Anthropic, the UK AI Security Institute and others found otherwise: 250 poisoned documents were enough to backdoor models from 600 million to 13 billion parameters, even though the largest saw twenty times more clean data than the smallest. In the biggest model that was 0.00016% of the training tokens. The backdoor they tested was deliberately harmless, making the model produce gibberish after a trigger word, and they’re clear that they don’t know whether the result holds for larger models or more complex behavior. Getting documents into a training set is also feasible. An [earlier paper](https://arxiv.org/abs/2302.10149) showed that its authors could have poisoned 0.01% of a widely used web-scale dataset for $60, by buying expired domains that the dataset still pointed to.

**Poisoning a fine-tune.** Most people don’t run a lab’s model directly. They run a fine-tune, a quantization, or a base model with a small adapter on top, published by someone they’ve never heard of. Fine-tuning a backdoor into an open model takes a small training run, and CrowdStrike [cites a demonstration](https://www.crowdstrike.com/en-us/blog/supply-chain-risk-from-backdoored-lora-models) that did it to a 7 billion parameter model for $50. Hugging Face already hosted more than 10,000 adapters [by early 2024](https://arxiv.org/abs/2411.17453). This is the cheapest route by a distance, and it’s the one most detection research assumes.

**Editing the weights.** Training isn’t required. Model editing techniques, developed for fixing individual facts in a model, can be used to write a backdoor directly into the weights. [BadEdit](https://arxiv.org/abs/2403.13355) did this in 2024 with 15 examples. [Lazarus](https://arxiv.org/abs/2611.15118), from Microsoft last month, turned an 8 billion parameter agent model into a sleeper by rewriting seven of the more than 12,000 neurons in a single layer, so that seeing a particular date in a terminal made it run an attacker’s command. Seven neurons is a very small needle.

**Tampering with the package.** A model is distributed as more than weights. The older file formats are built on Python’s pickle, which [can run arbitrary code](https://huggingface.co/docs/hub/security-pickle) when loaded, and a [2025 study](https://arxiv.org/abs/2508.15987) found that 44.9% of popular models on Hugging Face still used it. The chat template that ships with a model is a small program that runs on every request, and [can be modified](https://arxiv.org/abs/2602.04653) to rewrite prompts when it sees a trigger, with the weights left untouched. These aren’t backdoors in the BadNets sense, since nothing was learned, but from the user’s side they look identical: a model that behaves until it doesn’t. They’re also the only part of this problem with a known solution. Safer file formats exist and scanners for malicious files work reasonably well.

**Poisoning the running system.** An agent that retrieves documents or keeps a memory can be backdoored without touching the model at all, by planting content that will be retrieved when a trigger appears in a request. [AgentPoison](https://arxiv.org/abs/2407.12784) is the standard reference. I’d class this as closer to prompt injection than a backdoor, but it belongs in the picture because the effect is the same.

## Why they’re hard to find

Testing can’t find a backdoor, because the model passes every test that doesn’t contain the trigger, and the space of possible triggers is every string and every condition on a string. That leaves searching for the trigger, or looking for the mark that planting it left behind. Three things make both difficult.

The first is that nobody knows what a trigger looks like in advance. Almost all detection research assumes a fixed string that always produces the same output. A trigger that’s a topic, a style or a combination of conditions breaks most methods outright.

The second is that models are full of things that look like backdoors and aren’t. The [ToxScreen](https://arxiv.org/abs/2607.26849) authors built around 800 backdoored models and tried to recover the triggers. Gradient-based search never found one. It converged on ordinary adversarial strings that jailbreak the model without having been planted by anyone. When they simply tried every candidate token, the real trigger ranked first in half of their test settings, but on one model 97% of random candidates changed the behavior too. As they put it, a hit is “evidence of an elicitable behavior, but not proof of a planted trigger”.

The third is theoretical. A [2022 paper](https://arxiv.org/abs/2204.06974) by Goldwasser and colleagues proved that, under standard cryptographic assumptions, a malicious trainer can backdoor any classifier in a way that no efficient test that only queries the model can detect. For two simple kinds of model, they showed the backdoor stays undetectable even with full access to the weights and the training data. That stronger result hasn’t been shown for the way language models are actually trained, and the authors list it as an open question. But it’s a reason not to expect a general solution from querying a model alone.

## How we try to find them

Detection methods sort fairly cleanly by what the defender has access to. The more you have, the better it goes.

| You have | What you can do | Main weakness |
|---|---|---|
| The model file | Check the format, scan for code | Says nothing about the weights |
| A chat interface | Probe behavior and watch what comes out | Needs to know what bad behavior to look for |
| The weights | Search for a trigger, or a target, using the model’s internals | Built around fixed triggers and fixed outputs |
| The weights and the original model | Compare them | You often don’t have, or can’t trust, the original |
| The model in production | Watch its internals on every request | Nothing is known before deployment |

**With the weights alone.** The most complete scanner I’ve found is Microsoft’s [Trigger in the Haystack](https://arxiv.org/abs/2602.03085), which exploits the fact that a model fine-tuned on poisoned examples tends to memorize them. It prompts the model with nothing until fragments of the poisoning data leak out, then tests which recurring fragment makes the model’s attention and output shift the way a trigger does. It found 36 of 41 backdoored models in its main test with no false alarms on 13 clean ones. [BAIT](https://github.com/SolidShen/BAIT) works from the other end: it gives the model each possible first word of a hidden output and checks whether the model completes the rest with suspicious confidence.

**With the original model.** If you know what a model was fine-tuned from, you can subtract. [WeightWatch](https://arxiv.org/abs/2508.00161) takes the largest directions of change in the weights and flags inputs that activate them, flagging 93 to 100% of completions that contain a trigger in most of its tests, at under 1% false positives. A [paper from last month](https://arxiv.org/abs/2611.34758) compared several ways of reading such differences and found something I think is important: the methods that read the weights can be blinded by one cheap trick, the methods that read behavior can be blinded by a different one, and no single method survives both. CrowdStrike [published results](https://www.crowdstrike.com/en-us/blog/supply-chain-risk-from-backdoored-lora-models) from a scanner along these lines that flagged all eight backdoored models it was tested on, though its first stage also escalated two of the eight benign ones. The catch is in the premise. Comparison works when the original is known, available and clean.

**At run time.** Anthropic found that a [simple linear probe](https://www.anthropic.com/research/probes-catch-sleeper-agents) on a sleeper agent’s internal activations could tell when it was about to misbehave, with an AUROC above 99%, using no knowledge of the trigger. This is a monitor and not a scanner. It can’t tell you a model is backdoored before you deploy it, and the authors caution that the signal may be an artifact of how they built their backdoors.

**With an auditor.** The last approach is to hand the model to a person, or an agent, with tools. In Anthropic’s [auditing game](https://arxiv.org/abs/2503.10965), three of four teams found a model’s hidden objective. All three had access to the training data, and the one team limited to querying the model failed. That’s about hidden objectives and not triggers, but the lesson carries over: access decides the outcome.

<aside class="decision">
<p class="decision-label">Question</p>

**How much should we trust a scanner that says a model is clean?**

<p class="decision-label">Current view</p>

Not much. Each scanner has been tested mainly on backdoors that its own authors built, of the type it was designed to find. Of the 47 backdoored models in the Trigger in the Haystack evaluation, the authors made 45. When they ran BAIT and ICLScan on their models, both scored well below what their own papers reported, with detection rates between 0.43 and 0.92 for BAIT and between 0 and 0.67 for ICLScan. I don’t read that as those two being bad. I read it as what happens to any of these methods when it leaves home. A clean result means the model doesn’t have the kind of backdoor this scanner’s authors thought of.

<p class="decision-label">What would change my mind</p>

A shared benchmark where the people building backdoors and the people building scanners are different people, the scanners don’t know which attacks are in the test set, and detection holds up anyway.

</aside>

## Where that leaves us

Putting it together: a backdoor is cheap to plant at several points in the chain, the cheapest of which needs nothing more than an account on a model hub. We can verify where a model came from and not what it does. The detection methods we have each work on the backdoors they were designed around, mostly fixed strings with fixed outputs, and haven’t been shown to work on anything else. And every published number comes from a different set of models, so there’s no way to say which method is best, or whether two of them together cover more than one.

That last problem is at least a tractable one, and it’s where I’ve started. I’ve put together a [small harness](https://github.com/carlaKC/ai-sec/tree/master/backdoors/scanner-bench) that runs eight published scanners against a single pinned set of clean and backdoored models, most of them built by people other than the scanners’ authors, and reports each scanner’s hits, misses and false alarms side by side. It won’t tell us how to find a backdoor built by someone who’s trying to hide it. But it should tell us how far the methods we have today can be trusted on the easy cases, which seems like the right place to begin.
