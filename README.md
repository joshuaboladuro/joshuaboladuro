<p><a href="https://joshuaboladuro.com"><img src="images/banner-top.png" width="100%" align="top" alt="Hi, I'm Joshua, an AI Engineer at JPMorganChase. I fine-tune, evaluate and deploy AI models."></a><a href="https://joshuaboladuro.com"><img src="images/banner-joshua.png" width="44%" align="top" alt="Go to joshuaboladuro.com"></a><a href="https://joshuaboladuro.com/blog/open-weight-language-models/"><img src="images/banner-models.png" width="26%" align="top" alt="Open-weight models: read the 2026 list"></a><a href="https://joshuaboladuro.com/blog/small-models-for-simple-tasks/"><img src="images/banner-evals.png" width="12%" align="top" alt="Evals: read how I test models"></a><a href="https://joshuaboladuro.com/blog/ai-agents-small-models/"><img src="images/banner-agents.png" width="18%" align="top" alt="Agents: read my approach to AI agents"></a></p>

<p>
  <a href="https://joshuaboladuro.com"><img src="images/button-site.png" height="40" alt="joshuaboladuro.com"></a>
  <a href="https://www.linkedin.com/in/joshua-boladuro"><img src="images/button-linkedin.png" height="40" alt="LinkedIn"></a>
  <a href="https://joshuaboladuro.com/#contact"><img src="images/button-email.png" height="40" alt="Email me"></a>
</p>

I work on an internal agentic chatbot that over 300,000 JPMorganChase employees can use, mostly on LLM evaluation, conversation analytics and the orchestration that lets the bot do things rather than just reply. I'm also a Global AI Ambassador, running sessions and demos so colleagues get real value out of our AI tools.

## Projects

<a href="https://sentiment.joshuaboladuro.com"><img src="images/semantic-card.png" width="100%" alt="Semantic Prompt Analyser. An example message scored as 82.4% positive, 11.8% neutral and 5.8% negative."></a>

<p>
  <a href="https://sentiment.joshuaboladuro.com"><img src="images/button-app.png" height="40" alt="Try the live app"></a>
  <a href="https://github.com/joshuaboladuro/sentiment_prompt_analyser"><img src="images/button-code.png" height="40" alt="See the code for Semantic Prompt Analyser"></a>
</p>

Shows how positive, neutral and negative a message reads, with exact percentages. I fine-tuned a small model on 45,615 labelled tweets, quantised it to 23 MB and run it in your browser with ONNX and WebAssembly, so scoring needs no API call. Add your own documents and it answers from them using RAG with Postgres and pgvector, and a chat agent chooses between 11 tools to score, search and rewrite. You can also race open and closed language models on the same question.

The proof is in the repo: the [training code](https://github.com/joshuaboladuro/sentiment_prompt_analyser/tree/main/training) and [every evaluation](https://github.com/joshuaboladuro/sentiment_prompt_analyser/blob/main/docs/evaluations.md).

<br>

<a href="https://github.com/joshua-arun-ai/voice-agent-lab"><img src="images/voice-call-card.png" width="100%" alt="Voice Agent Lab. A live phone call between an AI voice agent and a person, shown as sound waves. Runs on Pipecat, LiveKit and Vapi."></a>

<p>
  <a href="https://github.com/joshua-arun-ai/voice-agent-lab"><img src="images/button-voice-code.png" height="40" alt="See the code for Voice Agent Lab"></a>
</p>

An open-source toolkit for building and testing AI voice agents. One call script runs on three voice stacks, so you can compare quality and cost.

<br>

The code behind [my website](https://joshuaboladuro.com) is [here too](https://github.com/joshuaboladuro/joshuaboladuro.com).

## What I'm into

Classification problems, evaluations, and understanding what's going on inside the models rather than just calling APIs. At work I built a multi class classifier that figures out which department and team someone belongs to from how they use our chatbot. The code belongs to the firm, but I'm happy to talk through the approach.

I'm working through Hands On Machine Learning by Aurélien Géron and Elements of Statistical Learning. The longer term plan is to specialise in small and open-weight models, and use them in place of large ones wherever a smaller model does the job.

<img src="images/stack-card.png" width="100%" alt="What I work with. Every day: Python and SQL. At work: PySpark, Databricks and AWS. When I'm building: PyTorch, scikit-learn and open-weight models.">

I use Claude every day, with my own skills, sub agents and rules, and cross check across a couple of models when something matters.

**Certifications:** Microsoft Azure AI Fundamentals, Databricks Fundamentals, AWS Cloud Practitioner.
