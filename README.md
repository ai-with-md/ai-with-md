<!-- This file is built by scripts/build.py from projects.toml and scripts/README.template.md. Edit those, not this. -->
<img src="assets/banner.svg" width="100%" alt="Meenal Asesh. I help teams decide what to ship with AI: which model, how many evals, what it costs, and whether it got worse.">

<p align="center"><samp>
<a href="https://ai-with-md.github.io/finetune-or-prompt/memo.html">2-minute memo</a>
&nbsp;·&nbsp;
<a href="https://ai-with-md.github.io/evalsize/">calculators</a>
&nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/ai-with-md">linkedin</a>
&nbsp;·&nbsp;
<a href="https://substack.com/@aiwithmd">substack</a>
&nbsp;·&nbsp;
<a href="https://x.com/ai_with_md">x</a>
</samp></p>

### Questions teams ask me, answered with real data

<p>
<a href="https://github.com/ai-with-md/rag-per-dollar"><img src="assets/cards/rag-per-dollar.svg" width="100%" alt="rag-per-dollar: on multi-hop questions, 9 of 24 RAG setups scored below a guess that never reads the documents. The best setup got 71% right, the worst 30%."></a>
</p>
<p>
<a href="https://ai-with-md.github.io/finetune-or-prompt/memo.html"><img src="assets/cards/finetune-or-prompt.svg" width="49%" alt="Fine-tune or prompt: prompting with each message’s 10 most similar labelled examples got 94.3% right against 93.3% for a fine-tuned small model, at 6 cents per 1,000 requests."></a>
<a href="https://ai-with-md.github.io/evalnoise/"><img src="assets/cards/evalnoise.svg" width="49%" alt="evalnoise: when judges and prompt wordings varied, the usual error bar covered the true score 74% of the time, not 95%. evalnoise covered it 94%."></a>
</p>
<p>
<a href="https://ai-with-md.github.io/rolloutwatch/"><img src="assets/cards/rolloutwatch.svg" width="49%" alt="rolloutwatch: checking an ordinary test daily for a month raised false alarms from 5% to 28%; rolloutwatch holds 5%."></a>
<a href="https://ai-with-md.github.io/costplan/"><img src="assets/cards/costplan.svg" width="49%" alt="costplan: 149 pilot runs to promise a budget cap stops at most 2% of normal runs; with 20 runs the best promise is 13.9%."></a>
</p>
<p>
<a href="https://ai-with-md.github.io/evalsize/"><img src="assets/cards/evalsize.svg" width="49%" alt="evalsize: telling a 70% model from a 75% one takes 469 questions when both answer the same set, not 1,251."></a>
<a href="https://ai-with-md.github.io/experimentation-toolkit/"><img src="assets/cards/experimentation-toolkit.svg" width="49%" alt="A/B test peeking: checking every day turned a promised 5% false alarm rate into 21% on a real 64,000-customer test."></a>
</p>

### How I work

<table>
<tr>
<td width="25%" valign="top"><samp>01</samp><br><b>Decide before looking.</b> The analysis plan is written before any results come in.</td>
<td width="25%" valign="top"><samp>02</samp><br><b>Test the method.</b> Check it on the data I have before trusting it on yours.</td>
<td width="25%" valign="top"><samp>03</samp><br><b>Answer in money and risk.</b> Cost per 1,000 requests, not just a score.</td>
<td width="25%" valign="top"><samp>04</samp><br><b>Say what we don't know.</b> Every study ends with what it cannot tell.</td>
</tr>
</table>

### More on GitHub

<!-- more starts -->
- [**flatwin**](https://github.com/ai-with-md/flatwin) Will an AI analyst call a flat A/B test a win when the boss wants one?
- [**quietlywrong**](https://github.com/ai-with-md/quietlywrong) Which free checks catch text-to-SQL answers that run but are wrong
- [**notyourdata**](https://github.com/ai-with-md/notyourdata) Test whether an AI agent can show one user another user’s data
- [**guardrail-tradeoffs**](https://github.com/ai-with-md/guardrail-tradeoffs) How many real customers does a prompt-injection filter block for every attack it stops? Four open filters measured on public attacks and real user messages, with the cheapest setting for each price of a mistake.
- [**sturdytools**](https://github.com/ai-with-md/sturdytools) Retries, timeouts, rate limits and circuit breakers for AI agent tools. One decorator, works with MCP and LangChain.
<!-- more ends -->

<sub>Published on speech synthesis, LLM efficiency, time series and semantic search. On GitHub since October 2026; most of my earlier work lives in company repositories.</sub>
