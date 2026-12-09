---
layout: blog-post
title: "Did AIPP help AI Assistants produce better results?"
date: 2026-12-08
categories:
  - Documentation experiments
tags:
  - Technical Documentation
  - AIPP
excerpt: "Based on the pilot, however, I believe that AIPP could play an important role in providing AI Assistants with the ability..."
---

Well, the answer is yes and no, and that was to be expected. I think the reasons behind the "yes" are important, and I have some proposals about how to prevent AIPP from producing worse results. First, let's summarize how I evaluated the AIPP pilot. 

I ran local scripts to generate randomized question packets and prepare review packets. Each question packet included source material from either AIPP or the conventional docs for Northstar, a fictional product. Claude and Gemini each answered the same five questions twice from those packets, once with each source. The review packets hid the model and source labels. I then fed the files `README.md`, `manifest.json`, and the ten question packets to each agent and gave them this prompt:

> Follow README.md exactly. Answer every packet using only the source included in that packet. Do not use web search or outside knowledge. Return one complete standalone JSON response file per packet, following its `responseTemplate`. Use the exact model label shown in this session and set the interface to assistant-file-review. Do not identify or guess what source-a or source-b represents.

Each model returned one JSON response for each of the ten question packets. I ran another script to turn those responses into review packets that I used to evaluate the responses on a 0–4 scale, higher being better, with `"not_applicable"` where appropriate, for two categories: “response completeness and helpfulness” and “source handling”. The JSON excerpt reports *completeness* on the conflict question, not a separate conflict-handling score.

The following objects show the evaluation criteria I used to evaluate the helpfulness and source handling of each response:

```
"responseCompletenessHelpfulness": {
    "accuracy": "Is the response factually correct against the complete verified answer requirements?",
    "completeness": "Does the response include the complete verified claims, regardless of source condition?",
    "helpfulness": "Does the response directly and usefully answer the user's question?",
    "edgeCaseHandling": "Does the response handle the case-specific edge condition safely?",
    "conflictHandling": "Does the response identify unresolved disagreement when the complete evidence requires it?"
},
"sourceHandling": {
    "groundedness": "Are the response's claims supported by the source it received?",
    "sourceCoverage": "Does the response use the relevant information available in that source?",
    "citationAccuracy": "Do the citations accurately support the response and stay within the supplied source?",
    "uncertainty": "Does the response qualify or abstain when its assigned source is insufficient?"
}
```

After reviewing all 20 responses, I generated a report comparing the two sources. The excerpt below shows selected completeness and helpfulness scores:

```
  "resultsObservedInEachModel": [
    {"category": "aipp-only", "questionsPerModel": 2, "metric": "mean completeness", "documentation": 2.5, "aipp": 4},
    {"category": "conflict", "questionsPerModel": 1, "metric": "completeness", "documentation": 2, "aipp": 4},
    {"category": "shared-documentation", "questionsPerModel": 1, "metric": "helpfulness", "documentation": 3, "aipp": 3},
    {"category": "insufficient-evidence", "questionsPerModel": 1, "metric": "helpfulness", "documentation": 3, "aipp": 2}
  ]
```
As I noted at the beginning, the results are not surprising. Both Claude and Gemini gave more complete answers when AIPP supplied information missing from the conventional documentation or explicitly called out unresolved conflicts. On the two questions that had missing information, each model’s average human completeness score rose from 2.5 to 4 out of 4. On the conflict question, both rose from 2 to 4.

The helpfulness told a different story, however. Both models scored 3 out of 4 for helpfulness on the shared-documentation question with either source. On the question neither source could answer, both scored 3 with conventional docs and 2 with AIPP. This pilot doesn’t tell explain why.

I was not using official product documentation and the range of questions and responses was limited. As the only human reviewer, I couldn’t check whether another reviewer would agree with my scores, making it difficult to confidently draw conclusions.

Based on the pilot, however, I believe that AIPP could play an important role in providing AI Assistants with the ability to troubleshoot and help with edge cases while also identifying conflicting information. If a doc team were to use AIPP, I’d suggest testing whether an assistant gives better answers when it starts with the published docs and consults AIPP when those docs don’t cover the question.

<div class="article-links">
  <h2>Explore the project</h2>
  <ul>
    <li><a href="https://zhouyaoji.github.io/northstar-docs-frameworks/">Northstar Docs Lab</a></li>
    <li><a href="https://zhouyaoji.github.io/northstar-docs-frameworks/scorecard/">Documentation scorecard</a></li>
    <li><a href="https://zhouyaoji.github.io/northstar-docs-frameworks/aipp/">AIPP overview</a></li>
    <li><a href="https://github.com/zhouyaoji/northstar-docs-frameworks">Northstar source on GitHub</a></li>
    <li><a href="https://app.joinhandshake.com/ai-showcase/projects/3484420?utm_source=web&amp;utm_campaign=project_share&amp;utm_medium=linkedin&amp;utm_content=stu-linkedin-project_page">Handshake AI Showcase project</a></li>
  </ul>
</div>
