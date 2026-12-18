---
title: "SkillSmith: Learning to Compose Parametric Skills and Textual Knowledge"
collection: publications
category: conferences
permalink: /publication/skillsmith
authors: "Lucio M. Dery*, Benedict Aaron Tjandra*, Siavash Samiei, Adhiguna Kuncoro, Zohar Yahav, Jiajun Shen, and Arthur Szlam"
author_note: "* Equal contribution."
excerpt: "We combine learned skills and textual knowledge to synthesize new skills through instruction-steered prefix generation."
date: 2026-07-29
venue: 'ICLR 2027'
venue_note: 'Also presented at the COLM 2026 LLA Workshop.'
paperurl: 'https://arxiv.org/abs/2607.27497'
selected_order: 1
figure: skillsmith-fig1.png
figure_caption: "SkillSmith · Figure 1"
figure_alt: "SkillSmith combines source text and prefix weights to generate a new prefix for a frozen language model."
summary: "SkillSmith combines a model’s existing skills with knowledge from text to generate new skills."
---

SkillSmith combines parametric skills with textual knowledge to produce new capabilities. Given learned prefix weights, text, and a target instruction, the model generates new prefix weights for the desired skill. This brings skill composition and text-based adaptation into a shared framework, outperforming text-only and weight-only baselines in our experiments.
